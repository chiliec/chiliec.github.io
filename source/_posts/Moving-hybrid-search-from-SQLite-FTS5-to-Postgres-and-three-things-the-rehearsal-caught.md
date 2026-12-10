---
title: Moving hybrid search from SQLite FTS5 to Postgres, and the three things the rehearsal caught
date: 2026-12-03 10:00:00
tags: [rag, transcription, postgres, pgvector]
categories:
---
I work on a transcription platform at NextGenSoft: audio goes to Deepgram, and Claude answers questions over the transcripts. On 2026-11-01 I moved its search from SQLite FTS5 plus a brute-force vector scan to one Postgres table with `tsvector` and pgvector. Rehearsing the migration script on a copy of production data failed three different ways, each time for a reason the unit tests could not see. <!-- more -->

## Why search had to move

Search was the part of the app I trusted least at scale. Keyword search was SQLite FTS5. Semantic search loaded vectors and computed cosine similarity in JavaScript, over every chunk, on every question. I measured production on 2026-10-30:

- 461 meetings
- 143,312 stored vectors (voyage-4, 1024 dimensions), about 310 per meeting
- one database file of 675 MB, plus 462 JSON files next to it

That is fine for 461 meetings. My estimate for a few thousand meetings was 1 to 1.5 million vectors scanned inside the Node process per question. That does not work. So the plan was one Postgres database, with pgvector for the vectors and `tsvector` for keywords, in the same row.

## What a chunk is

A chunk is one searchable unit of a meeting. Each transcript paragraph is one chunk. The summary, the outline, each decision and each task are chunks too, and so is every cached Q&A pair. The old design kept them in two tables joined by `(session_id, field, ordinal)`. The new one is a single table:

~~~sql
CREATE TABLE chunk (
  session_id      bigint NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
  field           text   NOT NULL,
  ordinal         int    NOT NULL,
  content         text   NOT NULL,
  tsv             tsvector GENERATED ALWAYS AS (to_tsvector('ww', content)) STORED,
  embedding       halfvec(1024),
  embedding_model text,
  PRIMARY KEY (session_id, field, ordinal)
);
~~~

`tsv` is generated, so the keyword index cannot drift from the text. `halfvec` stores the vectors at half the size, and an HNSW index sits on top of it. The `ww` text search config is `simple` plus `unaccent`, the same behaviour as the old FTS5 tokenizer: no stemming, so Russian and English behave alike.

Hybrid retrieval still works the same way. Fetch twice as many keyword hits and vector hits as needed, then merge the two rankings with Reciprocal Rank Fusion. It is a few lines of code and it did not change in the move:

~~~ts
list.forEach((key, idx) => {
  score.set(key, (score.get(key) ?? 0) + 1 / (k0 + idx + 1));
});
~~~

A chunk that both searches find rises. A chunk that only one finds still gets a score. Keyword rank and cosine distance are not on the same scale, and RRF uses only the positions in each list.

One more detail from the new write path. When a transcript is re-indexed, the old vector is kept only if the text is unchanged:

~~~sql
embedding = CASE WHEN chunk.content = excluded.content THEN chunk.embedding END
~~~

A correction to one paragraph should not re-embed the whole meeting. The write that stores a vector is also guarded by `AND content = ...`, so a slow embedding call cannot overwrite a newer edit.

## The migration script

I wrote a one-shot `sqlite-to-pg` script. It reads the old database read-only, copies the tables in foreign-key order, joins the FTS rows and the vector rows into `chunk`, builds the indexes last, and then verifies. The check exits non-zero on any mismatch: row counts per table, and the same five fixed keyword queries must return the same top five sessions as FTS5.

Then I rehearsed it on a copy of production, first locally and then on the host.

## Failure 1: duplicate rows in FTS5

The first run died on a primary key clash in `chunk`. The cause was that FTS5 had stored exact duplicate rows. FTS5 has no uniqueness constraint, so nothing ever complained. My notes record 22 duplicates, all in the cached Q&A rows. The fix was a `SELECT DISTINCT` on the source, with a comment saying why. I also added a duplicate row to the test fixture, so the case is now covered.

## Failure 2: a 64 MB shared memory limit

The HNSW build is where the time goes. I set `maintenance_work_mem` to 1 GB and ran it, and it failed. Postgres builds an index with parallel workers by default, and a parallel build puts its working memory in `/dev/shm`. Docker caps that at 64 MB, and the database container I deploy to is no exception. The fix is one line:

~~~sql
SET max_parallel_maintenance_workers = 0
~~~

The build is serial and slower, and it works. This is the kind of limit you only find on the real container.

## Failure 3: my own timeout

The app's connection pool has a 30 second `statement_timeout`. That is sensible for requests and fatal for an index build that takes minutes. The pool also hands out different connections, so my `SET` commands would not have reached the build anyway. The script now uses one connection with no timeout:

~~~ts
createDb({ connectionString: process.env.DATABASE_URL, max: 1, statement_timeout: 0 })
~~~

All three fixes went into one commit, and its message is the whole list.

## The cutover

The rehearsal passed in 3 minutes 12 seconds locally and 4 minutes 36 seconds on the host, into a scratch database. The real cutover on 2026-11-01 took about 25 minutes of downtime, of which the migration itself was 250 seconds. The result: 461 sessions and 143,334 chunks, and the verification passed. Twenty-two chunks have no embedding. They are cached answers, which are never embedded on purpose.

The old SQLite file stayed on the volume as a rollback path until the end of November. The plan accepted that a rollback would lose any writes made after the cutover. Before the move the vector table and the FTS table also differed by 44 rows, so a few chunks had text but no vector. A backfill job fills those.

## Filters and HNSW

The last thing I handled is easy to miss. Search is always scoped to a project, a team or a user's permissions, and HNSW applies those filters after it finds neighbours. A narrow filter can leave you with fewer than `k` results. So each semantic query runs with:

~~~sql
SET LOCAL hnsw.iterative_scan = relaxed_order;
SET LOCAL hnsw.ef_search = <max(100, 2k)>;
~~~

`ef_search` has to be at least the number of rows I ask for, and the default of 40 is below the hybrid over-fetch. `relaxed_order` can return rows slightly out of order, so the code sorts by distance afterwards.

## What I would do differently

- **Rehearse on a copy of real data, in the real container.** All three failures came from production data or the container, not from my fixtures.
- **Keep the old store until a verification passes.** The check against the old top-five results was cheap and it is what I trusted on cutover day.

I have not run a before-and-after benchmark of query latency, so I cannot give a speedup. The reason for the move was that the old design had no room to grow, and that is now fixed.
