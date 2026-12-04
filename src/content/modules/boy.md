---
title: Boy
date: 2026-07-27
summary: >-
  A reconfigurable platform on a Teensy 4.1: Move companion, Chordal and Warps
  so far.
platform: Teensy 4.1
tags:
  - MIDI to CV
  - Chords
  - Audio FX
  - N8Synth
panel: /renders/teensy_move_reva_flat.png
status: built
firmware: https://github.com/Eight4aWish/eurorack_modules/tree/main/src/teensy_move
extraBinaries: []
draft: true
---

## Overview

**Boy** is a platform rather than a fixed module, named, like everything here, after the nursery
rhyme: *four for a boy*. This is Rev A: a Teensy 4.1 on a board with more inputs and outputs than
its 10HP n8synth deck uses, so firmware decides what each jack does. How it was designed, built and
made is the tutorial [Vibe coding Eurorack Hardware](/tutorials/vibe-coding-eurorack-hardware/).

## The apps on Rev A

The app is chosen at power-on, and each has its own face mask. The chooser starts the last one
after 3 seconds; hold the encoder's push for 2 seconds to get back to it.

- **Move companion:** the Ableton Move's way into the rack. MIDI channels 1–3 play three voices of
  gate and pitch (1 V/oct), notes 36–39 on channel 10 fire four drum triggers, and MIDI clock and
  Start give clock and reset, from USB or TRS MIDI.
- **Chordal:** one finger plays four notes, and each chord leads smoothly into the next, with
  sixteen patches and forty chord progressions. MIDI only.
- **Warps:** a port of Mutable Instruments Warps at 96 kHz, built on Matthias Puech's Parasites,
  with stock Warps as its META mode and Chordal's engine as a carrier for IN 1.

## Building it

There's no release to download yet: build the firmware from
[source](https://github.com/Eight4aWish/eurorack_modules/tree/main/src/teensy_move) with PlatformIO
(`pio run -e teensy41 -t upload`). The board's files are linked from the tutorial.

Not affiliated with, or endorsed by, Ableton or Mutable Instruments.
