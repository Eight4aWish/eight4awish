# Module inventory

Every module across every repo, in one place — the reference to hand to Claude at the
start of a session, since no single repo sees them all.

**This file is the canonical copy.** It lives here, at the top of the tree, because this
is the site repo the other repos hang off. Every repo's `CLAUDE.md` points at it.

Source of truth for anything published is `eight4awish/src/content/modules/*.md`
(that collection drives the website). This file is the superset: it also carries the
modules that have no page yet, and the repo/firmware mapping that the site frontmatter
does not record.

**Hardware detail lives in [`MCU_MODULES.xlsx`](MCU_MODULES.xlsx)**, alongside this file —
every module carrying a microcontroller, set out by MCU part, memory, Wi-Fi and SD, CV and
audio I/O, display and panel controls, with a confidence level and a source on every row.
This file says what exists; that one says what is inside it. It also records what is
deliberately *not* on it — the analog modules, the FPGA-based Silver/Gold, the Teensy
Expander and the Turing family — so none of them gets re-checked.

**Repos:** `eurorack_modules` (firmware monorepo) · `eurorack_daisy_patch_init` (Daisy) ·
`eurorack_electronics` (analog + layout tooling) · `tiliqua` (FPGA, fork of apfaudio) ·
`eight4awish` (site) · `eight4awish-video` (Remotion motion graphics) ·
`seeed-recorder` (RP2040 module + Mac app) · `build123d` (panels as code — the authority
on every own-build panel width) · `eurorack_electronics_private` (third-party reference
material only) · `eight4awish_private` (strategy/roadmap, private)

---

## Released — the rhyme-named family

Named after *"one for sorrow, two for joy…"*. These have a site page, a panel STL, a
tagged release and a downloadable binary.

