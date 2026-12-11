---
title: "Case study: AI agents that ship code maintainers merge"
layout: page
lang: en
---

**In short:** since July 2026 I opened **516 pull requests** to **289 open-source repositories** I don't own, using an agent pipeline I built and run. Maintainers merged **281** of them in **164 repositories**, which is **73%** of the PRs they decided on. Since the fully unattended pipeline went live on Sep 30, that rate is **82%**. Model usage costs about **$6 per PR opened**.

This page covers only projects that allow AI-assisted contributions. Every merged PR is listed at the bottom, with a link. Data as of Dec 11, 2026.

## The problem

AI coding agents write code quickly. The hard part is getting that code accepted by people who owe you nothing. An open-source maintainer reviewing a stranger's PR is the strictest reviewer there is: no shared context, no obligation to merge, and every bad PR costs them time. If agents can pass that review at scale, they can pass review inside your company.

## What I built

A pipeline that runs on its own, around the clock, on one small server:

1. **Gate.** A script scans open issues across GitHub and drops anything unclear, design-level, already claimed, or impossible to verify on this machine. Since Sep 30 it has reviewed **8,271 issues** and passed only **202** (2.4%) to an agent.
2. **Fix and prove.** The agent reproduces the bug, writes a test that fails, fixes the code, and shows the test passing. If it can't produce that proof, it drops the issue. A skipped run costs nothing; a wrong PR costs reputation.
3. **Open the PR** in the project's own format: its PR template, changelog rules and commit style.
4. **Respect the project.** Repositories whose rules forbid AI-assisted contributions are blocked. At most 2 open PRs per repository, a 60-day cooldown after a rejection, and no second PR to the same repository within 48 hours.
5. **Follow up.** When a maintainer asks for changes, a separate scheduled job helps make them, then pushes and replies on the thread.

Underneath: agent context files and conventions, a review protocol, session memory, model pinning with a fallback model, health checks, and failure tracking for every scheduled job.

## Results

- **281 merged PRs** in **164 repositories**: Go (70), TypeScript (63), Python (52), Rust (44) and others.
- **44 merges** in projects with **10,000+ stars**, and **115** in projects with 5,000+.
- Median **2.3 days** from opening a PR to merge.
- **103** PRs were closed without merging, most of them by maintainers.
- **132 PRs** are still open and waiting for review.

Selected merged PRs:

