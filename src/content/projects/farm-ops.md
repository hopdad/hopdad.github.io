---
title: 'Farm Ops War Room'
description: 'Operations software for a working farm: one database fed by John Deere, six other truck and machine telematics feeds, and the weather, shown on a touch war-room map for the shop wall and phones.'
featured: true
order: 3
thumbnail: '../../assets/projects/farm-ops.svg'
thumbnailAlt: 'Blueprint farm map of square fields on a section-road grid, hatched for spray go, caution or no-go, with a combine and grain cart mid-field and a semi on a dotted trail crossing into an elevator geofence, beside eight data feeds joining one database and an hourly weather strip'
techStack:
  [
    'Next.js',
    'React',
    'TypeScript',
    'PostgreSQL',
    'PostGIS',
    'Supabase',
    'MapLibre GL',
    'deck.gl',
    'Docker',
    'Playwright',
    'Claude AI',
  ]
stats:
  - value: '8'
    label: 'Data feeds, each with a local stand-in'
  - value: '2,400+'
    label: 'Unit and database tests passing'
  - value: '120'
    label: 'End-to-end tests on wall and phone screens'
  - value: '10'
    label: 'Hands-on checks passed on the target PC'
status: 'active'
completedDate: 2026-11-06
category: 'web'
---

## Problem

A farm's data lives in systems that don't talk to each other. John Deere's Operations Center knows the Deere machines and fields. The trucks report to an ELD — the electronic logging device that for-hire trucks are required to carry — and each hired hauler reports to their own. A Case IH combine or a Kubota loader has its own app. Weather, soils and land records are public, but scattered.

So on a busy morning nobody has one picture of where everything is, what's down, and whether a field is fit to spray. Deere's own map comes closest, but it shows Deere machines and fields only — no trucks, no landlords, no billing.

## Approach

Buy the systems of record and build the layer that joins them. Deere stays the record for fields and field work, and accounting stays in accounting software. Farm Ops syncs each source into one Postgres database with PostGIS (the mapping extension), keyed on fields, machines and jobs, and every screen reads from that one place. It is deliberately not a second Operations Center: Deere data comes in as plumbing for the war board, not to rebuild Deere's own tools.

The plan follows the farm calendar in four phases — *See it* over the winter, *Plan it* for planting and spraying, *Bill it* through harvest, *Decide with it* in year two. Each phase is usable on its own and has a gate to clear. For the first, that's Deere approving production access and the truck ELDs going in.

Until it's solid, the whole system runs on one Windows PC with Docker. A local vendor stand-in answers like each vendor and the National Weather Service — same paths, sign-in, paging and errors — for one simulated 40-field farm, so the real connector code runs before any vendor account exists. Production limits are enforced on the PC from day one, so going live is a planned two-week milestone, not a rewrite.

I wrote the spec and make the farm-side decisions. Claude writes and tests the code in cloud sessions, one slice at a time, against written contracts: parallel builders, an integrator, then review rounds by separate agents. A second agent on the PC runs the checks that need real hardware — the wall kiosk, phones on the shop Wi-Fi, the internet unplugged.

## Key features

- **A touch war-room map.** Pan, pinch and rotate on the wall, on an offline basemap. Tap a field for its acres, tenure, landlord or customer with tap-to-call, notes, the last five seasons, and tabs for history, soils, parcels and spray. On a phone, the same panel is a bottom sheet.
- **A live fleet panel.** Every machine grouped moving, idle, down or stale, with where its position comes from and how old it is. A driver marks a machine down from a phone, and the wall shows it within two seconds. Geofences record arrivals at the elevators, the shop and field entrances.
- **Seven telematics connections at once.** John Deere, Samsara, Motive, MyGeotab, Terminal, CNH FieldOps, and the ISO 15143-3 standard feed that Kubota and others publish. Each one has its own switch between simulated, sandbox and live, and all but CNH also have a replay mode built from the vendor's published documents.
- **No invented zeros.** Each vendor has a capability matrix built from its published documents. A reading a vendor doesn't send shows as "not reported," never as zero.
- **Fault codes in one model.** Engine codes from every feed land in one place. A critical code offers drivers "Critical fault: mark down?" — it never marks a machine down by itself.
- **Weather strip and spray go/no-go.** The forecast for every field, and an advisory go, caution or no-go with its reasons: wind, gusts, rain in the next few hours, and inversion risk near dawn and dusk.
- **Public map layers.** USDA soil survey data with a soil type map, aerial photos saved for offline use, county parcel imports, and drainage tile lines drawn by hand.
- **Sign-in built for shared screens.** The wall and cab iPads are enrolled once and people switch on them with a PIN. Phones belong to one person. Five roles, from viewer to owner, are checked on the server.
- **Works with the internet down.** Unplug the router's internet and the board and phones keep running on the shop Wi-Fi. Only the online aerial photos say "offline."

## Challenges

There are no vendor accounts yet, so every connector had to be proven without one. Each vendor gets a stand-in that behaves like it, and most also get replay fixtures written from their published API documents and checked against the same schemas as live data. When real accounts arrive, a recorder scrubs their answers — names become pseudonyms, IDs are hashed, coordinates move into the demo area — before anything can join the tests. Real farm data never goes into the repository.

Time turned out to be harder than it looks. The nightly CI went red on November 2 because a test pinned its clock while two calls still read the real one. A sweep followed — the unit suite at shifted clocks from 30 days back to three years ahead, and reviewers over the rest — and it found a boundary date that read a day ahead every evening after 7 p.m., the gap between UTC and the farm's time. And "this season" can't follow the calendar: winter wheat seeded in October is filed under next year. A field's season is now the newest one with work on it, so each field rolls over on its own.

Real data also behaved differently than fixtures. Live NWS forecasts are often hours old when served, so the "forecast stale" caution fired every hour; staleness now counts from the last successful check. And Excel-saved CSV files decoded wrong on the PC's Node build, turning curly quotes into invisible characters, so the importer now decodes them itself.

## Where it stands

The foundation and most of Phase 1, *See it*, are merged and green on Linux and Windows CI: the map, fleet panel and sign-in; weather and spray go/no-go; the farm's own fields, people, history and soils; imagery, parcels and tile maps; and all seven telematics feeds at once. That's about 2,500 unit and database tests, plus 120 end-to-end tests run on a wall-sized and a phone-sized screen.

On the target PC, ten hands-on checks passed, from the real basemap and live weather to a phone on the shop Wi-Fi and the internet unplugged. A tap opened a field's panel in under 40 ms against a 200 ms budget, and a phone's change reached the wall in 114 ms against two seconds.

Phase 2 has started. The job board — drag a job onto a field, then onto a person or machine, and the other screen should update within two seconds — has its contract, migration and four parallel builds on branches, waiting for integration. Lidar and crop-history layers are queued for the PC. Of the eight feeds, only the weather has run against the real service so far; the Deere developer account comes first, and nothing is used for real until Deere grants production access and the truck ELDs are in.