| Module | Repo | Firmware | Platform | Version | Based on | Licence |
|---|---|---|---|---|---|---|
| **Sorrow** | `eurorack_daisy_patch_init` | `daisy_grids/` | Daisy Patch Submodule | v2.4.1 | MI Grids | GPL-3.0-or-later |
| **Joy** | `eurorack_daisy_patch_init` | `daisy_braids_oled/` | Daisy Patch Submodule | v1.5.0 | MI Braids | MIT |
| **Joy Lite** | `eurorack_daisy_patch_init` | `daisy_joy_lite/` | Daisy Patch Submodule | v1.4.0 | MI Braids | MIT |
| **Girl** | `eurorack_modules` | `src/ksoloti_elements/` | Ksoloti Big Genes | v1.2.3 | MI Elements | MIT |
| **Silver** | `tiliqua` | `gateware/src/top/silver/` | Tiliqua (FPGA) | mesh-0.6 | original | CERN-OHL-S-2.0 |
| **Gold** | `tiliqua` | `gateware/src/top/gold/` | Tiliqua (FPGA) | mesh-0.6 | original | CERN-OHL-S-2.0 |
| **Secret** | `eurorack_daisy_patch_init` | `daisy_chaos/` | Alchemy Lab | v1.3.0 | original (the Teensy Chaos) | MIT |
| **Mirth** | `eurorack_daisy_patch_init` | `daisy_neural/` | Daisy Patch Submodule | v1.1.0 | NAM A2-Lite (Keith Shepherd's engine, MIT) | MIT |
| **Mirth Lite** | `eurorack_daisy_patch_init` | `daisy_neural/` (`make LITE=1`) | Daisy Patch Submodule | v1.1.0 | as Mirth | MIT |
| **Wish on Alchemy Lab** | `eurorack_daisy_patch_init` | `daisy_beads/` | Alchemy Lab | v1.0.0 | MI Beads | MIT |
| **Wish on Daisy patch.Init()** | `eurorack_daisy_patch_init` | `daisy_beads_patch_init/` | Daisy Patch Submodule | v1.1.0 | MI Beads | MIT |
| **Secret on Legio** | `eurorack_daisy_patch_init` | `legio_chaos/` | Noise Engineering Legio | v1.1.0 | Secret, on open-legio | MIT |
| **Joy on Legio** | `eurorack_daisy_patch_init` | `legio_braids/` | Noise Engineering Legio | v1.0.0 | MI Braids, on open-legio | MIT |

Notes:
- **Joy / Joy Lite** are one macro-oscillator generation on shared DSP and calibration.
  **Joy v1.5.0, 2026-12-18** (tag `joy-v1.5.0` on `f24b487`, with its NOTICES): one V/Oct
  calibration per module (`common/unit_cal.h`), which also measures the empty FM jack; `FAIL` in
  place of a silent fallback; libDaisy v9.0.0. The released file is a clean build that anyone can
  reproduce byte for byte (steps in its README and release notes), played by David that day
  ("sounds fine"). Joy Lite's release is still v1.4.0, with the same changes in the source,
  not yet flashed. Joy is the 48-model OLED version; Joy Lite is
  screenless, a curated 16 models. Joy Lite has no page of its own — it ships as an
  extra binary on Joy's page.
- **Silver / Gold** share the `mesh/` 2D-mesh base and ship as one site page
  (`tiliqua.md`, titled "Silver/Gold"). Silver is a stereo struck drum head, Gold a
  stereo scanned wavetable. Working names during development were LACUNA and ORBITA.
  They are **bitstreams, not firmware**, licensed CERN-OHL-S-2.0 like the upstream they
  sit in (`mesh.py` carries the SPDX header), and the exception to "a panel STL" above:
  they run on the Tiliqua's own panel. `build123d` holds a model of that panel for the
  site renders, not a panel to print. Released 2026-09-04 (page), video 2026-09-17.
- **Sorrow is GPL-3.0-or-later** (Grids is copyleft, unlike most MI sources) and runs
  `BOOT_SRAM`, so it needs the Daisy bootloader.
- **Mirth / Mirth Lite** (*two for mirth*, the rhyme's other second line) are one generation,
  like Joy and Joy Lite: NAM A2-Lite captures off the card (AMPS), nineteen not-amps built
  from ten of the starter captures and four random-weight networks (NOT-AMPS), and seven
  filters learned from the rack's Wasp and Swords (FILTERS), with a dry/wet mix and a drive.
  Mirth adds a 64×48 OLED where the B8 toggle was; Lite runs on a stock patch.init(), B7
  stepping patches and banks on both. v1.0.0 released 2026-10-03, v1.1.0 2026-10-29 (tags
  `mirth-v1.1.0` / `mirth_lite-v1.1.0`). Two pages, one per video, both videos to follow:
  Mirth (amps) at `/modules/mirth/` and Mirth (filters) at `/modules/mirth-filters/`.
  Release assets: both `.bin`s, `mirth-v1.1.0-card.zip` (the twelve CC0/CC BY starter
  captures, `notamps/`, the seven CC BY 4.0 filters, `STARTER_CAPTURES.md`, `FILTERS.md`),
  and a notices file each. Panel: `build123d/panels/daisy_neural.py`.
- **Secret** (*seven for a secret*) is a chaotic-attractor oscillator: twenty-four models,
  V/oct and TAME, on the Alchemy SDK. It succeeds the Teensy **Chaos**, whose six attractors are
  its first bank, and since 2026-11-11 runs on that Teensy's hardware too (below). Released 2026-10-02 (page, tag `secret-v1.0.0`); its video, `Y63HBeIlHHY`, was published 2026-12-18 and is on the page. Listed the same day on Daisy's Community Garden (bell.daisy.audio/garden), the first firmware there for the Alchemy Lab.
  **v1.2.0, 2026-12-10** (tag `secret-v1.2.0`, with its NOTICES): **twenty-four models on
  two buttons**, B1 PITCHED the twelve that hold a pitch and B2 WILD the twelve that wander,
  twelve of them new; top notes about three and a half semitones higher. It ran on the
  module as 1.2.0-dev from 2026-12-08; the record is `docs/SECRET.md` section 3 in
  `eurorack_daisy_patch_init`, with a prior-art and sources check of 2026-12-10.
  Secret (Teensy) has the same two lists of twelve on one button since 2026-12-13 (tap,
  hold, longer hold); from 2026-12-09 until then, four banks of six behind a main menu.
  **v1.3.0, 2026-12-17** (tag `secret-v1.3.0` on `9c256a0`, with its NOTICES), on his
  Alchemy Lab since that day: **TUNE is a fine tune**, two semitones either side of C3 at
  its centre, unquantised, with V/OCT setting the note and the octave (it ran 27.5–880 Hz),
  played since 2026-12-13, "the tuning work really well"; and **TAME's ring stays dark on
  the eight models TAME has no hold on**. His Teensy has both (`eurorack_modules` `d31dcb2`),
  its screen reading `TAME --` on the same eight. The tuning record, with which models hold a
  note, is `docs/SECRET.md`, "Tuning by the knob".
  It is the other exception to "a panel STL": it runs on the Alchemy Lab, flashed over
  USB-C through Hermetic's own bootloader. The site image is a series-style render
  (`build123d/panels/alchemy_secret.py`). `daisy_chaos/panel/` has an optional PCB
  faceplate made from Hermetic's KiCad template, with gerbers for JLCPCB. The DSP is in
  `common/chaos_core/`; the plan and measurements are in `docs/SECRET.md`. Bench on
  2026-10-02: X/Y draws on Tiliqua's `xbeam` from both the CV and the audio outs. Pitch
  follows V/oct; strict 1 V/oct was judged not to matter, so there is no calibration of
  our own. TAME brings every model under some form of control. **v1.1.0, 2026-10-12**
  (tag `secret-v1.1.0` on `e417203`, with its NOTICES): TAME rebuilt as delayed
  feedback control (Pyragas), settling each model on one of its own orbits and leaving
  Lorenz, Chua and Lorenz–Lü–Chen free; B2 unused (it was Auto/Force/Sync); 480 MHz
  with every step cap re-measured; zero-crossing note starts, and a gate re-seeds only
  from silence. Played on David's module before release.
- **Secret on Legio** is Secret on Noise Engineering's 6HP Legio (`legio_chaos/`): the same
  `chaos_core`, unchanged, on Noise Engineering's `open-legio` (MIT) in place of libDaisy, with
  the AD/SR envelope kept as Braids has it. **v1.1.0, 2026-12-28** (tag `secret_legio-v1.1.0` on
  `14a4ee6`, with its NOTICES, which also carry newlib's linked routines): the left LED shows the
  bank and the right one the model, or what is being edited; muted, both are dark. 110,500 bytes of
  the H750's 128 KB internal flash, through the STM32's ROM bootloader. The released file is a clean
  build that gives the same file from any folder (SHA-256 `a1532085…`). David flashed that file with
  the Daisy Web Programmer, the page's main route, and it "works fine". v1.0.0 (2026-12-27) showed
  the model on the left LED. Page `/modules/secret-legio/`; its video is the
  Legio one, with Joy on Legio. The third exception to "a panel STL": it runs under the Legio's own
  panel. Its face mask (`build123d/panels/legio_mask.py`) is a draft, not yet printed or checked
  on the module. The site image is a series-style render (`build123d/panels/legio_secret.py`).
- **Joy on Legio** is Joy on the Legio (`legio_braids/`; built as `joy_legio.bin`): all 48 of
  Braids' models in Joy's eight banks, with Secret on Legio's gestures. The left switch holds banks
  1–4 up and 5–8 down, and its middle is FM depth, which starts at none, for FM on In L; Out R
  copies Out L. Braids' DSP is unchanged, at its own 96 kHz in blocks of 24, built with Joy's flags
  on `open-legio`. **v1.0.0, 2026-12-28** (tag `joy_legio-v1.0.0` on `678dc6d`, with its NOTICES):
  122,020 bytes of the 128 KB internal flash. The released file is a clean build that gives the
  same file from any folder (SHA-256 `b3ab2aca…`). David flashed that file and it "works fine". The
  name is Joy's, not Braids': Émilie Gillet asks that Mutable's names not go on other people's
  devices, so the folder keeps the source's name and the firmware takes ours. Page
  `/modules/joy-legio/`; its video is the Legio one, with Secret on Legio. No face mask yet. The
  site image is a series-style render (`build123d/panels/legio_joy.py`).
- **Wish** (*eight for a wish*, the line the channel is named from) is **Mutable
  Instruments Beads** on the Alchemy Lab, ported as soon as Mutable published the source
  on 2026-10-12 in Émilie's time zone (`pichenettes/eurorack` `d8f4739`, MIT; committed
  01:09 +0200, which is 23:09 UTC on the 11th). Beads' DSP is compiled from the submodule
  with one flag changed (libDaisy has no 24 kHz setting, so dirty tape takes Beads' 48 kHz path);
  `src/wish.cpp` replaces its drivers and UI. Six knobs plus a B3-held layer (the four
  attenuverters as randomisers, FEEDBACK, REVERB); J3 V/OCT, J4 SEED, J5 FREEZE, J6–J8
  TIME/SIZE/DENSITY CV. Released 2026-10-12 (page, tag `wish-v1.0.0` on `da4b0a5`, the
  default build, with `wish-v1.0.0-NOTICES.txt`); the video is to follow. Like Secret it
  runs on the Alchemy Lab's own panel; the site image is a series-style render
  (`build123d/panels/alchemy_wish.py`).
- **Wish on Daisy patch.Init()** is Wish on a **stock** patch.init, no OLED (`daisy_beads_patch_init/`): the same Beads DSP, pot laws and load governor as `daisy_beads/`, `BOOT_SRAM` through the Daisy bootloader. Four knobs on three layers with catch (PLAY toggle down: TIME, SIZE, DENSITY, PITCH; TONE toggle up: SHAPE, DRY/WET, FEEDBACK, REVERB; RANDOM while B7 is held), B7 tap FREEZE, B7 held 2 s SETTINGS (quality, input, gate out), Joy's V/OCT calibration; settings at QSPI 0x7E0000, clear of Joy's 0x7F0000. Released 2026-10-12 (page `/modules/wish-patch-init/`, tag `wish_patch_init-v1.0.0`, bin + NOTICES). **v1.1.0, 2026-12-18** (tag `wish_patch_init-v1.1.0` on `f3ccfbd`, with its NOTICES): the module's V/OCT calibration, shared with Joy, on libDaisy v9.0.0; a clean build that reproduces byte for byte (SHA-256 `6d0c0d44…aeb01868`), played by David first ("sounds fine"). Listed the same day on Daisy's Community Garden, the first firmware there for the patch.Init. Bench 2026-10-12: steps 1–5 of its README checklist pass; load and saving not run. Panel and render `build123d/panels/daisy_wish_patch_init.py`. The two pages are titled **Wish on Alchemy Lab** (`/modules/wish/`, the promoted URL, kept) and **Wish on Daisy patch.Init()**; the Alchemy page is dated a day later so it leads the front page.

## Built, page drafted

Have a `src/content/modules/*.md` entry with `draft: true` — awaiting write-up + video.

**These names are internal.** Nothing here is released, so the names are working
titles and will often change before a page goes live. Do not treat a clash with a
commercial module as a problem, and do not raise one: it is only worth a thought at
release, for the name actually chosen then.

| Module | Repo | Firmware | Platform | Page |
|---|---|---|---|---|
| **Boy** | `eurorack_electronics` (hardware); `eurorack_modules` (firmware) | `src/teensy_move/`, env `teensy41`, `docs/TEENSY_MOVE.md` | Teensy 4.1 on the analogue board Rev A (`teensy_core_midi`), n8synth 10HP deck | `boy.md`, a draft until a firmware release: Rev A's panel render, the three apps, and a link to the tutorial. The Boy video (2026-12-04) lives on the tutorial `vibe-coding-eurorack-hardware`, not here: David, "this content makes more sense as a tutorial rather than a module focused video". Of the two assembled Rev B boards (`pico_revb`), one is **Health** (under "Built, no page yet"; a working name: Health, or Boy's name for every Rev A and Rev B board, as on 2026-11-04, is undecided, David 2026-11-13). The other was to be Wealth, dropped on 2026-11-18 (under "Not modules"); it is spare. Move companion's panel and screen on the new board: six CV outs (DAC8568), four gate outs, stereo audio in and out (PCM3060), a push encoder in place of the button and pot 1, TRS MIDI in (Type A). Hardware built, and every function it uses tested, 2026-11-01, as "Boy2"; renamed Boy the same day. Its firmware took over `src/teensy_move/`. Modes chosen at power-on: 1 the Move companion (works on the bench 2026-11-01; TRS MIDI in not yet tried), 2 Chordal (one finger plays four notes that lead into the next chord, from a bank of 16 patches: pads, brass, stabs, plucks, keys, strings the audio inputs ring; works from MIDI 2026-11-05, MIDI only by design), 3 Warps (a port at 96 kHz, with Parasites' eight further modes and Chordal's engine as IN 1, for a voice on the vocoder to sing the chords; stock Warps on the bench 2026-11-02 and 04, where the rate, the internal carrier and CV in pass, by ear; audio in works (2026-11-06); calibration later; Parasites flashed 2026-11-05, with META and chords together at 61 % CPU on the heaviest patch; most of its modes not yet tried). Board notes: `docs/analogue_board_reva_firmware.md` in `eurorack_electronics`, **read it before any firmware work**. Move companion (called "the old Boy" in notes before 2026-12-03) and its Teensy Expander were retired on 2026-11-05: their code is at the tag `teensy-move-old-final` in `eurorack_modules`. |
| **Secret (Teensy)**, once **Chaos** | `eurorack_modules` | `src/teensy_chaos/`, env `teensy_chaos`, `docs/TEENSY_CHAOS.md` | Teensy 4.1 | No page of its own: Chaos's draft became `secret.md`. **Since 2026-11-11 the Teensy Chaos hardware runs Secret**, the same twelve models, TAME and gated envelope as on the Alchemy Lab, from a copy of `chaos_core` (commit `f1e8ca8`). **On the module since 2026-12-09:** the twenty-four models of Secret 1.2.0 in four banks of six (loops, driven, butterflies, wild) behind a long-press main menu, with the envelope under Settings, from `chaos_core` at `10c7df8`. From the top the pots are TUNE, CHAOS, CHAR and TAME, the Alchemy Lab's order, and the jacks CHAOS CV, TAME CV, V/OCT and GATE, the Alchemy Lab's four inputs; flashed to the module 2026-12-10. The module wears a panel lettered for Secret (David, 2026-12-18), drawn in build123d. **Flashed 2026-12-12** (`eurorack_modules` `f5bee8f`): TUNE spans three octaves, 55–440 Hz, and settles on the nearest semitone when the knob stops, as on the Alchemy Lab. **Played 2026-12-13** (David): off pitch by 20 to 40 cents depending on the model, the banks "a pain to navigate to", choosing Drone or Gated "fiddly", and noise with the envelope that the Alchemy Lab does not have. TUNE as a fine tune (two semitones either side of C3) was flashed the same day (`af6b0f9`) and works. **The menu went the same day**, at his word: one button, tap for the next model, hold for the other list (the Alchemy Lab's PITCHED and WILD, twelve each), longer hold for the envelope page, where a tap is Drone or Gated; flashed, not yet played. The noise is open. Played that evening (David: the CHAOS pot "is still changing the chaos setting when I thought it was the pot which selects between envelope and drone", and "sometimes the menu button seems to get ignored for a while"), and the code reviewed: a timer now reads the button every millisecond where `loop()` read it once a pass, the envelope page says `TAP FOR GATED`, a failed CV-converter transfer is counted on the screen, and a pot waiting for pickup shows an arrow (`70ff7d9`, 2026-12-13; `docs/TEENSY_CHAOS.md`, "Played, and the review"). On the module since 2026-12-17: the same with `TAME --` on the eight models TAME has no hold on (`d31dcb2`). Played 2026-12-18: "seems fine" (David). Until 2026-12-13: short press for the next model in the bank, long press for the main menu (banks A to D, and Settings, which holds the envelope). The screen goes off after 20 s. Audio in unused, for another day. Its bench of 2026-12-09 ran every model at its step limit in 65–82% of a block (43–51% in November, at lower limits). The November firmware was played on David's module on 2026-11-11, and the menu on 2026-12-10 ("works fine"). The Chaos firmware is at the tag `teensy-chaos-final`. Not the Behringer **Chaos** in the rack, which is a random sampler. |
| **CortHex** | `eurorack_modules` | `src/nanoesp32_corthex/` | Arduino Nano ESP32 (NORA-W106 / ESP32-S3) | `corthex.md`. CV6 is a 0–5 V gain CV that drives **either** the Behringer Four Play or a Thonk T03, whichever is patched — `main.cpp:1048` and `proxy.py` name different ones and both are valid. |
| **Daisy MultiOsc** | `eurorack_daisy_patch_init` | `daisy_multiosc/` | Daisy Patch Submodule | `daisy-multiosc.md` |
| **Daisy MultiFX** | `eurorack_daisy_patch_init` | `daisy_multifx_oled/` | Daisy Patch Submodule | `daisy-multifx.md`. **Since 2026-11-11 this unit runs Mirth** with the unreleased FX bank (`daisy_neural`, `make FX=1`), as the Mirth module does: one in each rack. Mirth's FX bank rewrote eight of MultiFX's effects from scratch (`daisy_neural/FX.md`). The unit's MultiFX flash is backed up in `eurorack_electronics/tools/noise_test/backups/`. ~~Repurposed for the neural experiment~~ — **not any more**: the Patch SM came back in stock on 2026-09-25, so `daisy_neural/` gets a fresh patch.init() and this unit is untouched. **Its hand-built sibling, Daisy MultiFX (Seed)** (bare Daisy Seed, 6HP n8synth panel), **was retired on 2026-11-11**: the noise test measured it 6–17 dB noisier than this unit, with a 6.2 kHz line from its screen and 27 dB more hum (`eurorack_electronics/docs/noise_test.md`). Its code is at the tag `multifx-seed-final` in `eurorack_daisy_patch_init`. **Its Daisy Seed (a 1.2) was desoldered on 2026-11-12** and passes `seed_check` (SDRAM, QSPI, codec, no shorts or bridges on D0–D30), so it's a spare. Move companion's Teensy 4.1 was socketed and is back in the box, a spare too. |
| **Pico2W OnC Lite** | `eurorack_modules` | `src/pico2w_oc/` | Pico 2 W | `pico2w-onclite.md`. Same board as the EuroPi, so board-level findings transfer between them. |
| **ESP32 ClkLinkRec** | `eurorack_modules` | `src/esp32_clklinkrec/` | XIAO ESP32-C5 | `esp32-clklinkrec.md` — the **HTTP/WiFi** trigger path into Seeed Recorder, for a rig that moves. Protocol v2.0, mDNS `_recorder._tcp.local.` on port 8765, with a `RECORDER_HOST` fallback in `secrets.h`. |
| **AMYboard PatchBank** | `eurorack_modules` | `src/amyboard_patchbank/` | shorepine AMYboard (ESP32-S3) | `amyboard.md` |
| **Dual Pingable LPG** | `eurorack_electronics` | `docs/lpg_*` | analog (Buchla 292 path) | `dual-lpg.md` |

## Built, no page yet

Nothing in `src/content/modules/` covers these.

| Module | Repo | Firmware / docs | Platform | What it is |
|---|---|---|---|---|
| **Seeed Recorder (RP2040)** | `seeed-recorder` | `firmware/` | Seeed Xiao RP2040, **1U tile** | Capture trigger for the Retrospective Mac app over **USB-MIDI** (button → Note On; Note On → LED). Momentary switch on `D5`, LED on `D0`. **USB-powered — no Eurorack bus power in v1.** Built with arduino-pico + Adafruit TinyUSB. Any MIDI controller sending the same Note triggers it too. |
| **ESP32 ClkLink** | `eurorack_modules` | `src/esp32_clklink/` | ESP32-Dev + MCP4728 | The original Ableton Link clock/reset generator; predecessor to ClkLinkRec. OFF / INTERNAL / LINK switch. **GPL-2.0-or-later** (links Ableton Link). |
| **Health** (*eleven for health*; working name) | `eurorack_electronics` | `docs/analogue_board_revb.md` §8, `docs/analogue_board_revb_bringup.md` | ESP32-P4 on the analogue board Rev B, 10HP | Gesture controller: a camera on top of the rack tracks two hands, and each hand's x, y and size come out on six CV outs at ±10 V, aimed at the Befaco Oneiroi. Panel `build123d/panels/p4_gesture.py`; the TLQ-SCREEN is its display. **Board and deck built, and every function the panel uses tested, 2026-11-18**, on the test program `firmware/analogue_board_revb_test`. The camera shows on the TLQ-SCREEN the same day, upright at 43 frames/s (`firmware/p4_camera_screen`). **First gesture program, a proof of concept, 2026-11-19** (`firmware/p4_gesture`): Espressif's hand detector at about 11 pictures a second, each half of the picture a vertical fader on CV1 and CV3 (0–10 V) into the Oneiroi's supersaw volume and echo dry/wet mixer (the echo since 2026-11-20, David: a better demo than the filter cutoff); good enough for the Boy/Health video, optimising to come. Name undecided: Health, or Boy's name for every Rev A and Rev B board (David, 2026-11-13). |

## Designed, not built

Netlist, BOM and journal only: **not built yet** (David, 2026-11-04).

| Module | Repo | Firmware / docs | Platform | What it is |
|---|---|---|---|---|
| **MOD2 / Melon** | `eurorack_electronics` | `docs/mod2_*` | mixed-signal, n8synth 6HP | Dual-firmware-compatible board running 25 published HAGIWO voices — every MOD2 *and* Melon firmware unmodified. 7805 from +12V, both indicator types populated, JP1/JP2 promoted to panel switches. |

## Panel widths

Every own-build panel is generated from [`build123d`](https://github.com/Eight4aWish/build123d);
`render/out/<module>/manifest.json` carries `panel_w` / `panel_h` in mm and is the authority
here. HP is `panel_w / 5.08`; panels are cut a little under nominal for clearance (50.5 mm
reads as 9.94HP and means 10HP).

| Module | HP | Format |
|---|---|---|
| **Girl** | 20 | 3U |
| **Secret** · **Wish** (the Alchemy Lab's panel) | 12 | 3U |
| **Sorrow** · **Joy** · **Mirth** · **Boy** · **Secret (Teensy)** · **CortHex** · **Daisy MultiOsc** · **Daisy MultiFX** · **AMYboard PatchBank** · **Dual LPG** · **Health** | 10 | 3U |
| **Silver** · **Gold** · **Pico2W OnC Lite** · **MOD2/Melon** · **mkikick** | 6 | 3U |
| **ESP32 ClkLinkRec** | 4 | 3U |
| **Seeed Recorder** | 8 | **1U** |

MOD2/Melon and mkikick take their 6HP from the n8synth platform rather than a build123d
manifest.

## Panel layouts — where to get one

`panel_w` above is the width. For the *layout* — which knobs, which jacks, what they are
labelled and roughly where they sit — work down this list and stop at the first hit. It
exists because a session once invented three panels rather than admit it had no source.

1. **`MCU_MODULES.xlsx`** — the `CV & gate in`, `CV & gate out`, `Audio in`, `Audio out`,
   `Display` and `Panel controls` columns. Covers every module with a microcontroller,
   purchased ones included, and carries a confidence level per row.
2. **The module's own repo**, for anything open — `hardware/panel/` in
   [`ogham`](https://github.com/Eight4aWish/ogham) has the real silkscreen as SVG and KiCad.
   Labels come out of these; coordinates usually do not, because the text is outlined paths.
3. **`build123d`** — own-builds only. `render/out/<module>/manifest.json`.
4. **A vendor image.** When 1–3 draw a blank, take the product photo from the maker's site
   and read the panel off it. This is the normal ending, not a failure: most purchased
   modules are not in any of the repos.

**A blank is a finding.** `MCU_MODULES.xlsx` says "Not recorded in the repos" where it means
it, and that sentence is an instruction to go to step 4 — not permission to guess. Whatever
step 4 turns up gets written back into the xlsx so the next session starts at step 1.

`eight4awish-video/src/rigModules.ts` marks each panel with the source it came from —
`photo`, `descr`, `inventory` or a build123d manifest. Keep that marker honest; it is how
anyone tells a measured panel from a remembered one.

## Companion software

Not modules, but first-party and part of how the modules are used.

| Software | Repo | What it is |
|---|---|---|
| **Retrospective** | `seeed-recorder` (`mac-app/`) | Menu-bar Mac app (SwiftUI `MenuBarExtra`, macOS 14+). Continuously buffers **every channel** of the CoreAudio input to per-channel circular files, so a capture writes the last 30 s – 30 min (default 60 s) as 32-bit float WAVs — for when the best take just happened and nothing was recording. Joins Ableton Link as a **follower**, baking the live tempo into filenames and WAV metadata: `YYYY-MM-DD_HH-MM-SS[_<bpm>bpm]_ch<NN>.wav`. |
| **LLM proxy** | `eurorack_modules` (`tools/llm-proxy/`) | FastAPI service translating prompts into six named patches for CortHex. |

**Three trigger paths, one capture engine** — the RP2040 module over USB-MIDI, ClkLinkRec
over HTTP/WiFi, and the menu bar itself. Identical output from all three.

## Not modules

Worth recording so they don't get re-counted:

- **`daisy_fm4op` / `daisy_interval_osc` / `daisy_scanned`** — these are
  *engines inside* Daisy MultiOsc, not separate modules. MultiOsc boots a chooser and
  hosts FM4OP, INTVL, SCAN and WAVES (a plain sine/triangle/saw/square VCO) behind one
  universal panel. `daisy_fm4op` and `daisy_interval_osc` also have standalone builds;
  `daisy_scanned` is engine source only. The BYTEBEAT engine (`daisy_bytebeat`, ported
  from Ogham) left MultiOsc and was deleted on 2026-10-24, since the Ogham is in the rack.
- **`tiliqua` `beamrace/`, `xbeam/`, `polysyn/`, `macro_osc/`, `sid/`, `sampler/`, etc.** —
  upstream apf.audio gateware (Seb Holzapfel, CERN-OHL-S-2.0), inherited by the fork.
  Only `mesh/`, `silver/` and `gold/` are original work.
- **`eight4awish-video`** — Remotion motion graphics for the channel, not a module.
- **`seeed-recorder/mac-app/`** — the Retrospective Mac app; see Companion software above.
  The repo *does* also hold a real module in `firmware/`, so the repo as a whole is not
  software-only.
- **`eurorack_electronics` `tools/`** — n8layout templates, the layout visualiser and the
  schematic generator. Tooling that produced the LPG and MOD2, not modules themselves.
- **`eurorack_electronics_private`** — third-party reference only: published schematics
  (DAFx Buchla 292, AI017, NLC LPG, Doepfer A-101-2, Bergmann's redrawn 292), photographs
  of the assembled Dual LPG boards, and the MKI x ES drum material. Private because it
  redistributes other people's work, not because it is secret. **No original designs and
  no modules of its own** — it was checked, and it adds none.
- **Wealth** (*twelve for wealth*, a working name) — **dropped, David 2026-11-18**: "not a
  current planned project". It was the second assembled Rev B board with a Pico 2 W, to host
  Workshop Computer programs and MOD2/Melon voices. The board arrived with Health's on
  2026-11-16 and is spare, never brought up. The code stays in `eurorack_modules` `src/revb`
  (`docs/REVB_COMPUTER.md`, `docs/REVB_MOD2.md`), unmaintained.

## Platform vocabulary

The site's `platform:` frontmatter field. Keep these spellings consistent:

`Daisy Patch Submodule` · `Teensy 4.1` · `Arduino Nano ESP32` · `Pico 2W` · `XIAO ESP32-C5` ·
`AMYboard` · `Ksoloti` · `Tiliqua` · `Alchemy Lab` · `analog`

Note the site currently writes the Daisy platform as `Patch Submodule` (no "Daisy"
prefix) — that is the string in the frontmatter today.

---

# Purchased gear

Everything here is bought, not built. **The list of modules is David's own, given
2026-09-18** — that is the authority for *what is owned*. Maker and function are
verified or high-confidence; **HP is the weak column** and is marked per row.

HP key: **✓** verified against manufacturer or retailer · **◆** confirmed by David directly.
Sizes marked ✓ that come from `eight4awish-video/src/rigModules.ts` are from panels
modelled against the real hardware, so those are the most trustworthy of all.

## In the rack

| Module | Maker | HP | Function | Notes |
|---|---|---|---|---|
| **Ornament & Crime v4.1** ("O.R.N.8") | CCTV | 12 ✓ | sequencer / quantizer / CV / MIDI-to-CV | Teensy 4.1. Runs **Phazerville 2.0**; four MIDI-In quadrants programmed. One of three clock sources. |
| **Plaits** | CCTV | 12 ✓ | macro oscillator | Mutable clone on **Plaits 1.2 alt firmware**. The oscillator in the CortHex voice. |
| **Rings** | CCTV | 14 ✓ | resonator | Mutable clone (Immutable Rings), Thonk DIY kit. Why no Rings engine was written for MultiOsc. |
| **Peaks** | CCTV | 8 ✓ | envelope / LFO / drum | Mutable clone (Immutable Peaks). Four functions in 8HP: ADSR, LFO, tap-tempo LFO, drum synth. |
| **Swords** | Behringer | 18 ◆ | dual multimode filter | **Mutable Blades clone, analog.** Two 12 dB state-variable filters built from op-amps with V2164 VCAs; no microcontroller (Mutable's published schematic, `blades_v40.sch`). **Cutoff and resonance are both under CV.** Mode morphs LP→BP→HP, Routing blends single/parallel/series. Drive is one stage on each filter's input, before the filter: DRIVE (with CV) sets the amount, and Response (no CV) sets its character, "continuously variable between round soft-clipping, and a two-stage wavefolder" (Blades manual), so the fold is the far end of the drive, not a separate section. Response also moves where the filter self-oscillates, with the input silent (bench, 2026-10-21), so the drive stage interacts with the resonance loop as well. Self-oscillation starts at less Res the higher the cutoff: with Response fully anticlockwise, Res at 3–4 o'clock, and none with Freq fully clockwise (`daisy_neural/SWORDS.md`). The filter in the CortHex voice. |
| **Surges** | Behringer | 8 ✓ | multimode filter | **Mutable Ripples clone, analog**: 2164 VCAs and 13700 OTAs, no microcontroller. High-pass, band-pass and low-pass, with band-pass and low-pass switchable between 12 and 24 dB/oct; 18 Hz–18 kHz. Two audio ins (one with a gain control), FM in with a bipolar attenuator, 1 V/oct, and **resonance under CV**. Self-oscillates and plays from the 1 V/oct in. 35 mA on each rail. Specs from Thomann's listing. Added 2026-10-23. |
| **Steps** ×2 | Behringer | 14 ✓ | function generator / sequencer | **Mutable Stages clone.** Six stages each; two units chain to 36 segments, which is presumably why there are two. |
| **Four Play** | Behringer | 12 ✓ | quad VCA + mixer | Coolaudio V2164A. DC-coupled, cascaded outs so Mix alone makes it a 4-in VC mixer. **See the CV6 note below.** |
| **Four LFO** | Behringer | 12 ◆ | quad LFO | **Xaoc Batumi clone.** Fader per LFO, assignable waveforms, 500 Hz down to ~28 hours. **Every output is ±5 V with no level control** (Behringer's quick start guide: 10 Vpp on sine, assign and square, DC-coupled, and no level controls among its controls; XAOC's Batumi manual: each output "–5V to +5V"), so a CV input that wants less needs an attenuator in between (the A-138a will do). **Width conflict:** Behringer's spec gives **14 HP** (71.12 mm); the 12 here was confirmed by David. Checked 2026-11-21. |
| **Chaos** | Behringer | 18 ✓ | random gates + random CV | Analog random sampler, two chained sub-sections. |
| **Abacus** | Behringer | 20 ✓ | function generator / CV maths | Modelled on Buchla 257 + 281. Four CV ins with depth and direction; lag / slew / portamento. **As an LFO** (Behringer's quick start guide, checked 2026-11-21): CYCLE makes channel 1 or 4 loop, its pace from RISE and FALL; the UNITY outs swing 0 to +10 V regardless of the attenuverter; each channel's own OUTPUT passes its attenuverter (clockwise from noon attenuates, anticlockwise inverts), so about halfway clockwise gives 0–5 V. The pick for Warps' ALGO sweep on Boy. |
| **Waves** | Behringer | 14 ✓ | function generator / tidal modulator | **Mutable Tides clone** (UNI out 0–8 V, BI out ±5 V, no level knob; the LEVEL input scales both as a VCA, normalled to 8 V: the Tides original manual) — three generator modes, AR and AD envelopes, looping VC-LFO and VCDO, morphing waveforms. Its **Smoothness** control is a wavefolder clockwise of centre (and a 2-pole low-pass counter-clockwise), so `ROADMAP.md:48` is right to count it alongside Chopping Kinky as West-Coast folding. |
| **903A Random Signal Generator** | Behringer | 4 ✓ | noise source | From Behringer's Moog System 55 range. White and pink noise, two outputs each, no CV. +25 mA / −35 mA (Behringer's page). **The rack's first patchable noise source:** the Proton's noise is only a level in its mixer, not a jack. Bought 2026-11-08 from Amazon UK, installed 2026-11-09. |
| **Turing Machine Mk II** | Music Thing Modular | 10 ✓ | random looping sequencer | A 16-bit shift register producing clocked random CV that can be locked into repeating loops by the Length control. Steerable, not programmable — sequences cannot be saved or returned to once changed. Host for the three expanders below. |
| **Turing Pulses** | Music Thing Modular | 4 ✓ | trigger / gate expander | Eleven rhythmic pulse-train outputs derived from the sequence. Connects at the back by 16-way ribbon; works with Mk2, or Mk1 with the backpack. |
| **Turing Volts** | Music Thing Modular | 4 ✓ | CV expander | A variable 5-bit DAC: five bits off the GATES expansion port through five pots to one summed CV out. |
| **Turing Voltages** | Music Thing Modular | 12 ✓ | CV expander | Two CV outputs set by 8 faders. |
| **Random8** | Befaco / Mylar Melodies | 8 ✓ | random CV | Eight channels (PRESET / DIVIDR / PROB / STYLE / OFFSET / SCALE / SLIDE / STEPS). Three wander Girl's resonator: P2 brightness, P3 damping, P4 position. |
| **Output Bus** | Befaco / DivKid | 8 ✓ | stereo output mixer | The 8HP mixing version, **not** the 4HP "OUT". Everything lands here except Joy. |
| **Chopping Kinky** | Befaco | 8 ✓ | dual wavefolder | Voltage-controllable, two channels, with a chop output that picks between them via zero-cross detector or external gate. Almost certainly the unnamed "Befaco folder" of `ROADMAP.md:48`. |
| **A*B+C** | Befaco | 6 ✓ | dual four-quadrant multiplier | Multiply, offset, invert; works as a VCA for CV or audio. |
| **Instrument Interface (I4)** | Befaco | 8 ✓ | preamp / envelope follower | Mic (with +48 V phantom), instrument and line up to modular level. Envelope follower and gate/trigger extractor with positive and inverted outs. |
| **Mutes (MK2)** | Befaco / DivKid | 24 ✓ | mute / routing utility | **Fitted with its Intellijel-format 1U panel**, which mounts the board sideways — so it is 24HP in 1U, where the same module on its 3U panel is 4HP. VCA-based, click-free, with performable 3-way switches and cascading normalled inputs. |
| **Oneiroi** | Befaco | 30 ✓ | stereo synth voice | **Full DIY kit, bought 2026-09-18 from Exploding Shed — built and working.** Sine, supersaw and a wavetable oscillator that reads the looper buffer, multimode filter, 3-band resonator, 2-tap echo, reverb, 5 s looper, randomizer. +12 V 200 mA. **Rebel Technology OWL mk3 inside** (STM32H7 / Cortex-M7, same MCU family as Daisy, so the same ARM toolchain builds for it) — also a firmware target, see Host hardware below. |
| **T01 VCO** | Thonk | 4 ✓ | oscillator | **Analogue**, SSI2131 core. Sine, triangle, saw and square outs (10 Vpp), PWM CV, hard sync, linear FM, coarse/fine and an octave switch, 0.5 Hz–8 kHz; an LFO mode down to 200 s. +12 V 30 mA, −12 V 26 mA. Thonk's announcement, as reproduced on matrixsynth 2024-11-21 (thonk.co.uk blocks fetches). So the rack *does* have an analogue VCO that shows PWM, sync and FM. SQR → T03 VCA A. |
| **T03 Dual VCA** ×2 | Thonk | 6 ✓ | dual VCA | A left, B right. One is the VCA in the CortHex voice. |
| **BUF (T06)** | Thonk | 4 ◆ | buffered multiple | Precision multiple: three channels of 1-in / 3-out. |
| **A-124** | Doepfer | 8 ✓ | multimode filter (Wasp) | VCF 5, after the EDP Wasp: CD4069 inverters used as op-amps. **Only the cutoff is under CV:** CV 1 (~1 V/oct, no attenuator) and CV 2 (through its attenuator). Res, Lev (input level) and Mix (LP → notch → HP on the LP/HP out) are knob only. Outputs: BP and LP/HP mix. Cannot self-oscillate. Note the variants: A-124 SE, and the A-124-2 SE mini at 4HP. |
| **A-142-3** | Doepfer | 4 ✓ | AD/AR envelope + VCA | Toggle picks A/D or A/R, a second toggle picks envelope or free-running LFO. Envelope drives a linear VCA. 555 timer + CEM3381. |
| **A-148** | Doepfer | 4 ✓ | dual sample & hold | S/H or T/H per sub-module by jumper. |
| **A-138a** | Doepfer | 8 ✓ | 4-channel linear mixer | |
| **Scales** | Intellijel | 8 ✓ | dual quantizer + sequencer | 35 factory scales, 35 storable sequences up to 128 steps, one-octave keyboard for live scale selection. Shift/Interval on output 2 for harmonies. |
| **Steppy 1U** | Intellijel | 28 ✓ | gate sequencer | **Intellijel-format 1U tile.** Four tracks, 64 gates, eight memory slots. Per-track length, gate length, clock divider, swing, delay offset and probability. (The 3U Steppy is a different module at 8HP.) |
| **Beatsi** | Omni-tone | 8 ✓ | drum voice | Six trigger ins. Fed by O&C outs e/f/g/h → KICK / SNARE / HI-HAT / CRASH. |
| **Rhythmi** | Omni-tone | 14 ✓ | generative drum sequencer | Built-in generative algorithm driving up to five voices. Designed to pair with Beatsi. |
| **DivSkip** | Making Sound Machines / DivKid | 8 ✓ | trigger / gate processor | Four channels, eight modes: Bernoulli, clock divider, Turing, Euclidean (split + classic), ramp/gate length, retrigger, 64-step patterns. |
| **FX Aid 1U** | Happy Nerding | 24 ◆ | DSP effects | **Intellijel-format 1U tile**, not a 3U module — it lives in a 1U row. Spin FV-1 based: 32 effects in 4 banks of 8, three controls plus analog dry/wet with CV, four storable presets, reflashable. |
| **Alchemy Lab** | Hermetic Modular | 12 ✓ | open DSP platform | **Electrosmith Daisy inside** (Daisy Seed 2 DFM — STM32H750, 64 MB SDRAM), MIT-licensed SDK, stereo audio in/out, six pots, three buttons, six firmware-controllable CV jacks, USB-C MIDI, microSD, 102 addressable LEDs, no screen. The fallback host for `daisy_neural/` if it outgrows the patch.init's CV. **This unit is V2 hardware** (MCP4728 on J3–J6). The target for **Secret**, the chaos oscillator replacing the Teensy Chaos (`eurorack_daisy_patch_init/daisy_chaos/`). The SDK builds with CMake and pins its own libDaisy. |
| **Monsoon** | Jakplugg | 12 ✓ | granular / texture | Clouds redesigned to 12HP with bi-colour illuminated faders for the four granular parameters. **Typhoon is Jakplugg's *expanded* Monsoon**, so `ROADMAP.md:49`'s "Typhoon = Clouds" is the same family, not a different module. |
| **Ogham** | Keeos | 10 ✓ | dual bytebeat oscillator | Two formulas from a pool of 100, CV over the A and B parameters plus sync and timing. **You own the module whose code became your BYTEBEAT engine**, `daisy_bytebeat`, ported from keeos-io/ogham (MIT) with the same 100-formula bank. Because of that, the engine was taken out of MultiOsc and deleted on 2026-10-24; it is in `eurorack_daisy_patch_init`'s git history. **Built 2026-09-18** from Steve's PCB and panel, panel hardware from stock and AliExpress. Runs **patched, non-stock firmware** — v1.18 plus an encoder fix for the substitute EC11, on branch `encoder-credit-partial-detent` at [`Eight4aWish/ogham`](https://github.com/Eight4aWish/ogham). **Do not reflash from keeos.io**: the web flasher would silently revert it. |
| **EuroPi** | Allen Synthesis | 8 ✓ | clock / CV (programmable) | **Built with a Pico 2 W** (RP2350 + wifi). Reprogrammable in MicroPython; config lives at `/config/EuroPiConfig.json` on the Pico. Runs a Pamela's-style firmware; the repos call it "Pam's clone". One of four clock sources — a swung clock from it gives a swung Sorrow pattern. |
| **ES-10** | Expert Sleepers | 12 ✓ | audio interface | 8-channel DC-coupled ADAT. End of the chain; every audio out terminates here. |
| **ADSR** | N8Synth | 4 ✓ | envelope | Single column: IN, A, D, S, R, OUT. |
| **Hi-Hat** | Erica Synths / Moritz Klein | 8 ✓ | drum voice (hi-hat) | **mki x es.EDU full DIY kit.** Analogue 808-style hi-hat: Tune, Tone, Decay. Same book series as mkikick, but bought as a kit and built to its own panel — mkikick was laid out from the schematic, which is why only that one sits under Home builds. |

### 1U tiles

Four modules sit in a 1U row rather than the 3U rows, all **Intellijel 1U format** —
which is not interchangeable with the Pulp Logic / Synthrotek 1U "tile" format. Note that
a module's 1U width is not its 3U width: Mutes mounts sideways on its 1U panel and goes
from 4HP to 24HP.

| Module | HP (1U) |
|---|---|
| **Steppy 1U** (Intellijel) | 28 |
| **FX Aid 1U** (Happy Nerding) | 24 |
| **Mutes MK2** (Befaco / DivKid) | 24 |
| **Seeed Recorder** (own build) | 8 ◆ |

**84HP in total**, which fills a standard row exactly. The Seeed Recorder's panel is
`build123d/panels/seed_panel.py` — 40.64 × 39.3 mm, four M3 corner holes for Tiptop rails
— not in the `seeed-recorder` repo, which is why it looked unrecorded. It is also the one
tile drawing no bus power: it runs off the USB cable to the Mac, so the row is three
powered tiles, not four.

## Home builds in the rack

Laid out from a schematic rather than bought as a kit. The line that matters here is who
did the **layout**, not who did the soldering — a DIY kit is a purchased module you
happen to assemble yourself, so kits live in **In the rack** with everything else
(Rings, the Thonk and CCTV modules, Hi-Hat, Oneiroi, Ogham).

| Module | Source | Function |
|---|---|---|
| **mkikick** | home build — laid out on the N8Synth solderable breadboard, with an extra amp stage | kick drum |

Working material for the kick lives in **`eurorack_electronics_private`** under
`docs/refs/mki_x_es/` — netlists, breadboard placements and visualiser layouts
transcribed from the *MKI x ES EDU DIY Modular* book.

## Host hardware for own firmware

Purchased, but the platform rather than the instrument.

| Hardware | Maker | HP | Hosts |
|---|---|---|---|
| **Big Genes** | Ksoloti | 20 ✓ | Girl |
| **Tiliqua** | apf.audio | 6 ✓ | Silver, Gold |
| **Alchemy Lab** | Hermetic Modular | 12 ✓ | Secret, Wish. Also listed under In the rack, where it runs Hermetic's own firmwares too. |
| **Legio** | Noise Engineering | 6 ✓ | **Joy on Legio v1.0.0** on the module since 2026-12-28, working (`legio_braids/`, 122,020 bytes); **Secret on Legio v1.1.0**, released 2026-12-28, working: `eurorack_daisy_patch_init` `legio_chaos/`, on `open-legio`, 110,500 bytes of its 128 KB (above, under Released). Bought second-hand 2026-12-21, arrived 2026-12-24. Daisy Seed2 DFM (STM32H750). Stereo in and out; a push encoder and two knobs, each with its own CV jack (the encoder's −2 to +5 V and calibrated to 1 V/oct, the knobs' 0–5 V); a gate/sync jack; two three-way switches; two RGB LEDs. Noise Engineering's `open-legio` (MIT) and libDaisy's `daisy_legio.h` both support it. |
| **FM-1** | M-VAVE | — | Nothing yet; arrived 2026-12-24. A small desktop FM synth with keys, to go behind a Eurorack panel: first a gate in through its key contacts, perhaps later the board cut down. |
| **Patch Init / Patch Submodule** | Electrosmith | — | Sorrow, Joy, Joy Lite, Mirth, MultiOsc, MultiFX |
| **AMYboard** | shorepine | — | AMYboard PatchBank |
| **Oneiroi** (Rebel Technology OWL mk3 inside) | Befaco | 30 ✓ | Nothing yet. The stock firmware is GPL-3 C++ built with OwlProgram, one model per header, with a VCV Rack build for laptop testing and make targets that load to RAM, store to a slot, or emit a sysex file. A modified Oneiroi is on the roadmap; the kit is built and working on stock firmware, so the hardware is ready for it. |
| **Solderable breadboard platform** (4/6/10HP + 10HPS) | N8Synth | 4–10 | Dual LPG, MOD2/Melon, and the board geometry the layout visualiser validates against |

## Case and power

| Item | Maker | Notes |
|---|---|---|
| **Cases** | home build | Built on **Tiptop Audio Z-Rails**. |
| **Zeus** ×2 | Tiptop Audio | Bus power. |
| **CP1A** | Behringer | Bus power. |

## Outside the rack

| Gear | Maker | What it does |
|---|---|---|
| **Proton** | Behringer | Semi-modular. Dual VCF, dual LFO, 2 ADSR + 2 ASR, wavefolder, 40-in/24-out patchbay. No delay and no overdrive. Reference: `eurorack_modules/docs/PROTON_SIGNAL_ROUTING.md`. |
| **Move** | Ableton | Groovebox. Boy is its Eurorack bridge: MIDI-to-CV, clock, reset and drum triggers. |
| **Scarlett 16i16** | Focusrite | USB interface, Mac default input. Rack patches to inputs 1&2. The capture source in the recorder protocol. |

**There is no Neutron.** David has the Proton only (said 2026-11-03). This table listed a
Behringer Neutron, with its BBD delay and overdrive, from 2026-09-18 until then. Its only
basis was `eurorack_modules/docs/NEUTRON_SIGNAL_ROUTING.md`, a reference written on
2026-05-31 while the Proton docs were being corrected. That doc is not a record of
ownership. The "Neutron" in the video and Resolve notes is iZotope's mixing plug-in.

---

Sources: manufacturer and retailer pages, checked 2026-09-18. doepfer.de and
modulargrid.net are blocked by this session's proxy, so Doepfer figures come from
retailers and are the least certain of the ✓ set. The A-124 row was later checked
against doepfer.de and its manual (2026-10-17): 8 HP, as listed.
