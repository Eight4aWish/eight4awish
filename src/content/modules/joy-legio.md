---
title: Joy on Legio
date: 2026-12-28
summary: >-
  Joy's 48 macro-oscillator models, from Braids, on Noise Engineering's 6HP Legio.
platform: Legio
tags:
  - Oscillator
panel: /renders/legio_joy_flat.png
status: built
firmware: https://github.com/Eight4aWish/eurorack_daisy_patch_init/tree/main/legio_braids
binary: >-
  https://github.com/Eight4aWish/eurorack_daisy_patch_init/releases/download/joy_legio-v1.0.0/joy_legio-v1.0.0.bin
extraBinaries: []
firmwareVersion: v1.0.0
flash:
  intro: >-
    There is a Daisy Seed inside the Legio, and this firmware runs from its
    internal flash. So it goes straight on through the STM32's own USB
    bootloader: no Daisy bootloader, no SD card, no compiler.
  warn: >-
    This replaces the Legio's Noise Engineering firmware. Theirs is free, and you
    can put it back at any time from their firmware page, so note which one your
    Legio runs before you start.
  bootSteps: []
  steps:
    - Download the .bin above.
    - >-
      With the Legio powered in the rack, connect the Daisy Seed's USB, on the
      back of the module, to your computer.
    - On the Seed, hold BOOT, tap RESET, then let go of BOOT.
    - >-
      In Chrome, open the Daisy Web Programmer and click Connect. Choose the .bin
      under "Or select a file from your computer", then click Program.
    - >-
      Power-cycle. With the left switch up, the left LED lights white and the
      right one orange: the ANALOG bank's first model, CSAW, droning.
  links:
    - label: Daisy Web Programmer
      url: https://flash.daisy.audio
    - label: Noise Engineering firmware
      url: https://noiseengineering.us/portal/firmware/
  note: >-
    With dfu-util instead: `dfu-util -a 0 -s 0x08000000:leave -D
    joy_legio-v1.0.0.bin -d ,0483:df11`. It can end with `Error during
    download get_status` after `File downloaded successfully`. That's the
    module restarting into the new firmware, and it's harmless. Don't hold the
    encoder while you power on: that starts open-legio's hardware test mode,
    not Joy.
video: ''
draft: false
---
## Overview

**Joy** is a macro oscillator: 48 models, from classic analog shapes to FM, vowels,
plucked strings, drums and noise, each with two parameters, TIMBRE and COLOR, on the
two knobs. It's based on **Mutable Instruments Braids** by Émilie Gillet, and the
sound engine is Braids' own code, unchanged, at its own 96 kHz.

This is Joy on **Noise Engineering's Legio**, a 6HP module with a Daisy inside, an
encoder, two knobs, two three-way switches and two colour LEDs. It has all 48 models,
in Joy's eight banks, and the panel works the same way as
[Secret on Legio](/modules/secret-legio/)'s. *On a Daisy patch.Init()? Joy started
there: [Joy](/modules/joy/).*

Named, like everything here, after the nursery rhyme: *one for sorrow, two for joy*.
Not affiliated with, or endorsed by, Mutable Instruments or Noise Engineering.

## Forty-eight models

The models are in eight banks, the sections of the Braids manual. **Left switch up**
holds the first four banks, 27 models, and **down** the other four, 21 models. The
encoder steps through the half, one model a click, from one bank into the next, and
each half remembers where you left it. The left LED shows the bank and the right LED
the model in it.

**Left switch up:**

| Right LED | ANALOG, left LED white | SYNC+3X, yellow | STACK+FM, orange | FLT+VOX, red |
| --- | --- | --- | --- | --- |
| **orange** | CSAW | Square sync | Buzz | LP filter |
| **yellow** | Morph | Saw sync | Ring mod | Peak filter |
| **blue** | Saw/square | Triple saw | Saw swarm | BP filter |
| **magenta** | Fold | Triple square | Saw comb | HP filter |
| **green** | Sub square | Triple triangle | Harmonics | VOSIM |
| **white** | Sub saw | Triple sine | FM | Vowel |
| **red** | | | Feedback FM | Vowel FOF |
| **cyan** | | | Chaotic FM | |

