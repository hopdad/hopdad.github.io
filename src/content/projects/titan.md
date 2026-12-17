---
title: 'Titan Yard & Dock Platform'
description: "One system for a distribution center's yard, dock, and building — an event-sourced core that every future module plugs into, starting with yard management."
featured: true
order: 2
thumbnail: '../../assets/projects/titan.svg'
thumbnailAlt: 'System diagram: gate, yard, and dock events flowing into an append-only event log, projected out to floor tablets and an HQ dashboard'
techStack:
  [
    'PostgreSQL',
    'PostGIS',
    'Python',
    'FastAPI',
    'React',
    'Next.js',
    'TypeScript',
    'Docker',
    'Claude AI',
  ]
stats:
  - value: '29'
    label: 'Migrations: the core, then the gate'
  - value: '277'
    label: 'Database assertions across 15 test suites'
  - value: '4'
    label: 'CI stages: database, services, apps, deploy'
status: 'active'
completedDate: 2026-09-21
category: 'web'
---

## Problem

A distribution center runs on disconnected tools, and associates end up working around them instead of with them. A trailer checked in at the gate should show up — at the same moment — for the people who move it, load it, and plan around it: same data, one truth, a view that fits each role. Instead, every tool keeps its own idea of what a trailer, a load, or a door is.

## Approach

Titan is built core-first. A shared core owns the entities — trailers, loads, doors, locations — and an append-only event log. Every module writes events to the core and reads projections from it: yard management first, then receiving, shipping, and routes. Outside systems sit behind adapters, so no vendor's schema or ID ever reaches the core, and any one of them can be swapped by replacing a single adapter.

The first version, built over about two months early in 2026, went wide — twelve modules, six desktop station apps, and an HQ control plane at once. The rebuild starts narrower on purpose: prove the core, then ship YardGuardian, the yard module, on top of it.

I write the build spec and own the product decisions and the front end. The backend logic is written with Claude against that spec, and CI holds every change to the spec's exit criteria.

## Key features

- **Append-only event log.** Updates and deletes raise errors; a correction is a new event. Every number — including a detention dispute — can be proven.
- **State as a projection.** One applier serves both the live path and full rebuilds, and a drift check diffs the two.
- **The floor is the source of truth.** The gate owns trailer presence and the dock owns load status, enforced as roles in the event policy.
- **Every write is role-checked.** Clients read through row-level security and write only through a single emit function.
- **One gate screen, both directions.** Check-in and check-out share a scan-driven, keyboard-first screen, and one key swaps between them. A check-in is a single event: the server fills in the trailer, carrier, display code, and destination zone from the site's zone rules, so the tablet doesn't have to know them.
- **A seal mismatch flags the trailer; it doesn't stop the truck.** Check-out compares the seal with the one recorded at check-in and raises a hold if they differ. Holding a driver at the gate while someone finds a supervisor is how a yard backs up onto the road.
- **Dwell is computed, not stored** — gate-in to gate-out, or to now for a trailer still on site — so it never goes stale. An on-site list sorts by it.
- **Site layout is data, not code.** Zones are effective-dated, and a remodel is a change set that's previewed, then activated.
- **The zone is the record of where a trailer is.** A GPS pin is added where a fix exists and resolved to its zone by polygon in PostGIS, but nothing depends on it.
- **Offline-tolerant by design.** Devices mint their own IDs and idempotency keys, so replaying an offline queue is a no-op. On a shared tablet, queued work stays with the person who entered it.
- **Built for rugged tablets** — keyboard-first, one global scan listener, and printing, scanning, and GPS behind a device bridge.
- **Portable.** The whole stack comes up with Docker Compose and signs in through existing single sign-on over standard OIDC or SAML. CI builds the images on every change, so that stays true.

## Challenges

Scope came first. The lesson carried into the rebuild is "manual before automated": every phase has to work with people entering data by hand before cameras, OCR, or ETA feeds are layered on, and every adapter ships disabled until it's needed.

Then there are the dead spots. Spotters and gate staff work on tablets in a yard with patchy coverage, so any record has to be creatable offline and sync cleanly later, without creating duplicates when a queue is replayed. GPS turned out to be the same kind of problem: the switcher tablets ride in metal trucks, and nobody knows yet whether they get a fix in there. So GPS is optional, and one test runs a whole shift with it switched off.

And a green CI run wasn't the whole story. The first time the core ran on a full stack — real sign-in, real API layer, real queues — it turned up five bugs a plain test database couldn't show. The worst: every signed-in user came through as anonymous, because the tests impersonated people in a way a browser never does. Another: adapters sharing one queue starved each other, so each now gets its own. Every fix landed with a test.

## Where it stands

Phase 0, the core foundation, has shipped: migrations that define the core, database suites that encode the phase's exit criteria as runnable assertions, and CI that applies the migrations, seeds a site, runs the service and app checks, and builds the Docker images on every change.

The gate half of Phase 1 is built on a development branch, with CI green: check-in, check-out with the seal compare, live dwell, and the on-site list, with the layout through a first round of review. Dwell per visit comes straight from gate timestamps, and every check-in records how long it took, so the under-60-seconds target will be measured rather than claimed.

The yard half is where the work picks up next: a zone-level yard map, a continuous yard check, and truth-rate and dwell reporting at HQ. Some of what's left can't be settled at a desk — scan timing, label printing, and GPS in a switch truck all need the real hardware. Each phase ships with its own KPIs, starting with dwell time, yard-check truth rate, and gate check-in time.
