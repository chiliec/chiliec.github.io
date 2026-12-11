---
title: "Where does a SQL string end? Two backslash fixes in a database client"
date: 2026-12-04 19:20:00
tags: [sql, postgres, sqlite, rust, typescript, open-source]
categories:
---
[Tabularis](https://github.com/TabularisDB/tabularis) is an open-source desktop SQL client with a Rust backend and a TypeScript UI. It talks to MySQL, PostgreSQL and SQLite. In November I fixed two bugs in it that were the same mistake in two languages: code that scans a SQL statement assumed a backslash inside a string escapes the next character. That is MySQL's rule. In PostgreSQL and SQLite a backslash is an ordinary character, so the scanner and the database disagreed about where the string ends. <!-- more -->

## The rule that differs

Take this string:

~~~sql
'C:\'
~~~

In SQLite, and in PostgreSQL with its default settings, this is a complete string holding three characters: `C:\`. The only way to put a quote inside a string is to double it: `'it''s'`.

In MySQL's default mode the backslash escapes the quote after it. The string is not finished, and it runs on until the next unescaped quote.

A tool that looks for keywords in SQL has to skip over strings first, or it will find `LIMIT` and `INTO` inside text. To skip a string it has to know where it ends. If it uses MySQL's rule on a PostgreSQL statement, it reads past the real end and treats live SQL as string content.

## Bug one: a write that looked like a read

The UI asks for confirmation before it runs a write on a connection marked as production. To decide, it strips comments and string literals and looks at what is left. The stripping was two regular expressions:

~~~ts
.replace(/'(?:[^'\\]|\\.|'')*'/g, "''")
.replace(/"(?:[^"\\]|\\.|"")*"/g, '""')
~~~

The `\\.` alternative means "a backslash and whatever follows it". Now give it this:

~~~sql
SELECT 'a\' INTO t FROM u WHERE b = '1'
~~~

On PostgreSQL, `'a\'` is a complete string and `SELECT ... INTO t` creates a table. The stripper reads `\'` as an escaped quote, carries on to the quote before `1`, and replaces everything in between. What is left is `SELECT ''1'`. There is no `INTO` in it, so the statement is classified as a read and no prompt is shown.

The maintainer spotted this while reviewing another change, and it was filed as an issue. The backend enforces read-only connections separately, so this did not bypass a security boundary. It skipped a confirmation that the user had asked for.

## Lex it both ways

The function gets a string of SQL and nothing else. It does not know which database the statement is for. So [the fix](https://github.com/TabularisDB/tabularis/pull/1562) does not pick a rule. It applies both:

~~~ts
export const isReadOnlyQuery = (sql: string): boolean =>
    everyStatementReadOnly(stripCommentsAndLiterals(sql)) &&
    everyStatementReadOnly(stripCommentsAndLiterals(sql, false));
~~~

The statement is stripped once with backslash escapes and once without. It counts as read-only only if neither reading shows a write.

The check is allowed to be wrong in one direction. An extra confirmation prompt costs one click. A missing one can cost a table. So when the two readings disagree, the cautious one wins. The Rust classifier in the same project already worked this way for an unknown dialect, and the issue pointed at it.

The reviewer asked for one more test, for the other direction: `SELECT 'it\'s' FROM t` must stay read-only. Without that test, a later change could make the second pass flag every escaped quote, and every MySQL user would get prompts on plain selects. With 22 lines added, this was merged the next day.

## Bug two: a second LIMIT

A week later a report came in that a valid query failed on SQLite and PostgreSQL:

~~~sql
SELECT id FROM files WHERE name LIKE '%\_%' ESCAPE '\' ORDER BY id LIMIT 3
~~~

`sqlite3` and `psql` return three rows. Tabularis returned `near "LIMIT": syntax error`.

The result grid is paginated. Before running a select, the backend looks for a `LIMIT` at the end of the user's statement, and if there is none it appends its own. The Rust scanner that looks for it had the same rule as the regular expression:

~~~rust
if quote != '`' && ch == '\\' && *i + 1 < len {
    *i += 1;
    token.push(chars[*i].1);
}
~~~

