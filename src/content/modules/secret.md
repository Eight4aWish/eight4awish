---
title: Secret
date: 2026-10-02
summary: >-
  A chaotic oscillator for the Alchemy Lab — twenty-four strange attractors, with
  V/oct and one knob from free chaos to a locked note.
platform: Alchemy Lab
tags:
  - Oscillator
  - Chaos
panel: /renders/alchemy_lab_secret_flat.png
status: built
firmware: https://github.com/Eight4aWish/eurorack_daisy_patch_init/tree/main/daisy_chaos
binary: >-
  https://github.com/Eight4aWish/eurorack_daisy_patch_init/releases/download/secret-v1.3.0/secret-v1.3.0.bin
extraBinaries: []
firmwareVersion: v1.3.0
flash:
  intro: >-
    The Alchemy Lab ships with Hermetic Modular's own bootloader, so there is
    nothing to install first and no SD card involved. The firmware goes on over
    the front-panel USB-C from a web page. No compiler needed.
  warn: >-
    Not the Daisy route. There is a Daisy Seed inside, but do not use the Daisy
    Web Programmer or a .bin on an SD card — the Alchemy Lab has its own
    bootloader, and its own programmer.
  bootSteps: []
  steps:
    - Download the .bin above.
    - Connect the Alchemy Lab's front-panel USB-C to your computer.
    - >-
      Power on while holding B3. The rings spin a warm-white comet, then breathe
      slowly: the module is waiting for firmware.
    - Open the Hermetic Modular Web Programmer and load the .bin.
    - >-
      When it finishes, power-cycle. B1's LED lights orange — Rössler, the first
      model.
  links:
    - label: Hermetic Modular Web Programmer
      url: https://hermeticmodular.com/program
  note: >-
    Building from source? `make program-live` reflashes a running Secret over
    USB with no buttons at all. It needs node and dfu-util 0.11 or later; the
    firmware README has the rest.
video: Y63HBeIlHHY
draft: false
---
## Overview

**Secret** is a chaotic oscillator. It runs strange attractors — sets of equations
that never quite repeat — fast enough to hear, and plays them from a V/oct input like
any other voice. There are twenty-four of them, on two buttons.

The problem with a chaotic oscillator is the word *oscillator*. Left alone, most of
these systems have no steady pitch. Secret runs each one at a speed set by V/oct, so it
plays near the note from the start, and adds one control, **TAME**. At zero the
attractor runs free. Turn it up and the module steers it onto one of its own orbits
that repeats at the note — keeping its grit at first, then settling into a clean,
periodic tone. The interesting part is the middle.

It runs on the **Hermetic Modular Alchemy Lab**, an open DSP platform with a Daisy
inside, six knobs with LED rings, three buttons and six CV jacks.
*On a Noise Engineering Legio? Secret runs there too:
[Secret on Legio](/modules/secret-legio/).*

Named — like everything here — after the nursery rhyme: *seven for a secret, never to*
*be told*. A system that is completely determined, and still can't be predicted. Not
affiliated with, or endorsed by, Hermetic Modular.

## Twenty-four models

**B1, PITCHED**, steps through twelve models that hold a pitch. **B2, WILD**, steps
through twelve that land near the note and wander round it. The button that is playing
shows its model's colour and the other goes dark. Each remembers where you left it.

|  | B1: PITCHED | B2: WILD |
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

They fall into four families, by how each one's shape makes its wave:

- **Loops** — one loop that doesn't quite close, so the note's peaks swell and fall
  back: Rössler, Coupled Rössler, Sprott K, Colpitts, Van der Pol, Moore–Spiegel.
- **Driven** — a clock inside the equations sets the note, and the chaos is the system
  failing to keep step with it: Duffing, Ueda, the pendulum, the Brusselator, Aizawa,
  Thomas.
- **Butterflies** — two wings, and no telling when it will cross: Lorenz,
  Lorenz–Lü–Chen, Shimizu–Morioka, Rikitake, Chua, Arneodo.
- **Wild** — wide spirals, and bursts of spikes between quiet stretches: Genesio–Tesi,
  Sprott P, Sprott G, Sprott H, Dadras, Hindmarsh–Rose.

The first two families are on B1 and the last two on B2.

## Tame — from noise to a note