| Project | Stars | Fix |
|---|---|---|
| [rclone](https://github.com/rclone/rclone/pull/9912) | 62k | Crash when creating an archive to stdout |
| [Tencent WeKnora](https://github.com/Tencent/WeKnora/pull/2927) | 39k | Verify OIDC id_token signatures via JWKS (security) |
| [Modular (Mojo)](https://github.com/modular/modular/pull/6978) | 30k | Abort on negative length in `List.shrink` |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI/pull/10394) | 29k | Guard result downloads against SSRF (security) |
| [langchainjs](https://github.com/langchain-ai/langchainjs/pull/11625) | 18k | Recognize new reasoning models |
| [telegraf](https://github.com/influxdata/telegraf/pull/20376) | 18k | Leaked SNMP connections on stop |
| [direnv](https://github.com/direnv/direnv/pull/1622) | 16k | PowerShell export order bug |
| [Leantime](https://github.com/Leantime/leantime/pull/3750) | 12k | Open redirect in 2FA verification (security) |
| [node-canvas](https://github.com/Automattic/node-canvas/pull/2622) | 11k | Rounding error in `getImageData` |
| [Flagsmith](https://github.com/Flagsmith/flagsmith/pull/8750) | 11k | Irreversible database migration |

## Cost

Between Sep 30 and Dec 11 the pipeline ran **2,470** agent sessions, at an average of **13 minutes** each, for about **$1,170** of model usage. In that time the pipeline opened about 190 PRs, roughly **$6 each**. Most runs end in a decision not to ship, and that is deliberate.

## What I learned

- **Proof beats confidence.** A failing-then-passing test is what gets the PR merged. Without one, I don't ship it.
- **Most of the work is choosing what not to do.** 97.6% of the issues reviewed were rejected. After that strict gate went live on Sep 30, the merge rate rose from 73% overall to 82%.
- **Respecting the reviewer is a technical requirement.** Following each project's AI policy, per-repository caps, cooldowns and the project's own PR format are what keep maintainers saying yes.
- **Operations matter as much as prompts.** Pinned models, a fallback model, health checks and cost tracking keep the system running unattended.

## What this means for your team

I help product teams bring this way of working into their own codebase in 4–8 weeks: agent context for your repository, verification gates in CI, review rules, and cost controls. I measure success by merged, working code, not by demos.

Contact: [vovababin@gmail.com](mailto:vovababin@gmail.com) · [Telegram](https://t.me/babin) · [LinkedIn](https://linkedin.com/in/vovababin)

## All merged PRs

Sorted by project stars.

- [rclone/rclone](https://github.com/rclone/rclone/pull/9912) — archive: fix crash when creating archive to stdout - fixes #9910
- [multica-ai/multica](https://github.com/multica-ai/multica/pull/8842) — fix(search): fold/unfold all comments on identifier URLs
- [volcengine/OpenViking](https://github.com/volcengine/OpenViking/pull/6925) — fix: honor prefetch_search_topn above 5 in eager prefetch
- [volcengine/OpenViking](https://github.com/volcengine/OpenViking/pull/6696) — fix(compile): accept preserve_complete in child preview hook
- [volcengine/OpenViking](https://github.com/volcengine/OpenViking/pull/6243) — fix(opencode-plugin): derive session id from parentID only on session events (#6222)
- [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot/pull/15856) — docs(env): document WEB_CONCURRENCY in .env.example
- [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura/pull/1279) — fix(cli): make --user-agent a global flag
- [Tencent/WeKnora](https://github.com/Tencent/WeKnora/pull/2927) — fix: verify OIDC id_token signature via JWKS (Fixes #2799)
- [modular/modular](https://github.com/modular/modular/pull/6978) — [stdlib] Abort on negative length in `List.shrink`
- [invoke-ai/InvokeAI](https://github.com/invoke-ai/InvokeAI/pull/10394) — fix(external): guard Atlas Cloud result downloads against SSRF
- [invoke-ai/InvokeAI](https://github.com/invoke-ai/InvokeAI/pull/10360) — fix(minimax-h3): stop the AdaLN overlay pinning its transformer file
- [invoke-ai/InvokeAI](https://github.com/invoke-ai/InvokeAI/pull/10148) — fix(api): allow downloading the Uncategorized board
- [invoke-ai/InvokeAI](https://github.com/invoke-ai/InvokeAI/pull/10046) — fix(flux): load diffusers FLUX LoRAs with text-encoder layers
- [invoke-ai/InvokeAI](https://github.com/invoke-ai/InvokeAI/pull/9835) — Do not identify FLUX ControlNet checkpoints as FLUX main models
- [pascalorg/editor](https://github.com/pascalorg/editor/pull/787) — fix(mcp): declare 2020-12 dialect for tools/list schemas
- [pascalorg/editor](https://github.com/pascalorg/editor/pull/783) — Carry collections through Save Build / Load Build
- [pranshuparmar/witr](https://github.com/pranshuparmar/witr/pull/238) — fix(tui): honor CLI targets when launching interactive mode
- [keploy/keploy](https://github.com/keploy/keploy/pull/4447) — fix(contract): support top-level JSON array request/response bodies (#4445)
- [langchain-ai/langchainjs](https://github.com/langchain-ai/langchainjs/pull/11625) — fix(openai): recognize gpt-6 models as reasoning models
- [langchain-ai/langchainjs](https://github.com/langchain-ai/langchainjs/pull/11534) — fix(openai): route gpt-5.6-sol to Responses API
- [langchain-ai/langchainjs](https://github.com/langchain-ai/langchainjs/pull/11436) — fix(langchain): skip thought text blocks in ProviderStrategy.parse
- [langchain-ai/langchainjs](https://github.com/langchain-ai/langchainjs/pull/11419) — fix(openai): send content null (not []) for tool-call-only v1 assistant messages
- [influxdata/telegraf](https://github.com/influxdata/telegraf/pull/20376) — fix(inputs.snmp): Close cached agent connections on stop
- [influxdata/telegraf](https://github.com/influxdata/telegraf/pull/20269) — fix(inputs.netflow): Mask sampling mode bits in NetFlow v5 sampling_interval
- [influxdata/telegraf](https://github.com/influxdata/telegraf/pull/20214) — fix(inputs.upsd): Stop gather from hanging on a stale UPS
- [influxdata/telegraf](https://github.com/influxdata/telegraf/pull/20202) — fix(common.http): Apply timeout to OAuth2 token requests
- [influxdata/telegraf](https://github.com/influxdata/telegraf/pull/20025) — fix(inputs.zookeeper): Skip unrecognized mntr lines
- [influxdata/telegraf](https://github.com/influxdata/telegraf/pull/19975) — fix(inputs.s7comm): Reconnect after a failed handshake
- [influxdata/telegraf](https://github.com/influxdata/telegraf/pull/19686) — fix(common.socket): Parse vsock CID and port from URL host
- [leon-ai/leon](https://github.com/leon-ai/leon/pull/585) — fix(server): strip leftover &lt;think&gt; blocks in cleanUpResult
- [flet-dev/flet](https://github.com/flet-dev/flet/pull/6777) — fix(components): use identity equality for ComponentOwned lifecycle objects (#6776)
- [zauberzeug/nicegui](https://github.com/zauberzeug/nicegui/pull/6322) — Cancel awaited event when the client is deleted
- [direnv/direnv](https://github.com/direnv/direnv/pull/1622) — pwsh: emit removals before assignments in export
- [corsairdev/corsair](https://github.com/corsairdev/corsair/pull/828) — fix(teams): use constant-time comparison for clientState (#684)
- [corsairdev/corsair](https://github.com/corsairdev/corsair/pull/827) — fix(fireflies): return error when webhook secret is missing (#710)
- [semantica-agi/semantica](https://github.com/semantica-agi/semantica/pull/1658) — feat(ingest): add ServiceNow Table API ingestor (#1577)
- [Leantime/leantime](https://github.com/Leantime/leantime/pull/3750) — fix(2fa): validate redirect in TwoFA Verify to close open redirect (#3741)
- [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup/pull/1782) — test(train): pin the unsloth tip to tasks with an unsloth setup (#1186)
- [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup/pull/1308) — fix(config): refuse expand_layers on a quantized base (#1237)
- [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup/pull/1202) — fix(errors): print exception text through for_terminal (#1200)
- [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup/pull/1193) — fix(distill): refuse backend: unsloth at config load (#1186)
- [MakazhanAlpamys/Soup](https://github.com/MakazhanAlpamys/Soup/pull/877) — fix(doctor): exit non-zero when a [train] package is beyond its declared ceiling (#874)
- [Automattic/node-canvas](https://github.com/Automattic/node-canvas/pull/2622) — Fix rounding when un-premultiplying alpha in getImageData
- [Flagsmith/flagsmith](https://github.com/Flagsmith/flagsmith/pull/8750) — fix(experimentation): make migration 0014 reversible
- [wealthfolio/wealthfolio](https://github.com/wealthfolio/wealthfolio/pull/2880) — fix(assets): let a cleared description or address be removed
- [wealthfolio/wealthfolio](https://github.com/wealthfolio/wealthfolio/pull/2861) — fix(import): keep fields a saved template set to Ignore
- [wealthfolio/wealthfolio](https://github.com/wealthfolio/wealthfolio/pull/2734) — Match account names with curly or straight apostrophes
- [wealthfolio/wealthfolio](https://github.com/wealthfolio/wealthfolio/pull/2628) — Fix add-on template build hanging in watch mode
- [wealthfolio/wealthfolio](https://github.com/wealthfolio/wealthfolio/pull/2277) — fix(market-data): accept TreasuryDirect frequencyOfInterestPayments key (#2245)
- [Kozea/WeasyPrint](https://github.com/Kozea/WeasyPrint/pull/2967) — Don't apply ::first-line style to lines after a page break
- [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research/pull/10377) — fix(fetcher): skip the HTML fallback for PDF fetches
- [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research/pull/8507) — fix(wayback): detect archive.org outages instead of swallowing them
- [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research/pull/8071) — Delete zero-length PDF blob on text-only move (#7925)
- [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research/pull/7974) — fix(exports): strip URL userinfo from LaTeX/BibTeX bibliography links (#7914)
- [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research/pull/7955) — fix(quarto): don't cite [N] missing from Sources
- [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research/pull/7604) — fix(latex): don't cite single [N] missing from Sources
- [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research/pull/7295) — fix(web): delegate fallback formatFileSize to shared formatBytes
- [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research/pull/6481) — fix(vector_stores): report failed cache-root hardening from migrate_legacy_docstores
- [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research/pull/6421) — fix(database): keep held init locks across close_all_databases
- [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research/pull/6230) — fix(settings): type-strict comparison of redacted container leaves
- [gtsteffaniak/filebrowser](https://github.com/gtsteffaniak/filebrowser/pull/2928) — Fix disk-usage overstatement on virtiofs bind mounts (#2894)
- [saulpw/visidata](https://github.com/saulpw/visidata/pull/3236) — [vcf] fix loader halting on folded lines (#3233)
- [nhost/nhost](https://github.com/nhost/nhost/pull/5268) — fix(auth): prevent panic in parseClaims on empty claim path
- [nhost/nhost](https://github.com/nhost/nhost/pull/5028) — fix(constellation): resolve foreign_key_constraint_on against the exact constraint
- [JetBrains/Exposed](https://github.com/JetBrains/Exposed/pull/2968) — docs: Note the single-thread dispatcher deadlock for JDBC suspendTransaction
- [firebase/flutterfire](https://github.com/firebase/flutterfire/pull/18758) — fix(ai): keep auto-executed function turns in TemplateChatSession history
- [firebase/flutterfire](https://github.com/firebase/flutterfire/pull/18705) — fix(auth,web): fail onWaitInitState instead of hanging when the first auth state is an error
- [wasm-bindgen/wasm-bindgen](https://github.com/wasm-bindgen/wasm-bindgen/pull/5354) — guide: document that passing an exported Rust type by value moves it
- [evilmartians/lefthook](https://github.com/evilmartians/lefthook/pull/1654) — fix: avoid slice aliasing between parallel jobs in nested groups
- [evilmartians/lefthook](https://github.com/evilmartians/lefthook/pull/1622) — fix: give each use_stdin job its own stdin reader (shared CachedReader race)
- [evilmartians/lefthook](https://github.com/evilmartians/lefthook/pull/1536) — docs: document files inheritance for grouped jobs
- [getsentry/sentry-javascript](https://github.com/getsentry/sentry-javascript/pull/25807) — fix(core): Only create Supabase db spans when there is a parent span
- [getsentry/sentry-javascript](https://github.com/getsentry/sentry-javascript/pull/25566) — fix(core): preserve span links through beforeSendSpan
- [getsentry/sentry-javascript](https://github.com/getsentry/sentry-javascript/pull/24487) — fix(bun): Respect caller-supplied `runtime` option
- [woodpecker-ci/woodpecker](https://github.com/woodpecker-ci/woodpecker/pull/7534) — Report substitution errors in cli lint and server with custom error
- [woodpecker-ci/woodpecker](https://github.com/woodpecker-ci/woodpecker/pull/7503) — Report SQLite database lock on reads instead of "record not found"
- [woodpecker-ci/woodpecker](https://github.com/woodpecker-ci/woodpecker/pull/7210) — Fix infinite hook pagination loop on Bitbucket Cloud
- [Ylianst/MeshCentral](https://github.com/Ylianst/MeshCentral/pull/8334) — fix: guard trimResults against RangeError on exponent-like WMI strings (#8333)
- [Ylianst/MeshCentral](https://github.com/Ylianst/MeshCentral/pull/8310) — Detect Intel Standard Manageability devices in AMT scanner
- [Ylianst/MeshCentral](https://github.com/Ylianst/MeshCentral/pull/8290) — Fix isMaxType() never calling back on PostgreSQL
- [Ylianst/MeshCentral](https://github.com/Ylianst/MeshCentral/pull/8190) — Prevent server crash on non-numeric TOTP token
- [rrousselGit/riverpod](https://github.com/rrousselGit/riverpod/pull/4873) — fix(riverpod): prevent infinite loop in circular-dependency check (#4872)
- [unovue/reka-ui](https://github.com/unovue/reka-ui/pull/3453) — fix(MonthPicker): use the short month in the cell accessible name
- [unovue/reka-ui](https://github.com/unovue/reka-ui/pull/3269) — fix(RadioGroup): preserve arrow-key selection when keyup precedes deferred focus
- [unovue/reka-ui](https://github.com/unovue/reka-ui/pull/3129) — fix(Splitter): attach keyboard handler to handle remounted after group
- [unovue/reka-ui](https://github.com/unovue/reka-ui/pull/3060) — fix(Popover): respect consumer id on PopoverTrigger
- [unovue/reka-ui](https://github.com/unovue/reka-ui/pull/2972) — fix(Drawer): accept initialFocus/finalFocus elements from another realm
- [vllm-project/semantic-router](https://github.com/vllm-project/semantic-router/pull/3746) — [Bug] Preserve explicit false/0 global values across reconcile
- [vllm-project/semantic-router](https://github.com/vllm-project/semantic-router/pull/3450) — [Bug] Sanitize Postgres-hostile text in Router Replay writes
- [open-telemetry/opentelemetry-go](https://github.com/open-telemetry/opentelemetry-go/pull/8832) — Prevent panic in FixedSizeReservoir for negative sizes
- [likec4/likec4](https://github.com/likec4/likec4/pull/3547) — fix(core): apply element customization in deployment views
- [likec4/likec4](https://github.com/likec4/likec4/pull/3267) — fix(language-server): allow empty title and technology in view customization
- [likec4/likec4](https://github.com/likec4/likec4/pull/3266) — fix(core): apply relationship kind default title to dynamic view steps
- [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows/pull/4080) — fix(plugins): plugin sync outside an AI-DLC project writes nothing and exits 0 (#4077)
- [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows/pull/3340) — fix(test-pro): sensor tools export main(argv) so native fires do not crash
- [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows/pull/1166) — fix: route compiled gate-sensor dispatch through the engine namespace
- [martinblech/xmltodict](https://github.com/martinblech/xmltodict/pull/441) — fix(unparse): reject control characters in text and attribute values
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM/pull/3795) — fix: marca da organização mostra o logo escuro na prévia e deixa removê-lo
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM/pull/1168) — chore(kit): ignora .update.lock e .deskcomm-site-url-avisado
- [TabularisDB/tabularis](https://github.com/TabularisDB/tabularis/pull/1653) — fix(pagination): read a backslash as plain text in SQLite and PostgreSQL strings
- [TabularisDB/tabularis](https://github.com/TabularisDB/tabularis/pull/1562) — fix(web-ui): detect SELECT ... INTO after a backslash-escaped quote
- [TabularisDB/tabularis](https://github.com/TabularisDB/tabularis/pull/1172) — feat(editor): add Copy SQL Without Comments action
- [TabularisDB/tabularis](https://github.com/TabularisDB/tabularis/pull/1116) — fix(i18n): apply system language when Language is set to Auto
- [astropy/astropy](https://github.com/astropy/astropy/pull/20393) — Fix out-of-bounds read in fast sigma_clip when all values are rejected
- [amber-lang/amber](https://github.com/amber-lang/amber/pull/1179) — fix(compiler): re-evaluate while condition each iteration
- [amber-lang/amber](https://github.com/amber-lang/amber/pull/1170) — fix(std): temp_dir_create auto-delete removes every registered directory
- [python/typeshed](https://github.com/python/typeshed/pull/16922) — [vobject] Update to ~=0.9.10
- [python/typeshed](https://github.com/python/typeshed/pull/16909) — [Markdown] Update to ~=3.11.4
- [python/typeshed](https://github.com/python/typeshed/pull/16840) — Widen fromstringlist sequence param to Iterable
- [python/typeshed](https://github.com/python/typeshed/pull/16658) — Fix ttk.OptionMenu command callback parameter type
- [python/typeshed](https://github.com/python/typeshed/pull/16380) — Fix type of ssl.Options.OP_ALL
- [yuin/goldmark](https://github.com/yuin/goldmark/pull/581) — fix(extension): strip trailing punctuation exposed by an unmatched ')' in linkify
- [alecthomas/chroma](https://github.com/alecthomas/chroma/pull/1500) — Recover iterator panics in HTML and SVG formatters
- [alecthomas/chroma](https://github.com/alecthomas/chroma/pull/1395) — fix(lexers): recognize .cppm files as C++
- [uptrace/bun](https://github.com/uptrace/bun/pull/1432) — fix(pgdialect): return an error instead of panicking on empty array input
- [element-hq/synapse](https://github.com/element-hq/synapse/pull/20245) — Clarify admin API docs for per-user ratelimit overrides
- [storytold/soundcraft](https://github.com/storytold/soundcraft/pull/1476) — Compensate a hosted instrument's latency
- [vuejs/eslint-plugin-vue](https://github.com/vuejs/eslint-plugin-vue/pull/3134) — fix(no-undef-properties): support `...toRefs(reactive({}))` in setup() return
- [skyhook-io/radar](https://github.com/skyhook-io/radar/pull/1912) — fix(audit): honor pod-level resources in missing request/limit checks
- [wal-g/wal-g](https://github.com/wal-g/wal-g/pull/2598) — mysql: copy fetched variable strings out of the connection buffer
- [rust-ndarray/ndarray](https://github.com/rust-ndarray/ndarray/pull/1618) — docs: add column_stack to ndarray-for-numpy-users guide
- [yacy/yacy_search_server](https://github.com/yacy/yacy_search_server/pull/835) — Write yacy.conf with alphabetically sorted keys
- [itchyny/gojq](https://github.com/itchyny/gojq/pull/328) — Fix isnan to return false for non-numbers to match jq
- [itchyny/gojq](https://github.com/itchyny/gojq/pull/312) — fix indexing and slicing a number literal after a unary operator
- [luarocks/luarocks](https://github.com/luarocks/luarocks/pull/1941) — fix(deps): keep namespace when pinning namespaced dependencies
- [tarantool/tarantool](https://github.com/tarantool/tarantool/pull/13640) — json: fix integer overflow when parsing a path index
- [tarantool/tarantool](https://github.com/tarantool/tarantool/pull/13559) — salad/bloom: fix integer overflow in bloom_create
- [tarantool/tarantool](https://github.com/tarantool/tarantool/pull/13226) — digest: make base64_encode_bufsize() exact
- [ashvardanian/StringZilla](https://github.com/ashvardanian/StringZilla/pull/342) — Add: Reverse-order SWAR serial backends for 2-4 byte needles
- [Armur-Ai/Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI/pull/94) — fix(exploit): validate cleanup_command against scope before registering
- [Armur-Ai/Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI/pull/75) — feat(tools): add whatweb adapter (web tech fingerprinting)
- [Armur-Ai/Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI/pull/73) — feat(tools): add wafw00f adapter (WAF detection)
- [Armur-Ai/Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI/pull/72) — feat(tools): add feroxbuster adapter (fast recursive content discovery)
- [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk/pull/502) — fix(updates): add HTTP timeout and always close body in update checker (#445)
- [gluesql/gluesql](https://github.com/gluesql/gluesql/pull/2060) — Apply table alias column names when copying CTAS schemas
- [gluesql/gluesql](https://github.com/gluesql/gluesql/pull/2039) — Reject DELETE with multiple tables in FROM
- [TheDan64/inkwell](https://github.com/TheDan64/inkwell/pull/741) — Support get/set_alignment on atomicrmw and cmpxchg instructions
- [TheDan64/inkwell](https://github.com/TheDan64/inkwell/pull/729) — Fix StructValue field access for zeroinitializer constants
- [teal-language/tl](https://github.com/teal-language/tl/pull/1169) — fix: resolve type aliases when lowering 'is' to Lua (#1149)
- [numaproj/numaflow](https://github.com/numaproj/numaflow/pull/3644) — docs: use content tabs for session reduce examples. Fixes #3030
- [rafamadriz/friendly-snippets](https://github.com/rafamadriz/friendly-snippets/pull/638) — fix(vue): correct defineEmitsTS call signature
- [CrossGL/crosstl](https://github.com/CrossGL/crosstl/pull/5215) — GLSL ES output: write integer literals used as floats in the float type
- [CrossGL/crosstl](https://github.com/CrossGL/crosstl/pull/4333) — fix(spirv,wgsl): build a structure member given as a brace list with its own type
- [CrossGL/crosstl](https://github.com/CrossGL/crosstl/pull/3787) — fix(glsl): spell draw-parameter built-ins for the target version in every stage
- [CrossGL/crosstl](https://github.com/CrossGL/crosstl/pull/3695) — fix(opencl): import a __local pointer local with its initializer
- [CrossGL/crosstl](https://github.com/CrossGL/crosstl/pull/3621) — fix(hip): count every __constant__ before numbering kernel parameters
- [CrossGL/crosstl](https://github.com/CrossGL/crosstl/pull/3321) — fix(opencl): read a typedef vector literal as a vector constructor
- [CrossGL/crosstl](https://github.com/CrossGL/crosstl/pull/2805) — fix(semantics): read sampler feedback kinds as values, not types
- [ash-project/ash](https://github.com/ash-project/ash/pull/2947) — fix: return an invalid error for sort input that is not a string or list
- [theagentrouter/agent-router](https://github.com/theagentrouter/agent-router/pull/2636) — fix(mcpproxy): match application/json ignoring charset parameter
- [XRPLF/xrpl-dev-portal](https://github.com/XRPLF/xrpl-dev-portal/pull/3924) — TOML checker: show error message instead of crashing on missing/invalid toml
- [apache/mahout](https://github.com/apache/mahout/pull/1475) — [QDP] Normalize QuantumDataLoader encoding names to canonical case
- [c-ares/c-ares](https://github.com/c-ares/c-ares/pull/1435) — ares_process: only probe failed servers on QUERY requests
- [carapace-sh/carapace-bin](https://github.com/carapace-sh/carapace-bin/pull/3773) — fix(npm): don't panic on search results without a description
- [LargeModGames/spotatui](https://github.com/LargeModGames/spotatui/pull/800) — fix(library): refetching the first saved page drops stale later pages
- [LargeModGames/spotatui](https://github.com/LargeModGames/spotatui/pull/620) — fix(tui): draw an empty titled table while library sections load
- [kptdev/kpt](https://github.com/kptdev/kpt/pull/4750) — Accept scp-style and local upstream.git.repo values in Kptfile validation
- [cloudflare/workers-oauth-provider](https://github.com/cloudflare/workers-oauth-provider/pull/323) — fix: keep createClient() clients permanent in updateClient()
- [fluttercommunity/plus_plugins](https://github.com/fluttercommunity/plus_plugins/pull/3967) — fix(battery_plus): invoke client.close() on Linux batteryState getter
- [unstablebuild/rune](https://github.com/unstablebuild/rune/pull/135) — Fix w stepping over empty lines in vi mode
- [cypht-org/cypht](https://github.com/cypht-org/cypht/pull/2124) — fix(backend): server config corruption when DEFAULT_SETTING_NO_PASSWORD_SAVE is enabled
- [stats-organization/github-stats-extended](https://github.com/stats-organization/github-stats-extended/pull/615) — feat(gist-card): add disable_animations option
- [papis/papis](https://github.com/papis/papis/pull/1240) — Share a single bibliography when exporting multiple CSL documents
- [mex-memory/mex](https://github.com/mex-memory/mex/pull/238) — fix(graph): admit impact grounding records before callers and source
- [mex-memory/mex](https://github.com/mex-memory/mex/pull/215) — fix(graph): report uninspected status fields as not inspected
- [Twigpine/zero](https://github.com/Twigpine/zero/pull/1054) — fix(mcp): reject a server-initiated request as a streamable-HTTP response
- [LuxAlgo/Vela](https://github.com/LuxAlgo/Vela/pull/321) — Tidy the emptied pane legend when upsert re-routes a row
- [LuxAlgo/Vela](https://github.com/LuxAlgo/Vela/pull/240) — Fix tab crash when a price pane spans only a rounding-error sliver
- [traceroot-ai/traceroot](https://github.com/traceroot-ai/traceroot/pull/2352) — docs(integrations): document OpenAI-compatible providers (xAI, Moonshot, Z.AI)
- [solana-foundation/solana-go](https://github.com/solana-foundation/solana-go/pull/490) — fix(keys): FindProgramAddress must not mutate/alias caller's seed slice
- [mxsm/rocketmq-rust](https://github.com/mxsm/rocketmq-rust/pull/10893) — [ISSUE #10865]🧪Cover HandlerChain cursor behavior after terminal handlers
- [mxsm/rocketmq-rust](https://github.com/mxsm/rocketmq-rust/pull/10757) — [ISSUE #10714]✨Avoid quadratic-time hex decoding in string_to_bytes
- [mxsm/rocketmq-rust](https://github.com/mxsm/rocketmq-rust/pull/10109) — [ISSUE #10063]📝Add Apache 2.0 headers in rocketmq-runtime
- [mxsm/rocketmq-rust](https://github.com/mxsm/rocketmq-rust/pull/10076) — docs(admin-tui): add Apache 2.0 license header to rocketmq-admin-tui
- [libredb/libredb-studio](https://github.com/libredb/libredb-studio/pull/1166) — docs(backlog): point D39 and D44 at symbols and bring their counts up to date
- [libredb/libredb-studio](https://github.com/libredb/libredb-studio/pull/1157) — fix(connection-form): reset connection-scoped fields before applying a new edit target (#1156)
- [libredb/libredb-studio](https://github.com/libredb/libredb-studio/pull/1153) — docs(providers): state objectKinds in the capabilities section of five provider docs
- [libredb/libredb-studio](https://github.com/libredb/libredb-studio/pull/1137) — fix(kafka): report a malformed read request as a query error
- [libredb/libredb-studio](https://github.com/libredb/libredb-studio/pull/1090) — fix(trino): hold nextUri links to the connection's own origin
- [libredb/libredb-studio](https://github.com/libredb/libredb-studio/pull/1035) — fix(schema-diff): emit ClickHouse MATERIALIZED/ALIAS/EPHEMERAL columns without DEFAULT in ADD COLUMN and CREATE TABLE
- [mozilla/grcov](https://github.com/mozilla/grcov/pull/1532) — Report a clearer error when .gcda files are found without .gcno files
- [Arize-ai/openinference](https://github.com/Arize-ai/openinference/pull/4153) — fix(portkey): record only caller-set params and surface tools from kwargs
- [Arize-ai/openinference](https://github.com/Arize-ai/openinference/pull/4015) — fix(litellm): set ERROR status on streaming spans that fail mid-stream
- [reticlehq/reticle](https://github.com/reticlehq/reticle/pull/1159) — fix(server): verify change answers unknown for a contradiction in unattributed flows (#1127)
- [reticlehq/reticle](https://github.com/reticlehq/reticle/pull/1158) — fix(init): call a directory with only HTML a static page, not a wrong directory (#1152)
- [reticlehq/reticle](https://github.com/reticlehq/reticle/pull/1157) — fix(init): --app names the ecosystem when the directory is not a JS project (#1153)
- [henriquesebastiao/downtify](https://github.com/henriquesebastiao/downtify/pull/577) — Stop concurrent downloads corrupting the shared cookies.txt
- [henriquesebastiao/downtify](https://github.com/henriquesebastiao/downtify/pull/457) — Keep the Queue tab put while a batch downloads
- [henriquesebastiao/downtify](https://github.com/henriquesebastiao/downtify/pull/413) — Fix reconcile removing valid slskd leave-in-place tracks
- [marcosnils/bin](https://github.com/marcosnils/bin/pull/308) — fix(assets): name bare bzip2/xz binaries after the asset
- [emoon/rust_minifb](https://github.com/emoon/rust_minifb/pull/443) — Fix numpad keys dropped on X11 with NumLock off
- [emoon/rust_minifb](https://github.com/emoon/rust_minifb/pull/428) — fix: include payload in Error Display impl (#426)
- [karlomikus/bar-assistant](https://github.com/karlomikus/bar-assistant/pull/630) — Tolerate invalid default currency code when loading a bar
- [Xilinx/finn](https://github.com/Xilinx/finn/pull/1688) — Fix estimate-only build crash in OuterShuffle when Vivado is not configured
- [hookdeck/outpost](https://github.com/hookdeck/outpost/pull/1200) — chore(deps): bump x/net to v0.62.0 and mongo-driver to v2.9.2 for security fixes
- [hookdeck/outpost](https://github.com/hookdeck/outpost/pull/1180) — Bump Go toolchain to 1.27.3 (CVE-2026-111943)
- [hookdeck/outpost](https://github.com/hookdeck/outpost/pull/1148) — chore(deps): bump go to 1.27.2 and x/net, x/text for security fixes
- [hookdeck/outpost](https://github.com/hookdeck/outpost/pull/1085) — fix(destregistry): include credentials in publisher cache key
- [jaraco/inflect](https://github.com/jaraco/inflect/pull/271) — Raise NumOutOfRangeError from tenfn instead of leaking IndexError (#242)
- [nih-at/libzip](https://github.com/nih-at/libzip/pull/692) — Fix changing compression method of encrypted entries
- [nih-at/libzip](https://github.com/nih-at/libzip/pull/665) — Mark newly added entries deleted when unchanged
- [lune-org/lune](https://github.com/lune-org/lune/pull/419) — Fix CFrame.lookAt producing incorrect rotations
- [pallets-eco/flask-debugtoolbar](https://github.com/pallets-eco/flask-debugtoolbar/pull/307) — Fix SQL SELECT/EXPLAIN views with SQLAlchemy 2
- [HtmlUnit/htmlunit](https://github.com/HtmlUnit/htmlunit/pull/1189) — Respect the force argument in DOMTokenList.toggle()
- [HtmlUnit/htmlunit](https://github.com/HtmlUnit/htmlunit/pull/1177) — MockWebConnection: implement Serializable
- [vas3k/vas3k.club](https://github.com/vas3k/vas3k.club/pull/1506) — Preserve type/ordering when searching from the topbar (#1206)
- [vas3k/vas3k.club](https://github.com/vas3k/vas3k.club/pull/1505) — Fix badges.json 500 on any user with badges: guard null post/comment in to_dict
- [vas3k/vas3k.club](https://github.com/vas3k/vas3k.club/pull/1504) — Fix FieldError in GET /user/&lt;slug&gt;/badges.json (#1476)
- [grafana/gcx](https://github.com/grafana/gcx/pull/1394) — fix(datasources): honour --limit for SQL datasources in generic query
- [kdabir/has](https://github.com/kdabir/has/pull/99) — Make HAS_ALLOW_UNSAFE case insensitive (closes #35)
- [PaesslerAG/gval](https://github.com/PaesslerAG/gval/pull/117) — Propagate error from callables with an error-only result
- [OWASP/cve-lite-cli](https://github.com/OWASP/cve-lite-cli/pull/1092) — test: add coverage for the config subcommand (show, set, unset)
- [OWASP/cve-lite-cli](https://github.com/OWASP/cve-lite-cli/pull/1006) — test: add unit coverage for src/cli/config.ts (#1002)
- [cockroachdb/apd](https://github.com/cockroachdb/apd/pull/155) — apd: fix Modf, Floor and Ceil when the result aliases the operand
- [cockroachdb/apd](https://github.com/cockroachdb/apd/pull/152) — Respect rounding mode when quantizing sub-ULP values
- [kvyatkovskys/KVKCalendar](https://github.com/kvyatkovskys/KVKCalendar/pull/400) — Fix multi-day events not shown across a month boundary in month view (#393)
- [getsentry/sentry-dotnet](https://github.com/getsentry/sentry-dotnet/pull/5841) — fix: don't label upstream-unsampled transactions as backpressure
- [getsentry/sentry-dotnet](https://github.com/getsentry/sentry-dotnet/pull/5602) — meta: add GitHub pull request template
- [getsentry/sentry-dotnet](https://github.com/getsentry/sentry-dotnet/pull/5599) — fix: Throw ArgumentException for empty traceId in DynamicSamplingContext
- [tonkeeper/ton-assets](https://github.com/tonkeeper/ton-assets/pull/5809) — Add wVIZ (Wrapped VIZ) jetton
- [termio-sh/termio](https://github.com/termio-sh/termio/pull/253) — Allow a self-hosted or custom tunnel relay
- [nusmodifications/nusmods](https://github.com/nusmodifications/nusmods/pull/4577) — test(website): migrate simple component tests from Enzyme to React Testing Library
- [xssnick/tonutils-go](https://github.com/xssnick/tonutils-go/pull/392) — fix(address): prevent panic in UnmarshalJSON on short EXT/VAR data
- [AgentiLoop/Agent](https://github.com/AgentiLoop/Agent/pull/41) — docs(readme): add build-from-source Troubleshooting section (closes #32)
- [AgentiLoop/Agent](https://github.com/AgentiLoop/Agent/pull/40) — test: add ToolErrorClassifierTests as single home for classifier coverage
- [AgentiLoop/Agent](https://github.com/AgentiLoop/Agent/pull/38) — docs(faq): add Setup & Providers section (closes #30)
- [vrc-get/vrc-get](https://github.com/vrc-get/vrc-get/pull/3204) — Fix parsing Unity versions with git/respin metadata suffix
- [fancy-regex/fancy-regex](https://github.com/fancy-regex/fancy-regex/pull/288) — Track multiple capture groups with the same name in the parser
- [fancy-regex/fancy-regex](https://github.com/fancy-regex/fancy-regex/pull/279) — Fix capture_names() panic on zero-repeated named group
- [hjson/hjson-go](https://github.com/hjson/hjson-go/pull/96) — Treat a decimal point with no following digit as a quoteless string
- [hjson/hjson-go](https://github.com/hjson/hjson-go/pull/84) — Decode \u surrogate pairs in quoted strings
- [Ruhan-Wang/Harness_Handbook](https://github.com/Ruhan-Wang/Harness_Handbook/pull/1) — docs: add Russian translation and language selector
- [joinmarket-webui/jam](https://github.com/joinmarket-webui/jam/pull/1439) — feat(slider): add opt-in companion numeric input
- [gopacket/gopacket](https://github.com/gopacket/gopacket/pull/169) — fix(layers): guard USBRequestBlockSetup against short input (index out of range)
- [gpustack/gguf-parser-go](https://github.com/gpustack/gguf-parser-go/pull/54) — fix: bound the declared array length in ReadArray before allocating
- [OpsiMate/OpsiMate](https://github.com/OpsiMate/OpsiMate/pull/998) — [FIX]: Add unit tests for alert history range filtering and entry selection
- [open-feature/go-sdk](https://github.com/open-feature/go-sdk/pull/593) — fix(multi): map FLAG_NOT_FOUND and TARGETING_KEY_MISSING to ErrorReason
- [dmarcguardhq/parse-dmarc](https://github.com/dmarcguardhq/parse-dmarc/pull/189) — Bound report decompression to stop a gzip/zip bomb (remote DoS)
- [nicklockwood/Chess](https://github.com/nicklockwood/Chess/pull/12) — Fix castling without rook and false checkmate on en passant escape
- [Indosaram/hwpers](https://github.com/Indosaram/hwpers/pull/9) — fix: avoid panic in layout when a section has no page definition
- [oiweiwei/go-msrpc](https://github.com/oiweiwei/go-msrpc/pull/157) — ndr: bound string length before allocating to prevent DoS
- [SigNoz/dashboards](https://github.com/SigNoz/dashboards/pull/420) — fix(ecs): CPU Usage panels label raw CPU units as percent
- [YuhanLiin/micropb](https://github.com/YuhanLiin/micropb/pull/46) — Limit the nesting depth of decoded submessages
- [sonirico/go-hyperliquid](https://github.com/sonirico/go-hyperliquid/pull/172) — fix: don't silently use 0 when a wire price/size fails to parse (market order at 0)
- [hiero-ledger/hiero-sdk-go](https://github.com/hiero-ledger/hiero-sdk-go/pull/1822) — fix: reject entity ID strings with an empty checksum
- [stylelint-stylistic/stylelint-stylistic](https://github.com/stylelint-stylistic/stylelint-stylistic/pull/406) — Walk comments iteratively in nextNonCommentNode to avoid stack overflow
- [at-wat/ebml-go](https://github.com/at-wat/ebml-go/pull/225) — Reject invalid fixed-lace size in NewFixedUnlacer
- [gomlx/go-huggingface](https://github.com/gomlx/go-huggingface/pull/57) — safetensors: bounds-check tensor data_offsets before slicing
- [zodl-inc/zodl-ios](https://github.com/zodl-inc/zodl-ios/pull/2043) — fix(utils): guard Array.chunked against non-positive size
- [lirantal/anti-trojan-source](https://github.com/lirantal/anti-trojan-source/pull/37) — fix(cli): guard process.stdin.unref for non-TTY environments
- [dbeaver/dbeaver-jdbc-libsql](https://github.com/dbeaver/dbeaver-jdbc-libsql/pull/64) — fix(libsql): correct escape() no-quote guard (was == 1, should be == -1)
- [aquasecurity/trivy-checks](https://github.com/aquasecurity/trivy-checks/pull/594) — fix(GCP-0039): allow TLS 1.3
- [KSD-CO/rust-rule-engine](https://github.com/KSD-CO/rust-rule-engine/pull/95) — Return an error instead of panicking on non-numeric operands
- [jgm/typst-hs](https://github.com/jgm/typst-hs/pull/103) — Return an error instead of crashing on integer division by zero
- [antonellof/frink](https://github.com/antonellof/frink/pull/26) — fix(gguf): bound array length and nesting depth (closes #25)
- [antonellof/frink](https://github.com/antonellof/frink/pull/24) — fix(gguf): bound allocations sized by untrusted header counts
- [gomlx/onnx-gomlx](https://github.com/gomlx/onnx-gomlx/pull/92) — onnx: reject negative tensor dimensions instead of panicking
- [Flagsmith/flagsmith-js-client](https://github.com/Flagsmith/flagsmith-js-client/pull/421) — fix: accept IFlagsmithTrait in identify() traits, matching setTraits()
- [mojatter/s2](https://github.com/mojatter/s2/pull/190) — s3api: cap DeleteObjects and CompleteMultipartUpload request bodies (remote OOM)
- [coregx/gxpdf](https://github.com/coregx/gxpdf/pull/93) — fix: prevent panic on TTF table offset/length overflow
- [coregx/gxpdf](https://github.com/coregx/gxpdf/pull/92) — Bound stream content read by bytes present, not by untrusted /Length
- [AloysHF/Native32Emu](https://github.com/AloysHF/Native32Emu/pull/118) — fix: reject index 0 in resource getters instead of underflowing
- [RustCFML/RustCFML](https://github.com/RustCFML/RustCFML/pull/416) — Bound expression recursion depth to prevent stack overflow on deeply nested source
- [vbasky/revelo](https://github.com/vbasky/revelo/pull/9) — fix: prevent panics in EXIF/TIFF tag parsing on truncated input
- [Upstarts/editor.js-kit-ios](https://github.com/Upstarts/editor.js-kit-ios/pull/32) — Fix collection view crash while scrolling (#31)
- [scigolib/hdf5](https://github.com/scigolib/hdf5/pull/63) — fix: prevent panic on B-tree node with EntriesUsed=0xFFFF
- [byte271/6cy](https://github.com/byte271/6cy/pull/1) — fix: reject oversized codec_count in Superblock::read (OOB panic)
- [swiftlang/docs](https://github.com/swiftlang/docs/pull/156) — Fix grammar in README (its own; provide a library)
- [Unleash/unleash-rust-sdk](https://github.com/Unleash/unleash-rust-sdk/pull/137) — feat: back off polling based on HTTP status codes
- [Eyevinn/hi264](https://github.com/Eyevinn/hi264/pull/33) — fix: bound the CABAC mb_qp_delta unary loop (#30)
- [Eyevinn/hi264](https://github.com/Eyevinn/hi264/pull/24) — Prevent decoder crashes on malformed H.264 input (fuzz-found)
- [grafana/grafana-pathfinder-app](https://github.com/grafana/grafana-pathfinder-app/pull/2599) — test(content-renderer): hold the settle timer in the conditional completion test
- [grafana/grafana-pathfinder-app](https://github.com/grafana/grafana-pathfinder-app/pull/2402) — Clean up orphaned PR-preview progress records
- [grafana/grafana-pathfinder-app](https://github.com/grafana/grafana-pathfinder-app/pull/2335) — Remove unreachable inSidebar code from MyLearningTab
- [grafana/grafana-pathfinder-app](https://github.com/grafana/grafana-pathfinder-app/pull/1960) — fix(block-editor): stop trapping authors in JSON mode over a pre-existing duplicate heading
- [ostapondo/Plonk](https://github.com/ostapondo/Plonk/pull/48) — test: cover UpdateManager's install decision
- [bpmn-io/bpmn-js-element-templates](https://github.com/bpmn-io/bpmn-js-element-templates/pull/302) — fix(properties-panel): hide template group if only incompatible templates apply
- [near/near-token-rs](https://github.com/near/near-token-rs/pull/28) — fix: reject '+' sign in token amount parsing (silently mis-parsed)
- [near/near-gas-rs](https://github.com/near/near-gas-rs/pull/38) — fix: reject '+' sign in gas amount parsing (silently mis-parsed)
- [ston-fi/tongrid-lib](https://github.com/ston-fi/tongrid-lib/pull/5) — fix(client): connect to https:// endpoints over TLS
- [ston-fi/tongrid-lib](https://github.com/ston-fi/tongrid-lib/pull/2) — fix(db): clamp latest-tx seqno and skip non-positive wallet limits
