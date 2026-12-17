---
title: '7.3 Powerstroke Digital Dash'
description: "An ESP32-S3 gauge cluster and data logger for a 1996 F-250's 7.3L Powerstroke — reading the signals the factory gauges don't show, from injection pressure to exhaust gas temperature."
featured: false
thumbnail: '../../assets/projects/powerstroke-dash.svg'
thumbnailAlt: 'A dark, high-contrast digital gauge cluster with arc gauges for EGT, boost, injection pressure, oil and transmission temperature, and fuel pressure'
techStack:
  ['ESP32-S3', 'C++', 'FreeRTOS', 'LVGL', 'PlatformIO', 'ADS1115 ADC', 'MAX31855', 'Claude AI']
stats:
  - value: '8'
    label: 'Engine and transmission channels on one screen'
  - value: '4'
    label: 'Build phases, from bench to wireless'
  - value: '14'
    label: 'Unit tests on scaling, alarms, and the simulator'
githubUrl: 'https://github.com/hopdad/Powerstroke/tree/claude/claude-md-project-plan-zmimdo'
status: 'paused'
completedDate: 2026-07-30
category: 'hardware'
---

## Problem

On a '96 7.3L Powerstroke, the factory gauges are little more than decoration, and the engine fails silently without injection control pressure, oil temperature, exhaust gas temperature, and fuel pressure monitoring. The truck's OBD-II link is too slow and sparse for real-time use.

## Approach

Read every signal directly: taps on the engine computer's sensor lines, plus dedicated sensors for boost, fuel pressure, and pre-turbo exhaust temperature. An ESP32-S3 runs a FreeRTOS task per sensor group — analog channels at about 20 Hz through an external ADS1115 converter, the thermocouple at 4 Hz, and pulse-width capture for the injection pressure regulator — while the display renders on its own core with LVGL.

Every sensor task writes to one shared snapshot, and the screen — and later the SD logger — only reads from it. That makes the source swappable: the same pipeline runs whether the numbers come from the truck or from a simulator.

## Key features

- Eight channels: injection control pressure, oil temperature, manifold pressure, regulator duty cycle, exhaust gas temperature, boost, fuel pressure, and transmission temperature
- Per-channel warning and critical thresholds from config, with hysteresis so an alarm doesn't flicker at the line, and critical alarms taking over the screen
- Dark, high-contrast gauges built to read at a glance in sunlight — big numbers and bars, with the four channels that fail silently on a 7.3 across the top row
- A stale reading looks stale, not like zero, so a dead sensor never passes for a healthy reading of nothing
- A simulation mode that plays a two-minute drive cycle — cold idle, warm-up, revs, highway, a wide-open-throttle pull, and cooldown — and trips the fuel pressure and exhaust temperature alarms on purpose, so the whole pipeline can run on the bench with no truck attached
- Planned for the final phase: timestamped CSV logging to SD, plus Bluetooth or Wi-Fi streaming

## Challenges

Accuracy starts with the rules. No ESP32 internal ADC on measurement channels — a dedicated converter instead. No dynamic memory allocation in sensor tasks after startup. And scaling constants live in one header, marked for calibration until they've been checked against real hardware, so no estimated number passes as final.

Two parts of the plan changed once the code was written. Reading the regulator signal with the ESP32's pulse peripheral turned out to be awkward for a continuous signal, so a simple edge-timing interrupt measures the duty cycle instead. And the display buffers moved out of external memory into the chip's internal memory, because the S3 limits direct transfers from external RAM. Both changes went into a decision log with the reasons, rather than quietly replacing the plan.

## Where it stands

Phase 1, the bench build, is written. The full pipeline is in place for simulation mode — sensor tasks, scaling, alarms, and the LVGL screen — and 14 unit tests on the scaling math, the alarm logic, and the drive cycle pass on a PC. It hasn't been flashed to a board yet. The rest of Phase 1 needs hardware in hand: bringing up the actual 4-inch display, measuring its frame rate, and running the drive cycle on the bench.

After that, the build follows the plan: the standalone sensors (exhaust temperature, boost, and fuel pressure), then the engine-computer taps, and finally logging and wireless.