TAME is **delayed feedback control**, from the chaos-control literature (Kęstutis
Pyragas, 1992). Secret compares the voice with itself one note-period ago, and nudges
one of its equations towards repeating. Once the system is on an orbit of its own that
repeats at the note, the nudge falls to nothing — so the tone TAME settles on is the
attractor's own, not a waveform laid over it.

How much that does depends on the model:

- **Rough to clean:** Rössler, Coupled Rössler, Sprott K, Ueda, Aizawa, Duffing, the
  pendulum, Moore–Spiegel, Colpitts, Genesio–Tesi, Sprott G and Sprott P, and Dadras at
  some settings.
- **Subtle:** Hindmarsh–Rose's bursts become more regular.
- **Nothing to tame:** Van der Pol and the Brusselator are periodic already.
- **Left free:** the six butterflies, Thomas and Sprott H. TAME has no orbit it can
  hold them on, so the knob does nothing and its ring stays dark. That is their nature, and for Lorenz and Chua
  it is a known limit of the method.

## Controls

| Control | Job | Control | Job |
| --- | --- | --- | --- |
| **TUNE** | fine tune, two semitones either side of C3; V/oct on J3 sets the note and the octave | **CHAOS** | the main parameter — how chaotic; plus CV on J5 |
| **CHAR** | the second parameter — the character within it | **TAME** | free chaos (0) to the model's own repeating orbit (1); plus CV on J6 |
| **AD** | envelope attack and decay | **SR** | envelope sustain and release |
| **B1 PITCHED** | the twelve that hold a pitch | **B2 WILD** | the twelve that wander |
| **B3 ENV** | Drone (always open) or Gated by J4 |  |  |

| In | Job | Out | Job |
| --- | --- | --- | --- |
| **J3** | V/oct | **J7** | X CV — the raw attractor, for a scope |
| **J4** | gate: in Gated mode it opens the envelope, and restarts the attractor if the last note has died away | **J8** | Y CV |
| **J5** | CHAOS CV, ±5 V across the knob's travel | **J9** | audio L (X) |
| **J6** | TAME CV, ±5 V across the knob's travel | **J10** | audio R (Y) |

The rings show each knob plus its CV.

TUNE is for trimming. Each model sits its own distance off the note, so play a note
into J3 and turn TUNE until the one you're on is in tune. With nothing in J3, Secret
plays around C3. (Up to v1.2.0, TUNE ran the whole five octaves from 27.5 to 880 Hz.)

## Seeing it

Patch **J7/J8** into an X/Y scope and you see the shape the sound is making: Rössler's
spiral, Lorenz's butterfly, Chua's double scroll. It is also the best tuning aid there
is — a locked note draws a figure that stands still, and a slipping one turns.

## Known limits

- **Six models top out inside the playing range** at mid settings — Hindmarsh–Rose
  around 230 Hz, Dadras 630, Chua 640, Thomas 690, Colpitts 810 and Moore–Spiegel
  1.1 kHz. Above that the note stops rising rather than the module overloading.
- **What TAME does on the twelve newest models** was measured on a computer; they have
  been played on the module, but not checked one by one against the list above.
- **V/oct uses the board's own calibration**, which sets each jack's zero but not its
  scale.
- **CV is read at 1 kHz**, so there is no audio-rate FM.
- **No presets.** The button choices reset at power-on.

## Provenance

Secret began on a Teensy 4.1 module of my own, as an answer to what would show off its
processor, and that module runs the same twenty-four models from
[the same engine](https://github.com/Eight4aWish/eurorack_modules/blob/main/docs/TEENSY_CHAOS.md).

TAME is Kęstutis Pyragas's delayed feedback control, with the delay set by the note and
the strength on a knob. His 1992 paper shows it on Rössler's equations, with the same
numbers Secret uses.

Joranalogue's **Orbit 3** is an analogue double scroll with V/oct and a tame/wild
switch, and there is a long line of attractors as slow CV. Some of these twenty-four I
can't find in any other module, or in VCV Rack: the Brusselator, Colpitts,
Moore–Spiegel and Genesio–Tesi among them.

Built on Hermetic Modular's MIT-licensed Alchemy SDK and Electrosmith's libDaisy.
Secret itself is MIT. Thanks to Luke Pendergrass at Hermetic Modular for the Alchemy SDK.
