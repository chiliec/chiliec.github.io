---
title: An agent token that can ask but not act, held writes with an approval card
date: 2026-12-09 10:15:00
tags: [mcp, agents, access-control, typescript]
categories:
---
At NextGenSoft we keep company data, operations and agent statuses behind one hub, and agents reach it through MCP or plain REST with personal access tokens. On 2026-12-08 I added a third kind of grant to those tokens: `:ask`. An agent holding it can call every write tool, but the call changes nothing until a human taps Approve on a card. <!-- more -->

## Two grants were not enough

The tokens had two forms per scope. `tasks` meant read and write. `tasks:read` meant read only. An agent acts as the person who owns the token, limited to the scopes ticked when the token was created.

That works for a script I wrote. It does not work for an assistant agent that lives in a team member's chat. Read-only is safe but useless: it cannot file a task or add a note. Full write means a model that misreads a message can edit a deal. I wanted a middle: the agent proposes, the owner decides.

## The grant

The type is one line:

~~~ts
/** A bare scope grants read and write; `:read` grants read only; `:ask` grants read, and its writes wait for the owner. */
export type Grant = Scope | `${Scope}:read` | `${Scope}:ask`;
~~~

Only `tasks` and `commercial` can carry `:ask`. Memory stays read-only for these agents. The check that decides "run it or hold it" is also one line:

~~~ts
export function held(grants, need) {
  return need.write && !grants.includes(need.scope) && grants.includes(`${need.scope}:ask`);
}
~~~

In the dispatcher the order matters. The owner's role is checked first. Then, if the write is held, the call is stored instead of run. Only then does the plain scope check happen. A held call returns an ordinary tool result:

> Sent to your owner for approval (request <id>). Do not repeat it; you will be told the outcome.

I put "do not repeat it" in the text because nothing visibly changes, and I expect a model to try again. The tool list also tells the agent the truth: each held write is listed with the prefix "Needs your owner's approval."

## What a tool returns decides what a human can approve

A stored call is JSON. A human cannot approve JSON. So the CRM renders a card from the stored arguments, not from anything the agent wrote about them:

~~~
Your claw wants to create deal:
• client: <client name>
• title: Audit
• value: $5,000.00
• currency: USD
~~~

Ids are resolved to names, and they are resolved as the owner. If the agent passes an id the owner cannot see, the request is refused at once, with no card. A test walks every tool's input schema and fails if an id-like argument has no resolver, so a new tool cannot ship with a card that shows a raw id. If a key ends in `_id` and has no resolver, the request is refused with "cannot show <key> to the owner". A refusal is better than a card the owner cannot read.

Other limits, all documented in the connecting guide: a card over 1,500 characters is refused, never cut, and an owner gets at most 30 requests in 24 hours.

## Approval runs the call again

On Approve, the stored call is not replayed with the permissions it had when it was stored. It runs as the owner, as the owner is now:

~~~ts
export const runHeld: Execute = async (userId, tool, args) => {
  const user = await loadActiveUser(userId);
  if (!user) return { text: "the owner's account is no longer active", isError: true };
  const res = await withActivityVia("claw", () => callTool(tool, args, { user, grants: roleGrants(user), via: "claw" }));
  ...
~~~

The role and every check inside the tool run again. If the owner lost access to the project between the request and the tap, the request ends as `failed`. The change is marked "via claw" in Activity and in the Feed.

The status machine is small: `pending`, `delivered`, `running`, then `approved`, `failed` or `declined`. Approval moves the row to `running` in a single `UPDATE ... WHERE status IN (...)`, so one approval runs the call at most once. A row left in `running` by a crash is never retried. I would rather have a human look at a stuck request than run a write twice. The agent gets a message on every outcome, including the decline reason if the owner typed one.

## The follow-up fix commit

The request feature landed on 2026-12-08, and 22 minutes later a follow-up commit fixed three problems in the card. Its message is long:

> fix: the claw's card cannot show a change that will not run, hidden characters, or minor units; OAuth cannot bind :ask

- The card could show `name: none` for a field the tool then silently ignored, because commercial tools drop nulls. Now a null is refused unless the schema allows `null`.
- My first line sanitiser collapsed whitespace only. A value with a line break could not open a line of its own, but control and format characters (bidirectional overrides, zero-width characters) could still reach the card. The sanitiser now strips format characters and collapses control and line-separator characters. A NUL is refused, since Postgres cannot store it anyway.
- Deal values were shown as `value minor: 500000`. The card now shows `$5,000.00`, and says "(no currency given)" if the agent gave none. An unknown currency is refused.

The third item is the one I would have missed without reading the card as the owner would. The agent's schema talks in minor units. The person approving does not.

The same commit also closes a door. OAuth clients, such as a chat app connecting through the consent page, can ask for scopes. Bound arguments come back from the client, so `allowAuthorize` now checks the scope again and redirects with `invalid_scope` for anything unknown. `:ask` is minted in exactly one function, the one that creates the automatic token for an agent, and a test checks that the OAuth path cannot bind it.

## What I would do differently

- **Show the card in the tool result.** The agent only learns "sent". If it also saw the card text it would notice when a field was dropped. I did not; the card is only sent to the owner.
- **Test the card with a hostile reader in mind from the start.** I wrote the happy-path tests first and the whitespace and null cases came from review.
- **Write the decline reason into the agent's context.** Today it arrives as a message. A follow-up tool call is more direct.

The part I would keep is the split. The agent chooses the arguments. The CRM writes the sentence the human reads.
