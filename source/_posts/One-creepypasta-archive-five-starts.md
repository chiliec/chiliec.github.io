---
title: "One creepypasta archive, five starts: 2017 to 2026"
date: 2026-10-09 12:55:00
tags: [side-projects, php, laravel, nextjs, retrospective]
categories:
---
I have been building the same website for nine years. It is an archive of creepypasta, short horror stories passed around the internet, and its code lives at [chiliec/kripipasta.com](https://github.com/chiliec/kripipasta.com). The public history shows five separate starts: an HTML layout in 2017, a Go backend in 2018, Laravel in 2019, a Node scaffold in 2025, and Next.js in 2026. Only the last one shipped what the first one set out to do. <!-- more -->

## 2017 and 2018: starting from the wrong end, twice

My first contribution is a pull request from March 2017 to a small organisation's repository: "Add layout". It is 2,082 lines in 32 files, and all of them are HTML, CSS, fonts and images. A complete visual design for a site that had no stories in a database yet.

In October 2018 I tried from the opposite side: two pull requests to a new Go backend in the same organisation. One adds instructions for running it locally. The other adds a `User` model and a default admin account, 68 lines.

Put side by side they are the same mistake. The first is everything a visitor sees, with nothing behind it. The second is the thing every backend tutorial starts with, with nothing a visitor would see. Neither touches the only feature the site needed, which is: store a story, show a story.

## 2019: Laravel, and finally a story on a page

In September 2019 I started over alone, in PHP, the language I had used before iOS. The first commit is "Laravel init". This time the order was right. Within ten days there was a `Post` model, a controller, views, slugs in URLs and canonical links. Within four weeks there were tags, reactions and a WYSIWYG editor. Twenty-six commits in a month.

One of them left a mark outside the project. I had added a library for likes, and `php artisan migrate:refresh` broke. Its generated migration added a foreign key column in `up()`, and the rollback dropped the column without first dropping the foreign key constraint, which the database refuses. I opened an issue, and the same day [a two-line pull request](https://github.com/cybercog/laravel-love/pull/121) against the migration stubs:

~~~php
$table->dropForeign(['DummyForeignColumn']);
~~~

It was merged. The next day I applied the same fix to my own two already-generated migrations. This is the pattern I trust most for side projects: the project itself may go nowhere, and the bug you hit along the way still gets fixed for everyone.

## 2020: deleting passwords

The repository is quiet for six months and then, over a few days in April 2020, I moved it to Laravel 7 and replaced registration with a magic link: type your email, get a link, you are in. The commits read like a cleanup: "Remove redundant auth controllers", "Drop extra user columns migration", "Remove unused fields and routes".

The interesting piece is a custom user provider that creates the account at the moment someone asks to log in:

~~~php
public function retrieveByCredentials(array $credentials)
{
    if ($user = parent::retrieveByCredentials($credentials)) {
        return $user;
    }
    if (!in_array('name', $credentials)) {
        $credentials['name'] = strstr($credentials['email'], '@', true) ?: 'Guest';
    }
    $model = $this->createModel();
    $model->fill($credentials);
    if ($model->save()) {
        return $model;
    }
}
~~~

There is no sign-up step. An unknown email is a new user, named after the part before the `@`.

There is also a bug in it that never mattered. `in_array('name', $credentials)` asks whether any *value* equals the string `'name'`. I meant `array_key_exists`. The condition is therefore almost always true, and the default name is always applied. Since the only credential that ever arrived was the email, the wrong check and the right one did the same thing. I found it while writing this post, six years later.

Then nothing. Between April 2020 and December 2025 there is not one commit.

## 2025 and 2026: the rewrite that kept the data

On 20 December 2025 a commit titled "Remove Laravel" deletes 123 files and 81,174 lines. A Node scaffold replaced it and sat for seven months. Then, in July 2026, the real restart: Next.js, Postgres, Prisma.

What is different this time shows in the order of the commits. On the first day, right after the schema, comes a set of commits that have nothing to do with pages: a legacy database reader, pure transform functions, an import of stories and tags, an import of votes, and a verification script. The stories and the votes from the old site came first. The home page was built the same day, on top of real content.

Every earlier attempt began with a blank database and a plan to fill it later. This one began by refusing to lose what already existed, and that single constraint removed the question that had stalled the others, which was what to build first. You build what is needed to show the stories you already have.

One commit from that day made me smile: "Add Wilson-score ranking utility". It is the same lower-bound formula I had put into [a PHP voting extension in 2015](/post/yii2-vote-eleven-years-of-a-small-PHP-extension/), now in TypeScript. The formula has outlived the language I first wrote it in.

The repository has 173 commits. 129 of them are from 2026.

## What nine years of restarts taught me

The stack was never the problem. PHP, Go, Laravel and Next.js could each have run this site. Each restart felt like progress because choosing tools feels like work.

The attempts that stalled all started from a layer: the design, the user table, the auth flow. The one that shipped started from the content. For anything whose purpose is to show people something, the order I would follow now is data first, the plainest page that displays it second, and everything else only when someone asks.

And I would stop counting the dormant years as failure. The stories stayed in a database, and when I came back with better tools there was something to come back to. A side project can wait a long time for you, as long as you keep its data.