At `ESCAPE '\'` it skipped the closing quote and read the rest of the statement as string content. It never saw `LIMIT 3`, so the statement went to the database as `... LIMIT 3 LIMIT 501 OFFSET 0`.

The report included a quieter version. With a trailing comment instead of a limit:

~~~sql
SELECT id FROM files WHERE dir <> 'C:\' ORDER BY id -- skip the root
~~~

the comment was not recognised as a comment, because the scanner thought it was still inside a string. The paging clause was appended on the same line, inside the comment. There was no error. Page 2 showed the rows of page 1 again.

Here the backend does know the dialect, so [the fix](https://github.com/TabularisDB/tabularis/pull/1653) could be exact. Each driver passes its own rule: MySQL says a backslash escapes, SQLite says it does not.

## PostgreSQL has four answers

For PostgreSQL, "it does not" was only the first of four cases, and the review found the other three.

**E-strings.** PostgreSQL has an explicit escape-string syntax, `E'it\'s'`, where the backslash does escape. So the scanner checks whether the quote is preceded by an `E`. The check also has to look one character further back, because `ESCAPE'\'` ends in an `E` followed by a quote and is not an E-string:

~~~rust
chars[i].1 == '\''
    && i >= 1
    && matches!(chars[i - 1].1, 'E' | 'e')
    && (i < 2 || !(chars[i - 2].1.is_alphanumeric() || chars[i - 2].1 == '_'))
~~~

**A server setting.** The maintainer pointed out that a server running with `standard_conforming_strings = off` treats every string like MySQL does, and my change had broken pagination for those. My first answer was a doc comment. The final version asks the server, and only when it matters:

~~~rust
let backslash_escapes = query.contains('\\')
    && client
        .query_one("SHOW standard_conforming_strings", &[])
        .await
        .map_err(|e| format_pg_error(&e))?
        .try_get::<_, String>(0)
        .is_ok_and(|value| value.eq_ignore_ascii_case("off"));
~~~

A query without a backslash reads the same under both rules, so most queries cost no extra round trip. If the probe fails, the run fails. A cancel request stops only the command that is running, so if the user cancels during the probe, their query must not start after it.

**Continued strings.** The maintainer then ran the branch against PostgreSQL 16 and found a regression:

~~~sql
SELECT id, E'a' -- note
'b\'' AS s FROM files ORDER BY id LIMIT 5
~~~

In PostgreSQL, two string literals separated by whitespace that contains a newline are one string. The second part has no `E`, but it continues an E-string, so its backslash still escapes. My scanner read `'b\''` as a standard string, lost track of the end, and added a second `LIMIT`. This query worked before my change.

The scanner now remembers where the last backslash-escaping string ended, and treats the next quote as a continuation if only whitespace with a newline lies between them.

**Comments in the gap.** The query above has a `--` comment between the two parts, and PostgreSQL still joins them. The reviewer suggested skipping both `--` and `/* */` comments in the continuation check. I checked PostgreSQL's lexer before doing that. In `scan.l`, the whitespace that may separate the parts of a continued string includes `--` comments and nothing else, so `E'a' /* x */` followed by a newline and `'b'` is two literals and a syntax error. The scanner skips `--` comments only, to match.

The change ended at 258 lines added, most of them tests: eleven statements for the backslash cases and eight for the `E` check. It was merged three and a half days after it was opened. One limit remains, and the maintainer wrote it down in the approval: a lone carriage return after a `--` comment is not treated as a line end. That one was already there before my change.

## What I took from it

- **String syntax is part of the dialect.** A SQL scanner without a dialect argument has picked one silently. Here both had picked MySQL's.
- **When the dialect is unknown, decide which mistake is cheaper.** The read-only check can afford a false "this is a write". It lexes both ways and takes the cautious answer. The pagination scanner cannot afford either mistake, so it needs the real rule.
- **Check the database's own lexer, not a summary of it.** "Comments count as whitespace" was nearly right. The grammar file says which comments.
- **A regression found by the maintainer's manual run is the system working.** My tests covered the cases I had thought of. Running the branch against a real PostgreSQL covered one I had not, and it went into the test file with the fix.
