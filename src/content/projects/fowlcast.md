---
title: 'FowlCast'
description: "FishCast's sister platform for waterfowl hunters: predictions of duck and goose activity across Michigan, driven by cold fronts, wind, and migration timing, with a machine-learning pipeline built to sharpen them."
featured: false
thumbnail: '../../assets/projects/fowlcast.svg'
thumbnailAlt: 'A marsh contour map at dawn with migration flight paths, a wind rose, and an activity score gauge'
techStack:
  ['Python', 'XGBoost', 'FastAPI', 'Supabase', 'React', 'Leaflet', 'Docker', 'Claude AI']
stats:
  - value: '12'
    label: 'Build phases, each with a first pass in code'
  - value: '365'
    label: 'Automated tests across the API and the app'
  - value: '7'
    label: 'Species modeled, from mallard to Canada goose'
  - value: '10'
    label: 'Factors in the activity score'
status: 'paused'
completedDate: 2026-04-08
category: 'ml'
---

## Problem

Waterfowl hunting lives and dies on timing. A cold front that passed six hours ago can mean birds on the move; three days later, the same marsh can go quiet. Hunters are left to piece that picture together themselves.

## Approach

FowlCast reuses FishCast's architecture — a FastAPI backend, Supabase, a React front end, and XGBoost models — so the second product starts from parts already built and tested. What changes is the domain model: cold fronts become the dominant factor, wind direction decides whether a decoy spread will work at all, and migration timing matters as much as the weather.

The full spec came first, written as a handoff for AI-assisted development. It was then broken into a 12-phase build plan with a dependency graph and a "done when" check for each phase. The code was written with Claude in phase order, followed by an audit pass that filled the gaps it found.

## Key features

- A 10-factor activity score per species and location, led by cold-front timing
- A per-species XGBoost pipeline on 42 engineered features, set up to blend 60/40 with the rules engine once models are trained
- A setup engine that recommends a decoy spread, calling, and blind placement, with a confidence score, for any species, season phase, habitat type, and wind. Mallard setups are the most detailed so far; most other species share one setup per wind condition
- A migration tracker that places each species in one of seven seasonal phases, where a cold snap can push early arrivals into peak migration
- Harvest reports under a three-layer privacy model: a private log, anonymized location aggregates that appear only after five harvests from three hunters, and training data
- Regulation checks — season dates, bag and hen limits, and legal shooting hours worked out from sunrise and sunset
- Wind-aware scouting routes, exported as GPX for a GPS app
- A safety system with a hypothermia-risk calculator and three safety acknowledgments — firearms, water, and licenses and regulations

## Challenges

Good predictions need the bad days, too. A harvest log only records success, so FowlCast's trip reports capture empty hunts as negative signal, and ask why: no birds, birds flared, missed shots, the wrong setup, or the weather. And until real reports accumulate, the models will train on synthetic data, with the rules engine carrying 40% of every score.

## Where it stands

All twelve phases have a first version on a development branch: a FastAPI back end with 32 endpoints, a React front end with a map and a three-step harvest log, Docker files for the whole stack, and 365 automated tests — 330 for the API and 35 for the app.

It's a working prototype, not a product yet. It runs on demo data for five Michigan hunting areas, user data lives in memory until the database tables land, and sign-in is still a stub. No model has been trained yet, so every score comes from the rules engine, and the season planner is a placeholder. Next is wiring up Supabase and real sign-in; the conditions behind each score are still demo data, not live weather.
