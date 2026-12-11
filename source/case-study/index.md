---
title: "Case study: AI agents that ship code maintainers merge"
layout: page
lang: en
---

**In short:** since July 2026 my AI coding agents opened **552 pull requests** to **310 open-source repositories** I don't own. Maintainers merged **295** of them in **169 repositories**, which is **72%** of the PRs they decided on. Since the fully unattended pipeline went live on Sep 30, that rate is **80%**. The agents spend about **$6 of model usage per PR opened**.

Every number here can be checked on GitHub ([merged PRs](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Achiliec+-user%3Achiliec+-org%3Aviz-cx+-org%3ANxtGnSft+-org%3AAxveer+-org%3AAxveer-East+-org%3AVIZ-Blockchain+-org%3Acube-worlds+-user%3AMaxmarok+-org%3ASymplastLLC+created%3A%3E%3D2026-07-01&type=pullrequests)). Data as of Dec 11, 2026.

## The problem

AI coding agents write code quickly. The hard part is getting that code accepted by people who owe you nothing. An open-source maintainer reviewing a stranger's PR is the strictest reviewer there is: no shared context, no obligation to merge, and every bad PR costs them time. If agents can pass that review at scale, they can pass review inside your company.

## What I built

A pipeline that runs on its own, around the clock, on one small server:

1. **Gate.** A script scans open issues across GitHub and drops anything unclear, design-level, already claimed, or impossible to verify on this machine. Since Sep 30 it has reviewed **8,271 issues** and passed only **202** (2.4%) to an agent.
2. **Fix and prove.** The agent reproduces the bug, writes a test that fails, fixes the code, and shows the test passing. If it can't produce that proof, it drops the issue. A skipped run costs nothing; a wrong PR costs reputation.
3. **Open the PR** in the project's own format: its PR template, changelog rules and commit style.
4. **Protect goodwill.** At most 2 open PRs per repository, a 60-day cooldown after a rejection, and no second PR to the same repository within 48 hours.
5. **Follow up.** When a maintainer asks for changes, a separate scheduled job helps make them, then pushes and replies on the thread.

Underneath: agent context files and conventions, a review protocol, session memory, model pinning with a fallback model, health checks, and failure tracking for every scheduled job.

## Results

- **295 merged PRs** in **169 repositories**: Go (74), TypeScript (63), Python (60), Rust (44) and others.
- **54 merges** in projects with **10,000+ stars**, and **128** in projects with 5,000+.
- Median **2.3 days** from opening a PR to merge.
- Of the 115 PRs closed without merging, maintainers closed 98. The rest were closed by bots or withdrawn by me.
- **142 PRs** are still open and waiting for review.

Selected merged PRs:

| Project | Stars | Fix |
|---|---|---|
| [rclone](https://github.com/rclone/rclone/pull/9912) | 62k | Crash when creating an archive to stdout |
| [Tencent WeKnora](https://github.com/Tencent/WeKnora/pull/2927) | 39k | Verify OIDC id_token signatures via JWKS (security) |
| [Modular (Mojo)](https://github.com/modular/modular/pull/6978) | 30k | Abort on negative length in `List.shrink` |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI/pull/10394) | 29k | Guard result downloads against SSRF (security) |
| [eslint](https://github.com/eslint/eslint/pull/21322) | 28k | Wrong autofix for async function bases |
| [langchainjs](https://github.com/langchain-ai/langchainjs/pull/11625) | 18k | Recognize new reasoning models |
| [telegraf](https://github.com/influxdata/telegraf/pull/20376) | 18k | Leaked SNMP connections on stop |
| [direnv](https://github.com/direnv/direnv/pull/1622) | 16k | PowerShell export order bug |
| [Leantime](https://github.com/Leantime/leantime/pull/3750) | 12k | Open redirect in 2FA verification (security) |
| [node-canvas](https://github.com/Automattic/node-canvas/pull/2622) | 11k | Rounding error in `getImageData` |

## Cost

Between Sep 30 and Dec 11 the pipeline ran **2,470** agent sessions, at an average of **13 minutes** each, for about **$1,170** of model usage. In that time 188 PRs were opened, about **$6 per PR**. Most runs end in a decision not to ship, and that is deliberate.

## What I learned

- **Proof beats confidence.** A failing-then-passing test is what gets the PR merged. Without one, I don't ship it.
- **Most of the work is choosing what not to do.** 97.6% of the issues reviewed were rejected. After that strict gate went live on Sep 30, the merge rate rose from 72% overall to 80%.
- **Respecting the reviewer is a technical requirement.** Per-repository caps, cooldowns and the project's own PR format are what keep maintainers saying yes.
- **Operations matter as much as prompts.** Pinned models, a fallback model, health checks and cost tracking keep the system running unattended.

## What this means for your team

I help product teams bring this way of working into their own codebase in 4–8 weeks: agent context for your repository, verification gates in CI, review rules, and cost controls. I measure success by merged, working code, not by demos.

Contact: [vovababin@gmail.com](mailto:vovababin@gmail.com) · [Telegram](https://t.me/babin) · [LinkedIn](https://linkedin.com/in/vovababin)
