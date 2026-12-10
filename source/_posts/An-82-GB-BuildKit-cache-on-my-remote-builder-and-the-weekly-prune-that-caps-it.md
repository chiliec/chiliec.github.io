---
title: An 82 GB BuildKit cache on my remote builder, and the weekly prune that caps it
date: 2026-11-07 10:00:00
tags: [docker, buildkit, devops, kamal]
categories:
---
On 2026-09-25 the disk on the server that hosts my Kamal remote builder was at 92%. I ran `docker image prune -a` and got back less than 1 GB. The real culprit was the BuildKit cache: 82 GB, growing with nothing to stop it. One `buildctl prune` and one cron line took the disk from 92% to 45%. <!-- more -->

## Where the builder lives

I deploy my apps with Kamal, as described in [46 apps on 5 servers with Kamal, SOPS and age, solo](/post/46-apps-on-5-servers-with-Kamal-SOPS-and-age-solo/). My laptop is arm64 and the servers are amd64, so a local build means QEMU emulation. Instead, one of my servers builds natively. Kamal points at it through a remote builder, which is a BuildKit container started by buildx's `docker-container` driver.

That server is not a dedicated builder. It also runs apps, so its disk is shared between production and a cache I never look at.

## The symptom

`df` said 92% used, 132 GB. The obvious suspects were old app images, so I pruned them. Almost nothing came back.

The reason is how Kamal keeps rollbacks. It leaves the last few stopped containers of each app around, and every stopped container pins its image. `docker image prune -a` skips images that a container still references, so it had nothing to remove. Pruning images was the wrong tool for this problem.

## Finding it

The cache does not live in the places I was checking. The builder's state sits in a Docker volume named after the builder, something like `buildx_buildkit_<builder-name>0_state`. `docker buildx du` on the box did not show it either, because that command reports the box's default builder, not the one Kamal created.

The number that counts comes from inside the container:

```bash
docker exec <buildkit-container> buildctl du | tail -2
```

My notes from that night have 82 GB for the cache volume and 86.6 GB for the builder at the moment I pruned it. Either way, it was most of the disk.

## Why it never shrank

BuildKit has a garbage collector, but with the `docker-container` driver on this setup it was off. Every build added layers, and nothing ever removed them. A builder shared by many repos is the worst case, because every repo's base layers and build stages pile up in the same volume.

## The fix

I did it by hand first. I pruned the builder down to its 15 GB of most-recently-used layers:

```bash
docker exec "$b" buildctl prune --keep-storage 15000
```

The fleet builder went from 86.6 GB to 13.4 GB. The second builder on the same box was already empty. I also removed 12 older stopped Kamal containers, keeping the newest previous version of each app so rollback still works. Disk usage went from 92% (132 GB) to 45% (64 GB).

Then I made it recurring. This is the line in my infra repo's crontab, which runs weekly on Sunday morning:

```cron
30 5 * * 0 deploy for b in $(docker ps -q -f name=^buildx_buildkit_); do docker exec "$b" buildctl prune --keep-storage 15000 >/dev/null 2>&1; done || true
```

It loops over every container whose name starts with `buildx_buildkit_` and prunes each to 15 GB. On a server with no builder the loop is empty, so the same crontab can go to every box without a guard. 15 GB is enough that recent apps still build warm. Older layers are rebuilt on demand, which costs a slower build and nothing else.

## One trap

`--keep-storage` takes **megabytes**. A bytes value silently prunes nothing: no error, and the cache stays where it was. I caught this while writing the fix and put it in the runbook in bold. Hence `15000` above. If you script this, run `buildctl du` before and after, at least the first time.

## Not the last disk problem

This fixed one cause, not the general problem. On 2026-10-24 another server was back at 88% five days after a manual cleanup. That time the cause was Kamal's rollback containers pinning images: one busy app had five deploys in two days, and the old images added up to about 14 GB. I added a second weekly job there, which drops stopped containers and unused images older than 7 days. Rollback within a week still works. Volumes are never touched.

I wrote about a similar hunt on my laptop in [Where 210 GB of a developer Mac goes](/post/Where-210-GB-of-a-developer-Mac-goes/). The pattern repeats. The big thing is rarely the thing you are pruning, and the tool you reach for first is usually blind to it.

## What I would do differently

I would have set a cap the day I set up the builder. A cache that grows without limit will find the end of the disk eventually, and this one did.

My monitoring alerts at 90% disk, and that alert is only a warning; it does not tell you what is eating the space. The weekly prune is the part that keeps it from coming back.
