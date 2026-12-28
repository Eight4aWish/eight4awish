---
title: Secret on Legio
date: 2026-12-27
summary: >-
  Secret's twenty-four chaotic oscillators on Noise Engineering's 6HP Legio.
platform: Legio
tags:
  - Oscillator
  - Chaos
panel: /renders/legio_secret_flat.png
status: built
firmware: https://github.com/Eight4aWish/eurorack_daisy_patch_init/tree/main/legio_chaos
binary: >-
  https://github.com/Eight4aWish/eurorack_daisy_patch_init/releases/download/secret_legio-v1.1.0/secret_legio-v1.1.0.bin
extraBinaries: []
firmwareVersion: v1.1.0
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
      Power-cycle. The left LED shows the bank the left switch is on, white or
      red, and the right LED lights orange: that bank's first model.
  links:
    - label: Daisy Web Programmer
      url: https://flash.daisy.audio
    - label: Noise Engineering firmware
      url: https://noiseengineering.us/portal/firmware/
  note: >-
    With dfu-util instead: `dfu-util -a 0 -s 0x08000000:leave -D
    secret_legio-v1.1.0.bin -d ,0483:df11`. It can end with `Error during
    download get_status` after `File downloaded successfully`. That's the
    module restarting into the new firmware, and it's harmless. Don't hold the
    encoder while you power on: that starts open-legio's hardware test mode,
    not Secret.
video: ''
draft: false
---
## Overview

**Secret** is a chaotic oscillator. It runs strange attractors (sets of equations
that never quite repeat) fast enough to hear, and plays them from V/oct like any
other voice. There are twenty-four of them. One knob, **TAME**, takes each from free
chaos to a locked note.

This is Secret on **Noise Engineering's Legio**, a 6HP module with a Daisy inside, an
encoder, two knobs, two three-way switches and two colour LEDs. The sound engine is
the same code as on the Alchemy Lab, unchanged, on the same STM32H750 at the same
480 MHz. *On a Hermetic Modular Alchemy Lab? Secret started there:
[Secret](/modules/secret/).*

Named, like everything here, after the nursery rhyme: *seven for a secret, never to*
*be told*. Not affiliated with, or endorsed by, Noise Engineering.

## Twenty-four models

**Left switch up** plays the twelve models that hold a pitch, and **down** the twelve
that land near the note and wander round it. The encoder steps through the bank, one
model a click, and each bank remembers where you left it. The left LED shows the
bank, white for PITCHED and red for WILD, and the right LED shows the model.

| Right LED | Left switch up: PITCHED, left LED white | Left switch down: WILD, left LED red |
| --- | --- | --- |
| **orange** | Rössler | Genesio–Tesi |
| **yellow** | Van der Pol | Sprott P |
| **blue** | Sprott K | Lorenz |
| **magenta** | Ueda | Chua |
| **green** | Duffing | Sprott G |
| **white** | Coupled Rössler | Shimizu–Morioka |
| **red** | Driven pendulum | Rikitake |
| **cyan** | Aizawa | Lorenz–Lü–Chen |
| **violet** | Moore–Spiegel | Arneodo |
| **lime** | Forced Brusselator | Dadras |
| **pink** | Chaotic Colpitts | Sprott H |
| **teal** | Thomas | Hindmarsh–Rose |

The [Secret page](/modules/secret/) has the four families they fall into, and what
TAME does to each one.

## Controls

The picture puts Secret's names on the Legio's layout. The module itself keeps Noise
Engineering's panel, and the tables give both. A slip-on face mask with Secret's names
is drawn, but not yet printed.

| Control | Job |
| --- | --- |
| **Knob 1 + CV 1** | **CHAOS**: the attractor's main parameter |
| **Knob 2 + CV 2** | **TAME**: free chaos at zero; turn it up and the module steers the attractor onto one of its own orbits that repeats at the note |
| **Left switch** | **Up:** the pitched bank. **Down:** the wild bank. **Middle:** the encoder sets **CHAR**, the second parameter, and the bank chosen last keeps playing |
| **Right switch** | **Middle:** the encoder does what the left switch says. **Up:** the encoder is **TUNE**, a whole tone either side of C3 in 1.5-cent clicks; a press goes back to C3. **Down:** the envelope, **AD** then **SR**; a press moves from one to the other |
| **Encoder press** | With the right switch in the middle: **mute** |
| **Left LED** | The bank: white for PITCHED, red for WILD. Dark while the encoder is editing TUNE, the envelope or CHAR |
| **Right LED** | The model's colour. While editing, the setting: TUNE in amber, turning green exactly at C3; AD in yellow and SR in blue, brighter as each goes up; CHAR in blue, brighter as it goes up |
| **Muted** | Both LEDs dark. While editing, the right one still shows the setting |

When both switches are off the middle, the right switch wins.

| Jack | Job |
| --- | --- |
| **FSU** | Gate |
| **Encoder CV** | V/oct, calibrated by the module at power-on. C3 at 0 V |
| **CV 1** | CHAOS, added to knob 1 |
| **CV 2** | TAME, added to knob 2 |
| **Out L** | the attractor's X |
| **Out R** | the attractor's Y |

Each knob's CV jack is summed with it in the Legio's own hardware. The two audio
inputs aren't used.

TUNE is for trimming. Each model sits its own distance off the note, so play a note
into V/oct and turn TUNE until the one you're on is in tune.

## The envelope and the gate

AD and SR are the Alchemy Lab's two envelope macros. **AD** sets the attack (0.5 ms
to 1 s) and the decay (2 ms to 2 s) together. **SR** sets the sustain and the
release (2 ms to 4 s) together.

With nothing in the gate jack, Secret drones. The first gate hands the voice to the
envelope, and from then on it plays notes. Unmuting brings the drone back until the
next gate. A gate restarts the attractor only if the last note has died away, so
legato notes carry on from where the system was.

## Seeing it

Out L and Out R carry the attractor's X and Y. Patch both into an X/Y scope and you
see the shape the sound is making: Rössler's spiral, Lorenz's butterfly, Chua's
double scroll. A locked note draws a figure that stands still, and a slipping one
turns.

## Known limits

- **Nothing is kept over a power cycle.** Each bank starts on its first model, with
  TUNE at C3.
- **Six models top out inside the playing range** at mid settings, as on the Alchemy
  Lab: Hindmarsh–Rose around 230 Hz, Dadras 630, Chua 640, Thomas 690, Colpitts 810
  and Moore–Spiegel 1.1 kHz. Above that the note stops rising.
- **CV is read at control rate**, so there is no audio-rate FM.
- **There is no FREEZE** yet, and the audio inputs do nothing.

## Provenance

Built on Noise Engineering's MIT-licensed [open-legio](https://github.com/noiseeng/open-legio),
their board support for the Legio. Secret itself is MIT. The
[firmware README](https://github.com/Eight4aWish/eurorack_daisy_patch_init/tree/main/legio_chaos)
has the build, and the steps that give the release file byte for byte.
