---
title: 'Powerstroke Pre-Purchase Inspector'
description: 'A Windows app that walks a used-truck buyer through an inspection of a 7.3 or 6.0 Powerstroke over a plug-in OBD adapter, and ends in one word: buy, caution, or walk.'
featured: false
thumbnail: '../../assets/projects/powerstroke-ppi.svg'
thumbnailAlt: 'A blueprint-style track of ten inspection stages ending at the verdict, above an OBD port and adapter cabled to a laptop whose screen reads WALK, with a health score of 53 out of 100 and the four failures behind it'
techStack:
  ['Python', 'FastAPI', 'pywebview', 'pydantic', 'YAML', 'pytest', 'GitHub Actions', 'Claude AI']
stats:
  - value: '317'
    label: 'Automated tests, including ones that enforce the design rules'
  - value: '30'
    label: 'Checks, from cranking oil pressure to the degas bottle'
  - value: '10'
    label: 'Stages in a full inspection'
  - value: '5'
    label: 'Truck profiles across the 7.3 and the 6.0'
githubUrl: 'https://github.com/hopdad/Powerstroke/tree/claude/powerstroke-ppi-restructure-0zwx70/powerstroke-ppi'
status: 'paused'
completedDate: 2026-08-20
category: 'desktop'
---

## Problem

A used 7.3 or 6.0 Powerstroke can start, idle, and drive fine on a test drive while hiding a repair worth more than the truck. The warning signs are in numbers a buyer can't see without a scan tool and the knowledge to read it: oil pressure while cranking, injection pressure at idle, the gap between oil and coolant temperature. Most buyers have neither, and they're standing in a seller's driveway with the clock running.

## Approach

A laptop, a plug-in OBD-to-USB adapter, and a guided walk around the truck. The app is a small local web server inside a desktop window: a Python core runs the inspection, and each screen shows one short instruction, a few live numbers, and big Ready, Skip, and Repeat buttons.

I wrote the spec, including the rules for how confidence is scored; the code is written with Claude against it, one milestone at a time, with CI on every push. Five rules hold throughout. Raw readings go to an append-only log as they're sampled, so a crash never loses an inspection. The core never touches the screen or the serial port, so a whole inspection can run from a recorded log with no truck attached. Every threshold lives in a data file, not in code. Every check reports how confident it is, and a skipped check lowers the overall confidence instead of disappearing. And every on-screen word is plain English — no codes, no hex.

## Key features

- **Ten stages, in order:** setup, adapter self-test, key on with the engine off, cold start, cranking, warm idle, guided tests, a drive, hands-on checks, and the verdict. A Quick mode keeps the core stages for a look of about 15 minutes.
- **Thirty checks** — battery and charging, cranking oil pressure, injection pressure, exhaust backpressure, the oil-to-coolant temperature split, EGR tracking, stored trouble codes, and signs that the codes were cleared just before you showed up.
- **A cold-start gate.** If the engine is already warm, the app offers to save the session and come back when it's cold, rather than scoring a warm start as if it counted.
- **Guided FORScan tests.** Six tests — relative compression and injector buzz among them — run in FORScan, a diagnostic program for Ford trucks. The app walks through the steps and scores each result as it's typed in, so a typo is caught while the buyer is still at the truck.
- **Hands-on questions with photos** — the degas bottle, the oil cap, smoke, turbo shaft play. They live in a data file, so adding one takes no code.
- **VIN decoding** picks the engine and year. A 2004 6.0, which could be either generation, is settled with one build-date question.
- **A verdict with reasons:** BUY, CAUTION, or WALK, a 0–100 health score, a confidence percentage, the reasons behind it, and what the truck needs, priced from a cost table.

## Challenges

Scoring took the most thought. The first version divided the damage by the weight of every check, so passing checks watered down failures: a truck with bubbling coolant, heavy blowby, a plugged oil cooler, and a dead injector module scored 84 out of 100. Now one real failure caps the score, and enough damage takes it to zero. After the fix, that truck scored 53 and read WALK.

Confidence compounds, too: each critical check left unresolved multiplies it by 0.55. Injector buzz started out critical alongside relative compression, and with both unanswered, a clean truck dropped to 18 percent confidence. Now only relative compression is critical among the guided tests.

Some rules are enforced by tests rather than written down. One fails the build if a check compares a reading to a bare number instead of the data file — it caught the engine speed that means "it started" hardcoded in two places. Another moves a threshold in the data file and confirms the same log changes its verdict. And some bugs only showed up in a real browser: the live numbers never updated, because the web server shipped without websocket support while the test client quietly supplied its own.

## Where it stands

Four of eight milestones are done: the core, the full check set, the screens, and the guided tests, with 317 automated tests. Everything so far runs against simulated and replayed logs.

Next is the real adapter protocol — the older bus on the 7.3 and early 6.0, and CAN on the late 6.0 — and the first run on a real truck. Every Ford-specific reading ships marked unverified, and every threshold is a first estimate from community and service-manual numbers, until they're checked on a real truck. After that come drive analysis for the oil cooler, turbo, and transmission; a library of known trucks to compare against; PDF reports; and a one-file Windows program.
