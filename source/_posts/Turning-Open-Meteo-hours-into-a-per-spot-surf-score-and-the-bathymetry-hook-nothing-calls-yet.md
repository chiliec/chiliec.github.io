---
title: Turning Open-Meteo hours into a per-spot surf score, and the bathymetry hook nothing calls yet
date: 2026-11-08 18:55:00
tags: [kotlin-multiplatform, compose, open-meteo, surf]
categories:
---
BaliSurf turns 24 hourly rows of free Open-Meteo data into a star rating for each of 20 reef breaks, with one pure Kotlin function and 36 tests. The part I'd have gotten wrong if I trusted my own README is the satellite reef bathymetry: the scorer has a hook for it, and today no spot sets it. The reef maps are shown in the app, but they don't change a single star. <!-- more -->

I wrote about the app's release and its App Store rejection in [Four App Store apps in ten weeks](/post/Four-App-Store-apps-in-ten-weeks/). This post is about the scoring, and the [app is on the App Store](https://apps.apple.com/us/app/balisurf/id6801866165). The code is [public](https://github.com/chiliec/balisurf).

## The input

Two free Open-Meteo calls per spot: the marine API for swell height, direction and period plus `sea_level_height_msl`, and the forecast API for wind. Both ask for `forecast_days=1`, so the scorer sees 24 rows of `Conditions`.

Open-Meteo's sea level is relative to mean sea level, not a chart datum. So "tide" has to be derived. The first version, in the scaffold commit on 2026-08-15, bands the day's own range into thirds:

~~~kotlin
val third = range / 3.0
return heights.map { h ->
    when {
        h < lo + third -> TideState.LOW
        h < lo + 2 * third -> TideState.MID
        else -> TideState.HIGH
    }
}
~~~

It's crude. A day with a 1.2 m range and a day with a 2.4 m range both get a LOW, a MID and a HIGH. But the spot rules are written in those words ("Bingin works on low and mid"), so it's the right vocabulary for local knowledge.

The same day I added tide times. The commit says "drop paid WorldTides from critical path". `TideEvents` finds local extrema in the hourly series and refines each one with a parabola through the three surrounding samples:

~~~kotlin
val denom = y0 - 2 * y1 + y2
return 0.5 * (y0 - y2) / denom
~~~

That gives sub-hour high and low times for $0. It is model-grade, not station-grade, and the doc comment says so.

## Rules as data

Each spot is a `SpotRules` record: which tide states work, a swell direction window, minimum period, minimum height, an offshore wind window, and a maximum wind speed. Uluwatu works on mid and high tide, wants swell from 200 to 250 degrees, at least 10 seconds and 1.0 m, and gets blown out above 30 km/h. Bingin works on low and mid, with a 9 second minimum.

The catalog's own header says these values are "a STARTING POINT set from general local knowledge, not gospel". That's accurate. I set them from what I know, and I haven't validated them against logged sessions yet.

## Gates first, then a blend

The scaffold already had the shape I still use. Four conditions are hard gates: wrong tide, swell too small, wind too strong, and swell direction more than 45 degrees outside the window. Any one of them returns 0.0:

~~~kotlin
if (!tideOk || !heightOk || !windOk) return 0.0
...
if (dirScore <= 0.0) return 0.0
~~~

The comment explains why: "an additive blend must never let a great period mask a fatal factor". My first instinct was a weighted sum of everything. But a 14-second swell on a dead tide isn't a 3-star day at Bingin. It's closed out or drowned. Gates are cheap and easy to explain to a user.

What survives the gates gets blended:

~~~kotlin
val base = (0.35 * dirScore + 0.30 * periodScore + 0.35 * windScore)
    .coerceIn(0.0, 1.0)
~~~

Direction and wind use a linear falloff outside the window, 45 degrees for swell and 60 for wind, with circular distance so a window across north works. Period starts at 0.5 for hitting the minimum and reaches full credit 4 seconds above it. Wind is half "is it offshore" and half "is it light".

Then stars: under 0.20 is one star, and every 0.20 after that adds one. The "best window" is the longest run of hours at 3 stars or more. I picked those weights by feel. They are the least defended numbers in the file.

## Where bathymetry was supposed to fit

On 2026-08-15 I also built a pipeline that turns Sentinel-2 imagery into relative depth rasters, then calibrates them to metres against control points. On Uluwatu, calibrated against the GEBCO grid, the fit was correlation 0.84 with about 3.4 m RMSE. That's enough for a picture of where the reef is. It isn't enough for a model of how many centimetres of water cover a reef crest.

The scorer got a hook anyway, in the same commit that added the detail screen. If a spot knows its reef crest depth, the scorer adds the tide height to it and multiplies the score by a factor between 0.6 and 1.0:

~~~kotlin
val crest = r.reefCrestDepthM ?: return 1.0
val water = crest + c.tideHeightMeters
return when {
    water < 0.0 -> 0.6
    water in r.idealWaterMinM..r.idealWaterMaxM -> 1.0
    ...
}
~~~

The intent was to replace the LOW/MID/HIGH gate with a continuous signal. A test pins the three cases: ideal water, too deep, reef dry.

But `reefCrestDepthM` defaults to null, and I grepped the whole source tree: nothing in the catalog sets it. The factor is always 1.0 in the shipped app, and one test even asserts that for Uluwatu. The overlays (20 of 20 spots now, 14 to 20 on 2026-08-23) are drawn on the detail screen and nothing more. The store listing is careful here (it talks about seeing the reef, not about scoring), but my own code comments call this "the SDB moat feeding the forecast", and that isn't true yet.

That's less embarrassing than it sounds, for a reason I only noticed because I went looking. The overlay pipeline had its own quiet failure. A spot called Gerupuk came out as a flat raster, with a pSDB spread of exactly 0.0000 across the image. The fix, in the same PR, made the pipeline refuse to write a map with a 2-98% spread under 1e-3. Right after, on the same day, a test (`test(sdb): guard committed rasters against degenerate pSDB`) checked all 23 committed rasters in CI, with spreads from 0.013 to 0.084. Data checks were running. The score didn't depend on them.

An earlier commit is worth a mention too: "multi-scene composite tool + HONEST negative result". Stacking hazier scenes scored a correlation of 0.745 against 0.856 for the single best one. I kept the single scene.

## What I would do differently

- **Wire one spot, or delete the hook.** A reef crest depth for Uluwatu would take minutes to enter. The calibration is too coarse to trust, but a hook that's never exercised is a comment with a type signature. Either I measure one crest properly, or I remove the factor and say the maps are for display.
- **Check my own comments.** The doc comment on the hook says it feeds the forecast. I should have grepped the catalog before believing it.
- **Log sessions against the score.** The app has an on-device session log that exports to a calibration CSV. The weights and the 0.2 star steps deserve to be fit against it, not set by feel.
- **Band the tide by the datum, not the day.** Thirds of the day's range is a shortcut. A station-based LOW would be better, even if it costs an API.
