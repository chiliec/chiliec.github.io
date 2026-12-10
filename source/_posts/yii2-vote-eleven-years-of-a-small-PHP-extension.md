---
title: "yii2-vote: eleven years of a small PHP extension"
date: 2026-11-22 16:00:00
tags: [php, yii2, open-source, retrospective]
categories:
---
Before I wrote Swift for a living I wrote PHP. On 2 January 2015 I pushed [yii2-vote](https://github.com/chiliec/yii2-vote), a like/dislike module for the Yii2 framework, and tagged version 1.0 the same day. It has 69 stars, 6,644 Packagist installs and 95 commits. It is the oldest code of mine that strangers still install, and its history is a compact record of the mistakes I made as a first-time maintainer. <!-- more -->

## Four major versions in 23 months

The tags tell the story on their own:

| Version | Date | What it had by then |
|---|---|---|
| 1.0 | 2 Jan 2015 | One widget, one controller, one table |
| 2.0 | 30 Jan 2015 | Standalone action, behavior, guest voting by IP |
| 3.0 | 13 Mar 2016 | Widgets moved, bootstrap component, aggregate table |
| 4.0.0 | 27 Nov 2016 | Popover messages, contributed by a user |
| 4.3 | 4 Jan 2026 | PHP 8, GitHub Actions |

Version 2.0 came 28 days after 1.0. In those four weeks there were also 1.1 through 1.4. One issue from that month is titled, in Russian, "The view after updating to v1.4".

I was learning what the module should be by shipping it. That is a fine way to learn and a rough thing to do to the people who run `composer update`. What I did get right, at least from 2.0 on, was the numbering: when the table layout or the class names changed, the major version changed.

## Storing an IP address properly

Version 2.0 let guests vote, identified by IP address. The migration is the part I would still defend:

~~~php
if ($this->db->driverName === 'mysql') {
    $this->addColumn($this->tableName, 'user_ip', ' VARBINARY( 39 ) NOT NULL AFTER `user_id`');
} else {
    $this->addColumn($this->tableName, 'user_ip', Schema::TYPE_STRING . ' ( 39 ) NOT NULL');
}
~~~

Addresses are stored packed, through `inet_pton`, so IPv4 and IPv6 fit the same column and compare as bytes. Within three weeks someone opened an issue asking for a way to get the address back in readable form, and the `inet_ntop` counterpart was committed the next day. If you store something encoded, ship the decoder in the same release.

The design limit is obvious now. Everyone behind one NAT is one voter. It is a "good enough for a blog" identity, and the README should have said so in 2015.

## A rating that does not reward one lucky vote

Issue #10, February 2015, asked for an aggregate rating between the buttons. Likes minus dislikes was the easy answer. Likes divided by total is worse, because one like and zero dislikes scores a perfect 100%.

What the module computes is the lower bound of the Wilson score interval, scaled to 0–10:

~~~php
$rating = (($likes + 1.9208) / ($likes + $dislikes) - 1.96 * SQRT(($likes * $dislikes)
    / ($likes + $dislikes) + 0.9604) / ($likes + $dislikes)) / (1 + 3.8416 / ($likes + $dislikes));
~~~

It answers "given these votes, how good are we fairly sure this item is?", so an item with 90 likes out of 100 outranks one with 2 out of 2. Since 3.0 the result is stored in its own `aggregate_rating` table.

That table is what made the feature usable. In February 2016 a user reported 105 queries on a page that used to make 40, and posted the relation they had written to sort posts by rating with a join. The next day that relation was in the behavior, in a commit named after the issue, and it shipped in 3.0:

~~~php
public function getAggregate()
{
    return $this->owner
        ->hasOne(AggregateRating::className(), [
            'target_id' => $this->owner->primaryKey()[0],
        ])
        ->onCondition([
            'model_id' => Rating::getModelIdByName($this->owner->className())
        ]);
}
~~~

The best design input the project ever got came from a bug report with a workaround attached.

## The contributors I did not expect

Four people outside the project have commits in it. The first sent a German translation six weeks after the first commit. One added Bootstrap popovers for vote messages, in commits spread over six months, and that work is all of 4.0. One added PostgreSQL support to the migrations, which I had written with MySQL in mind.

My first commits are in Russian. So are most of the first twenty issues. The pull requests from 2016 on are in English, from people I could not have reached in Russian. By the third week the commit log was in English. I do not remember deciding that, and it is the cheapest thing I ever did for the project's reach.

## The most common support question

Issue #35, from 2018: `migrate/down` fails with "Class m160209_074651_add_indexes_for_aggregate_rating_table does not exist". The answer is that the down migration needs the same `--migrationPath` as the up migration. Yii looks for migration classes in the path you give it, and the extension's migrations are not in the application's folder.

That is a documentation bug. The install instructions showed the `up` command with the path and said nothing about `down`. Every instruction that has an undo should show the undo.

## Eight quiet years, then a release

Between June 2018 and January 2026 there are no commits. The module kept being installed, at a few dozen installs a month by the end. Then 4.3: PHP 8 as the minimum, Travis CI replaced with GitHub Actions, the README rewritten.

I do not use Yii any more. I made that release because the package still had users. An extension that is finished does not need monthly commits, but it does need to keep installing on the PHP version people actually have.

## What carried over

Almost none of the PHP did. What carried over to ten years of iOS work is the maintainer's half of the job: version numbers are a promise, migrations need a way back, and the person reporting a bug with a workaround has usually already designed your next feature.
