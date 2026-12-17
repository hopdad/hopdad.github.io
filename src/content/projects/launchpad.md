---
title: 'LaunchPad Dock Planner'
description: "A web app that turns a shipping dock's nightly cube numbers into trailer counts and multi-stop peddle runs, sends the plan to dispatch, and keeps loaders and the dock clerk in step on tablets."
featured: true
order: 1
thumbnail: '../../assets/projects/launchpad.svg'
thumbnailAlt: 'A scanned cube sheet with OCR boxes feeding trailers packed by bin packing, and a multi-stop delivery route'
techStack:
  [
    'Python',
    'FastAPI',
    'React',
    'TypeScript',
    'OR-Tools CP-SAT',
    'WebSockets',
    'Tesseract OCR',
    'OpenCV',
    'SQLite',
    'Claude AI',
  ]
stats:
  - value: '2,400+'
    label: 'Automated tests, backend and front end'
  - value: '10'
    label: 'Stops a route can have and still get its exact shortest order'
  - value: '4'
    label: 'Ways in: typed, pasted, CSV, or scanned'
status: 'active'
completedDate: 2026-11-16
category: 'web'
---

## Problem

Every night, a shipping dock has to turn a stack of cube numbers — how much freight is headed to each store — into a plan: how many trailers, which stores' leftover freight rides together on multi-stop "peddle" runs, and who loads what. Worked by hand from printed sheets, it's slow and error-prone.

Then the plan has to reach the floor. A loader finds out a store won't fit on its trailer, and the dock clerk has to decide, fast, where the overflow goes. Afterward, there's no easy way to compare the plan with what actually shipped.

## Approach

LaunchPad started as a quick Streamlit tool and grew into a FastAPI backend with a React and TypeScript front end. Cube data comes in however the dock has it — typed, pasted, uploaded as a CSV, or scanned — and flows through intake checks, planning, a release to the dock and dispatch, and back again as each night's actuals.

It now ships in phases, each a tagged release. Phase 1 is the clerk's planning side. Phase 2 rebuilds the live dock board. Production changes only through a pull request with CI green, the host deploys only after the checks pass, and a release goes out between shifts, not during one.

The stores a DC serves are no longer built in. Stores, doors, zones, departments, and the DC's time zone are data an admin imports or sets up, and a new install starts empty and asks for its stores first. Most of the code is written with Claude, and every change has to pass the backend and front-end test suites before it can reach the dock.

## Key features

- **Two planners, one set of rules.** A rule-based Classic planner and an exact optimizer (OR-Tools CP-SAT) plan the same night side by side, and the clerk picks one. The optimizer finds the fewest trailers first, then the lowest cost — road miles, plus how far apart each run's dock doors are — and gives the same plan every time.
- **Hard rules every run obeys:** trailer room, a stop limit, keep-together zones, how far apart stores can be, ready times, and curfews. Stops are put in the order with the fewest miles — exactly, for runs of up to ten stops.
- **OCR intake** for scanned sheets, images, and PDFs, with OpenCV cleanup ahead of Tesseract.
- **Anomaly checks** that flag likely misreads, typos, and forgotten stores against each store's own history, using z-scores and IQR — no ML library required.
- **One button hands off the night.** Releasing the plan puts it on the dock board and emails dispatch the peddle sheet in the background, with retries. A later release sends a short update only if the trailer count moved.
- **A heavy-night index** compares tonight's cube with a normal night of the same weekday: the median of the last eight that weren't heavy themselves.
- **A live dock board where the clerk decides and tablets report.** Clerks, loaders, and floaters share one board over WebSockets. In version 2.0, when a store won't fit, the loader's OVER reaches the clerk in seconds with a ranked list of places it could go, and the answer comes back to the tablet. Every screen says how fresh it is.
- **Built for the dock floor (version 2.0).** Big buttons, a short guard after every screen change so a bump doesn't press whatever just moved under a finger, and scan-gun input caught before its Enter key can press a button by accident.
- **Measured from what the dock already does (version 2.0).** Trailers the plan didn't account for are counted by night and by week, with no extra taps. Loaders' spot counts — how many pallet positions a store actually filled — teach a "Spot Book" how each store really packs.
- **Locked down by role.** Every API route is listed in a role matrix; a new one is refused until it's added, and a test fails until then. Passwords are salted and hashed with scrypt, and sign-in locks after five failed tries.
- PDF and Excel exports, history, and correction factors built from actuals captured as loads complete.

## Challenges

OCR is only as good as the page it reads. Cleaning up images before recognition helps, but the real safety net is the anomaly check: comparing each value with that store's history catches a misread digit before it becomes a wrong trailer count — and it degrades gracefully when there isn't much history yet.

The optimizer had to be fast enough for a clerk on a deadline. On made-up nights with lots of small overflow — more than 100,000 possible runs — the solver spent much of its time on preprocessing and once gave up, falling back to the Classic plan. With that preprocessing off, the search took about half the time over eleven real nights, and every one was still proven the best possible plan. The time limit is now one deadline from the start, so the clerk waits about as long as the setting says.

The dock floor is the hardest part. Taps arrive twice, out of turn, or from a screen a few seconds behind. So one module decides what a tap may change, and a tap that doesn't match the board changes nothing and gets the current board back with a plain sentence. A refused tap is harmless by design: look at the screen, and tap again if it still applies.

## Where it stands

Version 1.0 — the clerk's planning side — shipped in November 2026: stores as data, one rule for trailer math, both planners, the heavy-night index, and the release to dock and dispatch. It shipped with 1,160 backend tests and 210 front-end tests passing in CI.

Version 2.0 rebuilds the dock board: over requests that reach the clerk in seconds, controls that let the clerk fix any peddle, re-released plans that reach the doors, unplanned-trailer counts, and the Spot Book. It's built and tested — 1,824 backend tests and 586 front-end tests pass in CI — and rolls back to 1.0 without touching the database. Before the tablets go out on the floor, it still needs a trial with the dock's own scan guns and labels. The Spot Book learns quietly beside today's fixed rule and changes nothing anyone sees yet.

Calling trailers and moving them around the yard stays out of LaunchPad on purpose. That belongs to the yard system, which is the job Titan is being built to take over.

It's proprietary software, so the code isn't public.
