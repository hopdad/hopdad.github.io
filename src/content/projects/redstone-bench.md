---
title: 'Redstone Test Bench'
description: 'A headless test bench that runs Minecraft redstone circuits on the real game server and checks every tick against a spec — built to grade AI-designed circuits, then turned to finding smaller and stranger ones.'
featured: true
order: 4
thumbnail: '../../assets/projects/redstone-bench.svg'
thumbnailAlt: 'Blueprint of one bench test: a redstone circuit written as stacked text layers, the same circuit built in a walled test plot between an input and an output port, and its output checked on every tick, where a one-tick blip in a broken copy is flagged as a fail'
techStack:
  [
    'Python',
    'Java',
    'Fabric',
    'Minecraft GameTest',
    'FastAPI',
    'SQLite',
    'GitHub Actions',
    'Anthropic API',
    'Claude AI',
  ]
stats:
  - value: '39'
    label: 'Circuit specs, from a single wire to a 4-bit counter'
  - value: '78'
    label: 'Deliberately broken designs it has to catch'
  - value: '110'
    label: 'AI baseline attempts, every one checked on the server'
  - value: '25,000'
    label: 'Random circuits searched for direction-dependent quirks'
status: 'active'
completedDate: 2026-12-12
category: 'ml'
---

## Problem

Redstone is Minecraft's wiring. Dust carries a signal like a wire, repeaters add delay, torches invert it, comparators do arithmetic on signal strength, and pistons move blocks. People build working computers out of it. I wanted to know how well an AI model can design these circuits, and later whether one can be trained to design them better.

Asking a model for a circuit is easy. Knowing whether the answer works is not. Redstone runs on the game's clock — 20 ticks a second — and a circuit can be right on most ticks and wrong on one. It can work facing east and fail facing north, because the game updates neighboring blocks in a fixed order. Checking by hand in a game world is slow, and you only see what you happen to look at.

## Approach

The bench never trusts a circuit until the game itself has run it. A design is written in RDL, a compact text format: each layer of the build is a small grid of characters with a legend, which a model can write and a person can read. A compiler checks it against the game's own list of 1,286 blocks and turns it into a structure file.

A batch of designs goes to Minecraft's own headless test server, GameTest, on the exact 26.3 release. A small Fabric mod — under 600 lines of Java — pastes each design into a walled-off test plot, drives its inputs on the ticks the spec names, and records every output on every tick. The mod never judges. All scoring is in Python, so an old run can be re-scored when a spec changes. A batch of 1,000 tests finishes in under a minute.

A spec is a YAML file: where the inputs and outputs sit, what the bench does to the inputs tick by tick, and what each output must read, with timing windows. An AI agent gets four tools — read the spec, compile, run, and trace signals inside its own design — and plain-text results, so the same bench can grade a prompted model today and score a trained one later.

I wrote the design and make the calls on what counts as a pass and what gets spent. Claude sessions wrote most of the code against the build plan, and CI runs every reference and every broken design on a real server on every push.

## Key features

- **Every tick is checked.** A one-tick blip on an output that should be steady is a failure, not noise. Timing is a window, so a design is ranked on speed instead of failed for being one tick slow.
- **Pass first, then rank.** Size, speed and footprint only rank designs that already pass, so a cheap wrong design can never outscore a large right one.
- **Every spec proves itself.** A reference design must pass, and deliberately broken copies ("mutants") must each fail with the exact message expected, before the spec grades anything. A mutant that passes means the spec is too loose, and that's treated as a bench bug.
- **Placement is part of the spec.** The pass gate runs only the facing a spec asks for. Then the bench tries the other three turns, the mirror image and three positions as data, and tags each passing design as working any way, only some ways, or flaky.
- **Reruns reproduce exactly.** The test server drops its grid somewhere random, up to 15 million blocks out, every time it starts, and the game's wire update order follows absolute position. The mod pins the grid. It's the only change it makes to vanilla behavior.
- **More than on and off.** Exact signal strengths from 0 to 15, placing and removing blocks, watching a door's blocks open and close, counting dropped items, failing any design that changes blocks outside its own box, items per hour into a container, and a tally that flags item duplication.
- **Guards against gaming the score.** Only the bench powers inputs, outputs are read only at their ports, some blocks are banned, and any pass scored far above the reference gets a look by hand.
- **A results dashboard.** Live run progress and estimated spend against a cap, every attempt, the suite, records and findings, and a 3D view of any design that you can turn and slice layer by layer.

## Challenges

Most of the hard parts were the game being exact in ways nobody writes down. Tests run in groups of 50. The server's exit code wraps past 255 failures, so the runner reads the XML report instead. Structure files in 26.3 use new key names, and a file with the old ones loads every block as air with an error about something else. A repeater's "facing" names the side the signal comes in, not the side it leaves. The analog input driver kept falling off until the mod put a block under it, and its 2-tick delay was measured at every level, in every turn, and cancelled out.

Then the AI was too good for the suite. In the baseline, a current Claude model got 12 tool calls and five tries at each of the 22 starter specs, and passed all 110. Pass rates stopped telling me anything, so the signal moved to design cost and to a harder tier. Squeezed into boxes none of its own designs fit, it still passed six of seven on the first try. The one that trips it is a full adder in the reference's own box: it failed three of five attempts, each time by running out of output before it submitted a design.

Search has the same trap from the other side. The first hour of novelty search flagged 638 "new" behaviors, and most were broken copies of known circuits. A tighter rule left 502, and 48 of those compute a logic function the catalog hadn't seen. A shrunken 4-bit adder passed its 32 sampled truth-table rows but glitched on a change the samples never hit, so now every improvement is re-run on every row before it counts.

## Where it stands

The bench is built and checked: 39 specs in six tiers, 78 broken designs, and 203 Python tests. The 22 starter references each passed 100 runs in all four turns — 8,800 runs, every one a pass. The baseline is the number later work has to beat.

On top of it are four discovery tracks, each with first results, using bench time only:

- **Records.** A search that makes small edits — delete a block, change a delay, close up a slice of the box — and keeps whatever still passes took the T flip-flop from 60 blocks to 32, and the 4-bit adder from 1,363 blocks to 541 in a smaller box. Four copies of the 32-block flip-flop make a 4-bit counter in 179 blocks, against 351 for the reference. These beat the bench's own references; the community's best designs aren't sourced yet.
- **Quirks.** 25,000 random circuits turned up 11 that behave differently when turned. Six were side effects of how a design is pasted in. The other five are all races between pistons that differ only under quarter turns, which fits the game's fixed order for updating neighbors.
- **Novelty.** One hour of mutation checked 15,123 designs, about 250 a minute. The shortlist includes the catalog's first NAND gate and a pulse-width filter that answers short pulses and ignores long ones, which no spec asked for.
- **Community designs.** 1,062 files and wiki diagrams from 33 sources, read, converted and graded, with only openly licensed ones allowed into training data. 61 of the designs cleared for training respond to their inputs and behave the same in every turn.

Next is training. The plan is to fine-tune an open model with the bench as its reward, starting with a small pilot that has to answer one question before more is spent: does the score go up on specs the model hasn't seen? None of that has been run yet.
