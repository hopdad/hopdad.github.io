---
title: 'FarmLink for Farming Simulator 25'
description: 'A Farming Simulator 25 mod and companion bridge that turn every sale, harvest, and hired-worker stop into an append-only ledger built for season-long analytics, with a live farm dashboard on a phone.'
featured: false
thumbnail: '../../assets/projects/farmlink.svg'
thumbnailAlt: 'A tractor and a combine feeding a ledger tape of numbered events that forks like a rail switch at a reloaded save, the old branch parked on a siding marked not counted and the active one running to a phone with gauges, Stop buttons, and an out-of-fuel alert'
techStack:
  ['Lua', 'TypeScript', 'Node.js', 'Zod', 'Preact', 'PostgreSQL', 'Supabase', 'Bun', 'Claude AI']
stats:
  - value: '395'
    label: 'Automated tests across the mod, bridge, and database'
  - value: '11'
    label: 'Event types in one versioned contract'
  - value: '100,000'
    label: 'Events in the scale test, every view under a second'
  - value: '4'
    label: 'Analytics views pinned by golden fixtures'
githubUrl: 'https://github.com/hopdad/fs25/tree/claude/repo-structure-build-plan-10lbox'
status: 'active'
completedDate: 2026-09-27
category: 'tools'
---

## Problem

Farming Simulator 25 tells you what you earned and spent, but not which field paid this season, what a combine really costs per hour once fuel, wages, and repairs are counted, or how long a hired worker sat stopped because a tank filled up or the fuel ran out. Mods that show live gauges already exist. The rule I started the spec with was: don't build another speedometer. What's missing is a history that holds up in multiplayer and across save reloads, and a way to check on the farm from away from the PC.

## Approach

FarmLink is a mod plus a small companion program, the bridge. The game's Lua scripting has no network access, so the two talk only through files. The mod writes; the bridge runs on the same PC, reads and validates what the mod wrote, and owns all the networking — a phone page on the home network, and sync to a hosted Postgres database (Supabase). Every file format is defined once, in Zod (TypeScript schemas), and the mod's Lua output is tested against the JSON Schema exported from them.

The event log is the product. The live gauge files are disposable and overwritten every second; the log is append-only, keyed by save, branch, and sequence number. Only the server or single-player host writes it, so a multiplayer farm can't count anything twice.

It's designed in three tiers, each useful on its own: the mod alone, the mod plus the bridge for the phone, and a free account for history across saves.

I wrote the product spec and locked the big decisions. The code is written with Claude against that spec. Before any mod code was written, the spec was checked against the game's real scripts, and each of the first two phases closes with a short in-game test script.

## Key features

- **Money with a reason.** One hook on the game's money call turns each booking into an event and tags what it was for: a sale, fuel, wages, seed or fertilizer bought by a hired worker, or a repair.
- **Harvest and field work, by field.** Liters harvested and hectares seeded, sprayed, or tilled are gathered per machine and field and written in batches, never per frame. The work is credited to the tractor pulling the tool, since that's the machine with the hours, fuel, and wages.
- **Reloading an older save forks instead of double-counting.** If a save loads behind the log, the mod starts a new branch from that point, and the database counts only the active branch and its history up to each fork.
- **A crash can't reuse a key.** Sequence numbers are claimed before lines are written, so a crash leaves a gap — which the bridge reports — never a duplicate.
- **A phone dashboard on the home network**, opened by scanning a QR code with a pairing token: gauges, the fleet, the farm, a worker board with Stop buttons, and alerts when a worker stops, an AI-driven machine runs low on fuel, or a tank is about to fill.
- **Commands that run once.** Each command carries an ID and a time limit, the mod remembers the highest ID it has run, and it writes an acknowledgment for every one.
- **Analytics in SQL views**: field profit and loss per season, machine cost per hour, worker downtime, and a money reconciliation that checks the ledger against the game's own balance.
- **Sync that survives days offline.** The event files are the queue. The bridge's cursor moves only after the database confirms a write, and a batch the database refuses is split in half until the bad lines are found.
- **A broken module never breaks the save.** Every module runs isolated, and three errors in a row switch that module off for the session.
- **It runs without the game.** A stand-in for the game engine runs the real mod, so CI exercises the whole path — mod, bridge, and phone page in Chrome — and builds the mod zip and the bridge executable on every push.

## Challenges

Reading the game's real code first changed the plan. The spec had the mod reading commands from a JSON file, but the game's sandbox only lets a mod read XML. So everything the bridge sends the mod is XML, rewritten whole and swapped into place, and the mod knows the bridge is alive from a counter that keeps changing rather than by comparing clocks.

Time scale was the next trap. Players run the game at up to 120× speed, where a game day passes in 12 real minutes. Producers written per game hour would have flooded the log, so wages, fuel, and field work are gathered and flushed on real-time intervals and before every day rollover, which keeps the reconciliation exact.

The database had its own lessons. The first version of the field profit view took 21 seconds on a save of 100,000 events; rewritten without range joins, every view runs in under a second. And the sync test, run through a real PostgREST API, caught the upload of a brand-new save failing row-level security, because Postgres checks the read policy on the new row during an upsert. An SQL test now pins the fix.

## Where it stands

The first two phases are built and tested outside the game: the mod writing live vehicle, fleet, and farm data, and the bridge serving the phone page with the worker board and alerts. Each closes with an in-game test script — 20 and 30 minutes — that hasn't been run yet.

The third phase, the ledger, is well along. The mod writes money, worker, harvest, field-work, machine, day rollover, and price events, and the database schema, views, and sync are written and tested against a local Postgres. Next are the in-game runs, then the in-game analytics dialog and the web app.
