---
title: YouTube blocked my VPS IP, so my SupoClip fork takes file uploads
date: 2026-11-05 22:50:00
tags: [youtube, yt-dlp, supoclip, kamal, devops]
categories:
---
On 2026-10-23 I deployed a fork of the open-source video clipper SupoClip on my own server. On 2026-10-24 I found that YouTube imports did not work: YouTube asked the server's IP to prove it was not a bot. For now the product answer is file upload, which works. The proxy fix exists in the code, but I have not turned it on. <!-- more -->

## What I deployed

[SupoClip](https://github.com/FujiwaraChoki/supoclip) is an open-source project (AGPL-3.0) by FujiwaraChoki and contributors. It takes a long video, transcribes it, picks moments and cuts 9:16 clips with captions. I run a fork for NextGenSoft.

My fork is deploy-only on purpose. The git history has 4 commits from me on top of upstream's 460-odd. They add a `WORKER_MAX_JOBS` setting, an admin script that creates users (sign-up is closed), and the Kamal configs. The stack is a Next.js frontend, a FastAPI backend, an ARQ worker, Postgres, Redis, and Cloudflare R2 for media. The target is a small VPS: 4 shared vCPUs, 15 GB RAM, 21 GB disk. The worker runs one job at a time.

I wrote about the Kamal side in [46 apps on 5 servers with Kamal, SOPS and age, solo](/post/46-apps-on-5-servers-with-Kamal-SOPS-and-age-solo/). One bug from this deploy is worth a line. Kamal's dotenv parser treats `#` as a comment start even in the middle of a line. My `sed 's#...#...#'` in `.kamal/secrets` got cut off, and the database URL broke. The fix was one commit: `fix(kamal): avoid # as sed delimiter in .kamal/secrets (dotenv treats # as comment)`.

## The symptom

I pasted a YouTube URL into the app. The import failed at the length check, and when I got past that, the worker could not download the video.

## How I diagnosed it

First the length check. SupoClip checks video duration before it accepts a job. That check was failing, so I created a YouTube Data API key, restricted it to the server's IPv4 address, and put it in the encrypted secrets as `YOUTUBE_DATA_API_KEY`. I tested it in the live API container. Imports now got past that step.

The download still failed. I ran yt-dlp inside the worker container and got the message everyone who runs it from a server knows:

```
Sign in to confirm you're not a bot
```

I also tried the PO token provider that SupoClip ships as a sidecar container (bgutil). It failed the same way. Both tools run on the same IP, so a failure in both pointed at the address and not at the code. I did not prove this with a control, for example by running the same download from a home connection. My notes call it "upstream, not code", and that is a conclusion from the evidence, not a test I can show you.

## Why datacenter IPs get blocked

This part is general knowledge, not something I measured. Large video sites see a lot of automated traffic from cloud and VPS address ranges. They treat those ranges with more suspicion than home connections. A fresh VPS can land in a range that is already flagged, or the address can be flagged after a few automated requests. Nothing in my code needs to be wrong for this to happen.

I should say what I did not do. I did not look for a way around the check on the server's own address, and I will not write about that. YouTube decides who may download from it. Running a service on top of that decision means accepting that it can say no.

## The product decision

There were three options on the table in my notes.

**File upload.** SupoClip already accepts uploaded files, and it never contacts YouTube. I tested it on the deployment and it works. This is what ships now.

**A paid scraping service.** I tested actors on Apify. One returned nothing on the free tier and still charged. The other worked but, at my measured rate of about 0.55 MB/s and $0.006 per MB, cost roughly $6 to $12 for one hour of video. I rejected it. It also only fixes the download, not the length check.

**A proxy for downloads.** Upstream merged this on 2026-10-21, two days before my deploy: `feat(backend): download YouTube clips through a residential proxy`. It is a setting called `YOUTUBE_PROXY_URL`. When it is set, the download order becomes proxy, API Router, Apify, yt-dlp. When it is empty, the old chain stays. The same release added audio-first downloading and downloading only the needed section, which my notes put at about 0.18 GB per hour of video. That matters because proxy plans are usually billed by traffic.

My notes say this needs no code changes, only a proxy URL in the secrets and a redeploy. I take that from the notes and the `.env.example`. I have not run it.

## Where it stands

The honest state, as of my last notes on 2026-10-24:

- YouTube import on this deployment: blocked.
- File upload: works, and is the only source I have tested end to end.
- Twitch and Kick: advertised by upstream, not tested by me.
- Proxy: recommended in my notes at roughly $3 to $10 a month, not configured. The decision is open.
- The Data API key change is deployed but not committed to the fork's git history. `git status` shows modified `config/deploy.api.yml` and `.kamal/secrets`.

So the post you are reading describes a plan, not a result. I may find that the proxy price estimate is wrong, or that the proxy hits its own blocks. I will not know until I try it.

## What I take from it

If a tool depends on a third party's download endpoint, test that path from the real server before the day you hand it to users. Upload as the fallback is cheap, because the pipeline after the download does not care where the file came from. The app also has a service status banner for downloads. I had to reset it by hand with one SQL update after the incident.

Thanks to the SupoClip maintainers for a project that was easy to fork and deploy. Any app fix I make for this will go upstream as a pull request, not into my fork.