**Left switch down:**

| Right LED | PHYSIC, left LED green | PERCUS, cyan | WAVES, blue | NOISE, violet |
| --- | --- | --- | --- | --- |
| **orange** | Plucked | Bell | Wavetables | Filtered noise |
| **yellow** | Bowed | Drum | Wave map | Twin peaks |
| **blue** | Blown | Kick | Wave line | Clocked noise |
| **magenta** | Fluted | Cymbal | Paraphonic | Granular cloud |
| **green** | | Snare | | Particle noise |
| **white** | | Question mark | | Digital modulation |
| **red** | | | | Toy |

The top half's banks are warm colours and the bottom half's cool. What TIMBRE and
COLOR do on each model is in
[Joy's bank tables](https://github.com/Eight4aWish/eurorack_daisy_patch_init/blob/main/daisy_braids_oled/README.md#oscillator-banks).

## Controls

The picture puts Joy's names on the Legio's layout. The module itself keeps Noise
Engineering's panel, and the tables give both.

| Control | Job |
| --- | --- |
| **Knob 1 + CV 1** | **TIMBRE** |
| **Knob 2 + CV 2** | **COLOR** |
| **Left switch** | **Up:** banks 1 to 4. **Down:** banks 5 to 8. **Middle:** the encoder sets **FM depth**, and the model chosen last keeps playing |
| **Right switch** | **Middle:** the encoder does what the left switch says. **Up:** the encoder is **TUNE**, fine only, a whole tone either side in 1.5-cent clicks; a press goes back to true pitch. **Down:** the envelope, **ATTACK** then **DECAY**; a press moves from one to the other |
| **Encoder press** | With the right switch in the middle: **mute** |
| **Left LED** | The bank's colour. Dark while the encoder is editing TUNE, the envelope or FM depth |
| **Right LED** | The model's colour. While editing, the setting: TUNE in amber, turning green at true pitch; ATTACK in amber and DECAY in blue, brighter as each goes up; FM depth in blue, brighter as it goes up |
| **Muted** | Both LEDs dark. While editing, the right one still shows the setting |

When both switches are off the middle, the right switch wins.

| Jack | Job |
| --- | --- |
| **FSU** | Gate: strikes the model and opens the envelope |
| **Encoder CV** | V/oct, calibrated by the module at power-on. C3 at 0 V |
| **CV 1** | TIMBRE, added to knob 1 |
| **CV 2** | COLOR, added to knob 2 |
| **In L** | FM |
| **Out L** | the voice |
| **Out R** | the same voice |

Each knob's CV jack is summed with it in the Legio's own hardware. In R isn't used.

## FM

In L is Braids' FM input. **FM depth starts at none**, so you can patch audio or an
LFO in and blend it in from nothing: put the left switch in the middle and turn the
encoder. All the way up it is Braids' full depth, 30 semitones at full scale, which
is where Joy on the patch.Init() has it fixed. The Legio's audio inputs are
AC-coupled, so a steady voltage does nothing. As on Braids, FM moves the pitch once
every 24 samples, 4,000 times a second.

## The envelope and the gate

**ATTACK** and **DECAY** each run from 1 ms to 6 s. The envelope holds open while
the gate is high, then decays. It starts at a 1 ms attack and a half-second decay.

With nothing in the gate jack, Joy drones. The first gate hands the voice to the
envelope, and from then on it plays notes. Unmuting brings the drone back until the
next gate. The plucked model and the PERCUS bank have their own decay and sound only
when struck, by a gate or by changing model.

## Known limits

- **Nothing is kept over a power cycle.** Each half starts on its first model, with
  TUNE at true pitch and FM depth at none.
- **There is no sync input,** and In R does nothing.

## Provenance

Braids is MIT-licensed, © Émilie Gillet (Mutable Instruments). Joy on Legio is built on
Noise Engineering's MIT-licensed [open-legio](https://github.com/noiseeng/open-legio),
their board support for the Legio. Joy itself is MIT. The
[firmware README](https://github.com/Eight4aWish/eurorack_daisy_patch_init/tree/main/legio_braids)
has the build, and the steps that give the release file byte for byte.
