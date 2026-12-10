---
title: Replacing GKE, Terraform and GCS with one Kamal host for a Google Ads SaaS
date: 2026-10-02 10:00:00
tags: [kamal, kubernetes, devops, terraform]
categories:
---
I work on a Google Ads campaign-management SaaS. It ran on GKE, Cloud SQL, Memorystore, a GCS bucket and Terraform. In June I moved it to one small VPS deployed with Kamal, with uploads on the local disk. The old `infra/` and `k8s/` directories were 35 files and 2,809 lines, 1,136 of them Terraform across 18 `.tf` files. The new deploy config is a `config/deploy.yml`, a `.kamal/secrets` file and one hook script. <!-- more -->

## What went away

The decision was to shrink the product, not rewrite it. Google Ads stays. Every other ad platform goes. Counting on the pre-change tree:

- 7 non-Google adapter files plus a 13-file `meta/` directory: 11,865 lines.
- `infra/` and `k8s/`: 35 files, 2,809 lines.
- `cloudbuild.yaml`, `vercel.json`, the dev `docker-compose.yml` and the deploy workflow.
- 13 GitHub workflows, many of them release and notification automation. Most of those went too.

Those counts come from the old tree, not from a diff of the new one. The slimmed repo lives elsewhere, so treat the numbers as "what was deleted", not as an exact net diff.

I deleted with the compiler. Remove the adapter registry entries, delete the files, run `pnpm type-check`, and fix each error by removing the dead branch. No stubs. When the gates were green the monorepo type-check passed 6 of 6 packages, the API had 1,399 tests and the agent had 99. One thing I left alone on purpose: the `Platform` enum still has values for the removed platforms. Dropping enum values is a risky migration for no functional gain.

## What replaced the managed services

| Before | After |
|---|---|
| GKE + Terraform | Kamal, one host, kamal-proxy with Let's Encrypt |
| Cloud SQL | Postgres on the host's shared platform network |
| Memorystore | a Redis accessory |
| GCS bucket | a host-mounted volume |
| Secret Manager | SOPS, same as [my other apps](/post/46-apps-on-5-servers-with-Kamal-SOPS-and-age-solo/) |

Redis stays because BullMQ, sessions and rate limiting all need it. Postgres ended up shared with the other things on that host, not as a per-app accessory, which is not what the first plan said.

## Storage without signed URLs

The GCS version of `storage.ts` was 251 lines. The browser asked for a signed URL and uploaded straight to the bucket. Locally there is no such thing, so I added an authenticated `PUT /api/upload` and served `/uploads/...` from the volume.

The first draft was bad. An automated review caught four problems in that single commit:

- The upload endpoint accepted writes without a session.
- The client could choose any path, so it could write into another project's folder.
- The path check was `startsWith(ROOT)`, and `/data/assets2` matches `/data/assets`.
- Uploaded files were served from the app origin, so a stored HTML file was a stored XSS.

The fix is the part worth keeping. The upload request returns an HMAC token bound to the exact path, and the `PUT` verifies it. The path check now requires a separator and rejects null bytes. `/uploads` is served with `nosniff` and `Content-Security-Policy: default-src 'none'; sandbox`. I added 8 tests for it, and the API suite went from 1,399 to 1,407.

The Vertex video feature was the only thing that needed a `gs://` output bucket. I deleted it instead of keeping one bucket alive for it. That made "no GCS at all" true.

## The trickiest part of the cutover

It was not the code. It was networking between containers.

`kamal setup` worked: image built in about 11 minutes, certificate issued, 18 migrations applied. Then the API and worker could not reach Postgres. My post-deploy hook attached containers to the shared Docker network, but only the `web` role got attached. I had written it assuming Kamal sets `KAMAL_ROLE` inside the hook. It does not. The fix was to list containers by their Docker labels and attach all of them.

Two smaller things in the same hour. The health check path for basic auth was exempt, but `/version` was not, so the smoke test got a 401. And Kamal builds from the HEAD commit, not your working tree, so every fix had to be committed and merged before I could redeploy it.

Before that, the bootstrap script moved sshd to a new port before the firewall allowed it. I locked myself out and recovered through the provider's web console. The script now opens the new port first. That one was entirely my mistake: the order was written down as a pending step and I did not connect it.

## What got simpler

- One place to look. Deploys are `kamal deploy`, about 4 to 6 minutes.
- No cluster upgrades, no node pools, no IAM bindings.
- The agent role is switched off with `DISABLE_AGENT=true` until I decide on a model provider. Turning it off was one flag and one block of config.

## What got riskier

- Single host. If it dies, the product is down until I rebuild it. The design doc says this plainly and accepts it.
- The box has 2 GB of RAM. I added 8 GB of swap during bootstrap. The notes call it adequate; I would still call it tight.
- Uploaded files now exist in exactly one place. They are covered by the same nightly file backup as my other apps, through the volume list in the host's manifest. I have not written down a restore test for this host in my notes, so for now it is a backup I trust on paper.
- Deploy and backups depend on a repo outside the app's own, so the deploy surface spans two repos.

## Honest closing

This was cheap to do only because the product had already been narrowed to one platform and the app had few moving parts per request. The deletions were the easy 80%. The remaining 20% was one missing Docker network attachment and an upload endpoint that should never have shipped in its first form.

If I did it again I would write the hook against `docker ps` labels from the start, and I would do a restore drill before the first customer file lands on the disk.
