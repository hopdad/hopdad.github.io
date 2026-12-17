---
title: 'Autonomy Build Bots'
description: "A Minecraft server mod whose bots gather, craft, smelt and build schematics for my own server using only a player's moves, checked by 9,500+ unit tests and 515 in-game scenarios."
featured: false
thumbnail: '../../assets/projects/autonomy.svg'
thumbnailAlt: 'Blueprint of a timber hall rising course by course, with a bot on a scaffold stair placing the next block below the dashed courses and roof still to build, beside a block diff of 0 missing, 0 wrong and 0 extra from the December 16 depot hall run and a chart of every build run before it, climbing unevenly to 3,094 blocks'
techStack: ['Java 25', 'Fabric', 'Carpet', 'A* path search', 'JUnit 5', 'Gradle', 'Claude AI']
stats:
  - value: '9,500+'
    label: 'Unit tests, none failing in the last recorded full build'
  - value: '515'
    label: 'In-game test scenarios on a headless server'
  - value: '3,094'
    label: 'Blocks in its first full-size test build, matched exactly'
  - value: '2,660'
    label: 'Commits in under four weeks, nearly all written with Claude'
status: 'active'
completedDate: 2026-12-16
category: 'tools'
---

## Problem

I wanted to hand a bot a blueprint and come back to a finished building on the Minecraft server I run for friends. The bot should gather, craft and smelt everything it needs itself, then prove the build matches the blueprint block for block.

My first try, this summer, was a client-side mod built on an existing pathfinding library. It grew to about 40 task types, then stalled on two things its design couldn't fix: every game update waited on other people's projects to catch up, and every behaviour needed me in the game to test it. When the server moved to a newer version, the old mod couldn't even join.

"Minecraft bot" usually means a cheat. This isn't one. It's built to run inside my own server as a mod, where the bots show up as named bot players everyone can see and can only act through a player's controls.

## Approach

Autonomy v3 starts over as a server mod. Each bot is a Carpet "fake player" — a player the server simulates, with no game client behind it — and a thin body layer gives it only a player's controls: movement keys, where to look, holding the break button for the real number of ticks, clicking a block face, and clicking through crafting and furnace menus. It can't teleport, set a block directly, or create an item.

An order becomes a goal, a planner turns the goal into steps, and skills carry the steps out through the body. The planner reads recipes, loot tables and tool tiers from the running game rather than a hand-written list that goes stale with each update, prices every option — take it from a chest, mine it, craft or smelt it — in estimated seconds, and picks the cheapest.

The work runs in milestones, each ending in a scenario that has to pass before the next starts. I write the specs and make the calls; Claude Code sessions write the code in parallel lanes, with a separate reviewer session signing off on the larger changes. A small fix needs a test that failed before it, new behaviour needs an in-game scenario, and a scenario that can kill a bot has to pass five times before it counts.

## Key features

- **Player moves only, enforced by a test.** A unit test scans the source and fails the build if anything outside the test harness calls set-block, teleport or item-spawning code.
- **Its own path search, off the server thread.** A* runs on a low-priority worker against a snapshot of the world, and the next five moves are re-checked against the live world every tick, so a block placed mid-walk means a replan, not a fall. The bot can walk, step up, swim, dig through, pillar up and bridge across.
- **Builds from three schematic formats** (.litematic, .nbt and .schem), bottom-up in support order. A build is done when the block-by-block diff — missing, wrong and extra blocks — is empty, not when the bot thinks it's finished.
- **515 in-game scenarios.** Each is a small JSON file: a world template, a starting inventory, a goal, a time limit and pass checks. A runner resets the world, spawns the bot and writes a pass or fail report. A scenario can only be marked known-failing with a named cause and an owning fix.
- **Lives within the server's budget.** Each bot gets 2 ms of server time per tick, and if ticks average over 40 ms for 10 seconds, every bot pauses at its next safe point.
- **Never records where a real player is.** Bot positions are kept for debugging; a player's position never goes into a log, an event or a status file.

## Challenges

The night came first. With monsters on and no defence, a bot died within 15 to 25 seconds of midnight. Rather than teach it to fight first, the rule became: wrap up the job at dusk, log off for the night, and find a clear spot before logging back on at dawn.

Then getting down. An early builder could leave itself on a wall top whose only ways down were drops, so building is moving to a scaffold "spine": one stair per face that rises with the work and comes down last. A standing rule backs it up — never stand where no way down is known.

Then real terrain. Flat test worlds hid most of the hard problems. Copies of the real world, run with the live server's exact mod list, turned up logs the bot couldn't reach, monsters blocking its morning log-on, and loads too big for its inventory. One process rule keeps that honest: a problem that has taken two fix rounds stops for a written list of every way a player would solve it before anyone tries again.

## Where it stands

Milestones 0 to 2 of 6 are done. The bots move, mine, craft and smelt through real menus and travel through Nether portals. From an empty inventory, a bot ends up holding an iron pickaxe it mined, smelted and crafted itself in two to three minutes of game time. The last recorded full build ran 9,531 unit tests with none failing.

Milestone 3, building, is in progress. On December 16, on a copy of the real terrain — with its materials and tools handed over, daylight held, monsters off and a few known blockers worked around by hand — one bot built the 3,094-block depot hall to an empty diff with no deaths. Ten earlier runs at the same hall over the three days before had stopped short, the closest at 3,091 blocks. The same hall with the bot sourcing everything itself hasn't placed a block yet.

Nothing runs on the live server yet. Going live waits on a map of player builds the bots must never dig into, the scaffold spine passing on real terrain, a full night with monsters on, and a reviewer's sign-off. A companion client mod, for other players to pick a blueprint, preview it as a hologram and order the build, has started alongside.
