---
title: "Porting a GitLab merge bot from API v3 to v4, as an iOS developer writing Scala"
date: 2026-10-05 14:45:00
tags: [gitlab, scala, api, retrospective]
categories:
---
In 2018 I was an iOS developer, and the tool I wanted was written in Scala. [kind-sir](https://github.com/donos-community/kind-sir) is a small bot that watches GitLab merge requests and merges them once they have enough upvotes. Its last commit was from July 2016, and it spoke GitLab API v3, which newer GitLab versions no longer served. I sent four pull requests between August and October 2018. They are still the most recent commits in that repository. <!-- more -->

## What actually changes between two API versions

The first PR only made the version configurable: `/api/v3/…` became `/api/v${apiVersion}/…`, with a new `gitlab-api-version` key in the config. It changed nothing about behaviour and it was merged the same day. That was deliberate. It is the smallest change a maintainer of a dormant project can say yes to, and it let the second PR be only about differences.

The second PR is those differences. There were four, and they are a decent catalogue of how a REST API evolves.

**A resource was renamed.** CI "builds" became "jobs":

~~~scala
val commitsUrl = apiVersion match {
  case 1 | 2 | 3 => api(s"/api/v${apiVersion}/projects/$projectId/builds?scope=success")
  case _ => api(s"/api/v${apiVersion}/projects/$projectId/jobs?scope=success")
}
~~~

**A path was restructured.** Raw file content moved from `repository/raw_blobs/:sha` to `repository/blobs/:sha/raw`.

**An identifier changed meaning.** This is the one that would have hurt. In v3 the merge request endpoints took the global `id`. In v4 they take `iid`, the number that is unique per project and that you see in the URL:

~~~scala
case 1 | 2 | 3 => api(s"…/merge_requests/${request.id}/merge?should_remove_source_branch=true").PUT
case _ => api(s"…/merge_requests/${request.iid}/merge?should_remove_source_branch=true").PUT
~~~

Both are integers. A request built with the wrong one is perfectly valid. It returns "not found", or it addresses a different merge request. For a bot whose job is to press the merge button, that distinction is the whole port. The model gained an `iid` field and every call site picks one explicitly.

**Lists got paginated for real.** More on that below.

I kept the v3 branches. Deleting support for someone else's working setup in a drive-by PR is not mine to decide.

## The page-size shortcut that did not survive

The bot finds its per-project config by listing the repository tree and looking for `.kind_sir.conf`. In the v4 port I appended `?per_page=1000` to that request. In October I opened a one-line PR to raise the limit for merge requests the same way. It was closed the same day, unmerged. GitLab caps `per_page` at 100, so asking for more only looks like a fix.

The replacement, twelve days after that, follows the `X-Next-Page` response header until it runs out:

~~~scala
def fetchMergeRequests(project: Project, page: Int = 1): Future[List[MergeRequest]] = {
  val requestsUrl = api(s"/api/v${apiVersion}/projects/${project.id}/merge_requests?page=${page}&state=opened&per_page=100&wip=no")
  Http(requestsUrl).flatMap { res =>
    (parse(res.getResponseBody), Try(res.getHeader("X-Next-Page").toInt)) match {
      case (list@JArray(_), Success(nextPage)) =>
        fetchMergeRequests(project, nextPage).map { nextPageRequests =>
          MergeRequest.parseList(list).get ++ nextPageRequests
        }
      case (list@JArray(_), _) => Future.successful(MergeRequest.parseList(list).get)
      case _ => throw new RuntimeException(s"No merge requests for project ${project.name} found")
    }
  }
}
~~~

On the last page the header is empty, `toInt` fails, the `Try` is a `Failure`, and the recursion ends. I like that the stop condition is the parse failure itself and not a separate check.

The same PR stops the bot from merging work-in-progress requests, twice over: `wip=no` in the query, and a `filterNot(req => req.workInProgress)` on the result. A bot that merges something its author has marked unfinished loses the team's trust in one afternoon, so I did not want that to depend on a single query parameter.

The `per_page=1000` on the tree request is still there. For a repository with more than 100 entries at the root it would miss the config file. Nobody has reported it, and it is exactly the bug I fixed one function further down.

## Two things I would not do now

Throughout the v4 PR, `Http(url OK as.String)` became `Http(url > as.String)`. In that HTTP library, `OK` fails the future on a non-2xx response and `>` does not. I no longer remember what made me change it. The effect is that an error response from GitLab is handed to the JSON parser as if it were data, and surfaces as a confusing parse error a few lines later. I relaxed an error check to make something work and did not write down why. The commit message says "Specific changes for gitlab api version 4", which is not an explanation.

The third PR added a Dockerfile:

~~~dockerfile
FROM centos:latest
RUN yum install -y java-1.8.0-openjdk-devel
…
WORKDIR /src/kind-sir
COPY ./ ./
RUN sbt assembly
ENTRYPOINT ["java", "-Dconfig.file=config.conf", "-jar", "kind_sir.jar"]
~~~

The instructions say to create `config.conf`, fill it in, and build. That file holds the GitLab private token, and `COPY ./ ./` bakes it into an image layer. Anyone who can pull the image can read the token. It should have been a mounted file or an environment variable. In 2018 "it runs in Docker" felt like the finish line to me, and I did not yet think of an image as something that gets copied around.

## Why this is on an iOS developer's blog

It is an early case of me fixing a tool I wanted to use in a language I did not work in. The Scala in those PRs is not idiomatic and did not need to be. The work was reading two versions of an API's documentation side by side and being careful about one integer.

That turned out to be the transferable part. Much of what I have had merged into other people's projects since then is in languages I do not write daily, and it has the same shape: a small, exact difference between what the code assumes and what the other side now does.
