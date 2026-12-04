---
title: Vibe coding Eurorack Hardware
eyebrow: Circuits as code
date: 2026-12-04
summary: Circuit blocks vibe-coded with Claude, built by hand, then made into a PCB.
graphic: /renders/boy_blocks_grid.png
chips:
  - Claude skills
  - N8Synth
  - KiCad
repo: https://github.com/Eight4aWish/eurorack_electronics
cta: /tutorials/vibe-coding-eurorack-hardware/
order: 3
draft: false
video: FQr4_dQQqKI
songs: []
---
## Boy, a vibe-coded Eurorack platform

Boy is a Eurorack module platform. Its board carries more inputs and outputs than any one 10HP
panel can use, and an [n8synth](https://www.n8synth.co.uk/) control deck of jacks, pots, buttons
and a screen is wired to it by hand. So the same board becomes different modules with a few
jumper wires and new firmware, and firmware can change what a jack does: a CV jack can be an input
or an output, and the DC-coupled audio outs double as CV outs.

Two boards so far, with four apps between them:

- **Rev A** takes a Teensy 4.1. It runs three apps, chosen at power-on: a **Move companion** that
  brings the Ableton Move into the rack, **Chordal**, a four-voice chord engine, and a port of
  Mutable Instruments **Warps**, the test of audio all the way through the board. Its noise test
  puts it on a par with the factory patch.Init(), which uses the same codec.
- **Rev B** has a Pico 2 socket, laid out panel first. Its first app, **Health**, runs on an
  ESP32-P4 board in that socket and turns hands in front of a camera into control voltages. It gets
  a video of its own.

## How every block was made

Every block went through the same six steps, with Claude doing the reading and writing the
scripts, and a check at every hand-over:

1. **Review:** published schematics, read block by block: over forty designs.
2. **Design:** the spec, with each choice, its numbers and who decided.
3. **Schematic:** written by Python, not drawn, with every chip pin checked against its datasheet.
4. **Netlist:** every pin on every net, checked against what the generator meant.
5. **Breadboard:** the first channel of each block, laid out on the n8synth breadboard and checked
   against that netlist.
6. **PCB:** routed by script, checked by KiCad's own rules, and made by JLCPCB.

The AI does get things wrong, and it sounds just as confident when it does. The checks are what
make vibe coding hardware work.

![Rev A, block by block: each block's parts lit on the board](/opt/boy_blocks_grid.med.webp)

## The circuit blocks

Four blocks get the full treatment in the video: the research, the choice, the netlist on a
breadboard, and where it sits on the board. The rest follow at a glance.

| Block | The choice |
|---|---|
| Audio in | Hot Eurorack audio into a codec with a 3 V full scale: 100k in, 15k back, biased to the codec's 2.5 V midpoint |
| CV in | No op-amps, no mux, sixteen bits: 1k straight into an ADS8688, with a TVS at each jack |
| CV out | A 16-bit DAC, its 0–2.5 V turned into ±5 V by an op-amp, with the offset from the DAC's own reference so drift cancels |
| The jack switch | One jack either way: switch on and the DAC drives it, while the ADC still listens, so outputs calibrate without a cable |
| Power | Two ±12 V rails become four, so the converters and pots never share a rail with the logic |
| Audio out | A two-pole filter on the way out: 20 V peak to peak, DC-coupled, so it can carry CV too |
| Gate in | A comparator, not a transistor, with a threshold set by resistors and hysteresis, so a noisy edge can't chatter |
| Gate out | A shift register: 3.3 V logic in, 5 V gates out, safe to patch |
| Pots | Ratiometric, on their own ADC, so the reading can't drift with the rail |
| Buttons and encoder | More switches than pins: nine lines on one I2C expander |
| Screen, memory and LEDs | The I2C bus for a hand-wired screen and an EEPROM, and a 5 V buffer for an LED chain |
| TRS MIDI | Added at the review: an opto in, and the LED chain's buffer out, so the only new part is the opto |

## Breadboard layouts as code

The n8synth board is a solderable breadboard: the same row-and-rail layout as a solderless one, but
you keep it. That makes the layout, which part goes in which row, the real design work, and the
thing most likely to go wrong at 11pm with a hot iron in your hand.

So the layout is a **file**. A netlist goes in, a placement comes out, and it can be drawn and
checked before anything is soldered: every connection the circuit needs, confirmed present on the
board you're about to build. The layout also carries a build order, a group of parts at a time
with a test at the end of each, so every block is proved as it goes in rather than at the end.

That's the real argument for describing a circuit as code: not the drawing, the **checking**. The
same idea runs all the way to the PCB, where Boy's deck was wired to the board a batch at a time,
each batch tested before the next.

## Downloads

Everything is public, and shared as it is: use it at your own risk. Boy carries more than most
designs need, so it should cut down easily to yours.

- **The boards** (CC BY-SA 4.0): each one's gerbers, parts list and placement files, for
  [Rev A](https://github.com/Eight4aWish/eurorack_electronics/tree/main/hardware/analogue_board/teensy_core_midi/fab)
  and [Rev B](https://github.com/Eight4aWish/eurorack_electronics/tree/main/hardware/analogue_board/pico_revb/fab).
  Upload them to JLCPCB with assembly, then wire the deck to the board by hand: each board's
  `output/wiring_map.md` lists every wiring hole and its signal. Rev A's files have the fix for the
  MIDI opto's pads that JLCPCB caught on our order. That version hasn't been made yet, so check the
  opto's pin 1 in JLCPCB's placement preview.
- **The Claude skills** (MIT): [circuit-block-review](https://github.com/Eight4aWish/eight4awish/tree/main/skills/circuit-block-review)
  reviews a block of your circuit against published, proven designs, and
  [n8synth-layout](https://github.com/Eight4aWish/eight4awish/tree/main/skills/n8synth-layout) lays
  it out on an n8synth breadboard and checks it net by net. Copy a skill's folder into
  `~/.claude/skills/`, and Claude uses it when a task fits.
- **The layout tool** (MIT): [tools/visualizer](https://github.com/Eight4aWish/eurorack_electronics/tree/main/tools/visualizer)
  in eurorack_electronics, which draws and checks the layouts. Boy's block layouts are in its
  `layouts/` folder.
- **Rev A's firmware**: the Move companion, Chordal and Warps, in
  [eurorack_modules](https://github.com/Eight4aWish/eurorack_modules/tree/main/src/teensy_move),
  built with PlatformIO.

## The JLCPCB order

Both boards were made and assembled by JLCPCB, from files the scripts wrote.

| | Rev A | Rev B |
|---|---|---|
| Ordered | 16 October | 3 November |
| Arrived | 30 October | 16 November |
| Layers | 6 | 6 |
| Assembled by JLCPCB | 299 parts, 58 types | 301 parts, 59 types |
| Flagged by JLCPCB | The MIDI opto's pads | Nothing |
| Boards | 5, 2 of them assembled | 5, 2 of them assembled |
| Cost, landed | £347 | £333 |

## Thanks

To Émilie Gillet for Mutable Instruments Warps, and Matthias Puech for Parasites, which our port is
built on; to PJRC for the Teensy and its Audio library; to n8synth for the breadboard and deck; to
the people behind the designs our reviews read, and to EuroPi for its approach to calibration; to
Befaco, apf.audio and Espressif for the parts of Health I didn't make; and to JLCPCB for making the
boards, and for catching our mistake. Not affiliated with, or endorsed by, any of them.
