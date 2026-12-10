---
title: One shared agent host, one gateway key per member, and a weekly token report
date: 2026-12-09 21:05:00
tags: [nanoclaw, typescript, kamal, billing]
categories:
---
I run NanoClaw v2 on one host for the NextGenSoft team: every member gets their own agent group and their own Telegram DM. For the first week all of them spent through one shared gateway key, so the first spend report showed 857 requests under the name "unattributed". Per-member attribution took one commit of 79 added lines, and the report that reads it took a day to get right. <!-- more -->

## The setup

NanoClaw runs each agent in its own Docker container. One host process owns the Telegram bot and starts the containers. I forked it on 2026-10-25 and added a gateway provider for our own Claude gateway (the one from [the Go proxy post](/post/A-Go-proxy-for-the-Claude-API-that-billed-every-stream-and-logged-none/)).

The first rule was that no container ever sees a real API key. The provider runs a small relay inside the host process. Each agent session gets a token instead:

~~~ts
export function sessionToken(apiKey: string, runtimeIdentity: string): string {
  return createHmac('sha256', apiKey).update(runtimeIdentity).digest('hex');
}
~~~

The container gets `ANTHROPIC_BASE_URL` pointing at the relay and `ANTHROPIC_API_KEY` set to that token. The token is deterministic per session, so containers adopted after a host restart keep working. It is live only while the session lease is held. When the session ends, the token is dropped and the relay answers 401.

That already gives isolation of credentials. A member's agent can leak its token and nobody can use it once the session is gone, and it is useless outside the relay.

## The problem: one key means one bill

With one real key behind the relay, the gateway sees one client. It cannot tell whose request was whose. The weekly cost of the team was a single number.

I did not want to parse prompts or count tokens in the host. The gateway already meters per API key. So the fix was to give each member a key, and make the relay pick the right one.

The relay's state was a `Set` of live tokens. I changed it to a `Map` from token to the key that session should use:

~~~ts
/** live: session token → the gateway key its requests are relayed with. */
export function createRelay(settings: RelaySettings, live: Map<string, string>): http.Server {
  ...
    const presented = req.headers['x-api-key'];
    const apiKey = typeof presented === 'string' ? live.get(presented) : undefined;
    if (!apiKey) { res.writeHead(401, ...); return; }
    const headers = { ...req.headers, host: upstream.host, 'x-api-key': apiKey };
~~~

The lookup happens when the session starts:

~~~ts
live.set(token, settings.memberKeys[input.key.agentGroupId] ?? settings.apiKey);
~~~

A session whose agent group has a key uses it. Any other session falls back to the shared key. The map is keyed by agent group id, not by the member's folder name. Gateway providers in NanoClaw cannot read the database, so the id is the only thing the provider is given. The ids come from `ncl groups list`.

The commit message says it plainly: `relay: per-member gateway keys (NEXTGENSOFT_MEMBER_KEYS) so the gateway bills each member separately`.

## Config: one secret, parsed strictly

The keys travel as one env var, `<agent group id>=key,...`. It is a Kamal secret, decrypted from the encrypted secrets file at deploy time. It is listed under `env.secret` in `config/deploy.yml`, next to the Telegram token. The parser fails startup on a malformed pair, because a typo here would silently move one member's usage onto the shared key:

~~~ts
const m = /^([A-Za-z0-9_-]+)=(\S+)$/.exec(pair);
if (!m) throw new Error('... entries must be <agent group id>=key');
~~~

There are two tests. One checks that a group with a key relays with it and another group relays with the shared key. The other checks the parser. Both are about 40 lines, and the first one needs a real HTTP upstream in the test to see which key arrives.

## The report

Keys are issued on the gateway with the name `nextgenclaws:<folder>`. Then the report is a SQL query. A script on the host runs it every Monday and posts to the infra Telegram group:

~~~sql
select coalesce(nullif(regexp_replace(k.name, '^nextgenclaws:', ''), 'host'), 'unattributed'),
       sum(coalesce(r.input_tokens,0) + coalesce(r.output_tokens,0)
           + coalesce(r.cache_read_tokens,0) + coalesce(r.cache_creation_tokens,0))
from requests r join api_keys k on k.id = r.api_key_id
where r.client_id = $CLIENT_ID and r.ts >= now() - interval '7 days'
group by 1 order by 2 desc
~~~

The shared key is named `host`, and its row shows as "unattributed". That is deliberate. Anyone without their own key, and everything before the change, lands there, so the row tells me what is still not covered.

The first version printed dollars and request counts. Three days later I changed it, in `437c70a`: `report tokens (input + output + cache) per member instead of dollars and request counts`. The gateway's request log has the token columns directly, and tokens do not depend on a price table that changes.

## What went wrong

The relay change was not enough on the day it shipped. The key is chosen when the session starts, so running sessions kept the shared key until they restarted. The README says it in one line: "new sessions pick up the member key; running ones keep the shared key until they restart". On the first day I confirmed one member's request showed up under their own key. The others moved over as their containers restarted. The first report therefore showed both: last week's shared-key traffic as "unattributed" and the first few requests under a member name.

## What I would do differently

The fallback is the weak spot. A member without a key still works and is billed to the shared one. I chose that so a new member is not blocked on me issuing a key. But it means attribution is only as complete as my checklist. If I did it again I would have the relay refuse sessions with no key and let the sync step issue one. The "unattributed" row would then be empty by construction, not by discipline.
