---
title: 'FishCast ML Platform'
description: "An ML platform that scores fishing activity species by species for Michigan's 4,000+ inland lakes, pairs each score with bait and color picks, and is built to learn from a private catch log."
featured: true
order: 1
thumbnail: '../../assets/projects/fishcast.svg'
thumbnailAlt: 'Lake depth chart with 5-foot contours, a predicted fishing hotspot on a drop-off, and a 7-day bite outlook'
techStack:
  [
    'Python',
    'XGBoost',
    'Scikit-learn',
    'FastAPI',
    'Supabase',
    'PostGIS',
    'React',
    'Leaflet',
    'Docker',
    'Claude AI',
  ]
stats:
  - value: '4,000+'
    label: 'Michigan inland lakes covered'
  - value: '345'
    label: 'Automated tests across the API and the app'
  - value: '6'
    label: 'Species scored, five with their own ML model'
  - value: '393'
    label: 'Bait and color picks, each with a confidence score'
status: 'active'
completedDate: 2026-04-06
category: 'ml'
---

## Problem

Michigan has thousands of inland lakes, and most fishing trips still start with a guess. Water temperature, a falling barometer, the spawn, and the wind all change where fish sit and what they'll eat. That information exists, but it's scattered across weather apps, DNR reports, and memory. I wanted one place that turns it into a plain answer for the lake in front of me: how good is it today, for which fish, and what should I tie on.

## Approach

FishCast scores every lake species by species, in layers. A rules engine weighs nine factors — water temperature and its trend, barometric pressure, solunar timing, cloud cover, wind, spawn timing, vegetation, and wave chop — against a profile for each species. Per-species XGBoost models (gradient-boosted decision trees) read 49 engineered features from the same conditions. The default score blends the two, 60% model and 40% rules, and falls back to rules alone when a model isn't available — as it does for walleye, which has a rules profile but no trained model yet.

The back end is FastAPI on Supabase, with PostGIS holding lake outlines and depth contours. The front end is React with a Leaflet map. Ten ingestion modules pull weather, stream gauges, stocking reports, tournaments, satellite water clarity, habitat surveys, and Great Lakes wave forecasts. Every route falls back to demo data when the database is down, so the app always runs.

The design came first, as part of 16 specification documents, including a master build spec and a UI spec. The code was written with Claude against those specs: 91 commits over six days in April 2026, merged through nine pull requests.

## Key features

- **Scores for six species** — largemouth and smallmouth bass, walleye, bluegill, crappie, and yellow perch — with a factor-by-factor breakdown of why a lake is hot or slow.
- **Bait and color picks grounded in fish vision.** Bass see mostly reds and greens, panfish see four color channels including near-ultraviolet, and walleye have a reflective layer behind the retina for low light. The engine checks each pick against how fast its color fades at the target depth and water clarity.
- **A private catch log that teaches the models.** Each catch auto-captures weather, pressure trend, moon phase, spawn stage, and the score FishCast predicted. Fishless trips count too. A photo's location and time stamp fill in the form.
- **Three layers of privacy.** Your log stays yours. Lake-level community stats appear only after five catches from three different anglers. The copy used for training has no user ID and no exact GPS.
- **Hotspots and similar lakes.** Catches cluster into roughly 150-meter grid cells to show productive zones, under the same privacy rule. For a lake with no catch history, a similar-lake finder borrows patterns from lakes with similar depth, size, weeds, bottom, and clarity.
- **A route planner with GPX export.** It scores zones on a lake by depth, weeds, wind, and spawn stage, orders them into a wind-aware route, and exports a file that loads on common chartplotters and GPS apps — handy where there's no cell signal.
- **Ice, shore, kayak, and river modes**, including crowdsourced ice-thickness reports color-coded by safety, an ice estimate from cumulative freezing degree-days, and shore spots filterable by wheelchair access and kid-friendliness.
- **Accuracy tracking that resists bad data.** Every catch and fishless trip is compared to its prediction automatically. A "Did this match?" button adds an explicit rating, and ratings that consistently contradict other anglers' reports are set aside.

## Challenges

Training data is the hard part. There's no public record of who caught what, where, and under which conditions. So the first models train on synthetic data built from ten lake archetypes — shallow weedy lakes, deep clear ones, rocky northern lakes, farm ponds — with catch odds shaped by habitat. The path to real data is already built: real catches count three times as heavily as synthetic ones, and retraining starts at 500 real catches, then again every 1,000.

A catch log also only records success, which biases any model trained on it. That's why fishless trips are a first-class report, not an afterthought.

And the places worth fishing often have the worst coverage. Anything that has to work on the water — a route, a list of spots — can leave the app as a GPX file.

## Where it stands

The platform is built and tested, but not launched. The API has 22 route modules and 90 endpoints, backed by 318 back-end tests and 27 front-end tests. A performance review found 24 issues across the stack, and all of them were fixed. Free and paid tiers are built, but sit behind feature flags that are off by default.

What it needs now is real data. Out of the box it runs on demo data for five lakes. The statewide loaders are written — lake outlines, depth contours, and LAGOS-US lake attributes — along with a parser that pulls structure and vegetation from DNR survey PDFs. The models still train on synthetic data, so the accuracy tracker is in place to measure them against real catches once reports come in. Its architecture is the starting point for FowlCast, its waterfowl sister platform, whose build spec was written in this repo.
