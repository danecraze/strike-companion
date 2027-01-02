# Changelog

## v1.59 — with Strike MOD FW 0.9.5-beta (2027-01-02)

**New firmware feature** (can be left out in the patcher):
- **HEAD / RIM balance** (F2 on the pad TRIGGER page, shown as **H/R**): one knob per dual-zone pad, −10 … +10, 0 = stock. Minus = fewer false RIM notes (hard head hits that play the rim); plus = fewer false HEAD notes (rim hits that play the head). It moves the line the trigger chip already uses to choose between head and rim; sensitivity and threshold are not changed. One setting per pad for all kits, saved by itself (file `hrbal.bin` on the internal drive). The key only shows on pads it works on: piezo rims on linked cables (a Switch rim or a SPLIT cable has no head/rim choice). Needs the trigger chip update.
- On the hi-hat page, **PEDAL** now uses F1 only (it used F1 + F2), to make room for H/R.
- MOD label now reads "MOD 0.9.5 BETA".

**Strike Companion**
- Firmware patcher: the HEAD / RIM balance option.

## v1.58 — with Strike MOD FW 0.9.4-beta (2026-12-30)

**New firmware features** (each can be left out in the patcher):
- **PC link and live trigger data**: the module answers Strike Companion's link test and, while Strike Companion asks for it, sends every hit, the bleed it causes on other pads, and pad noise. Used by Auto setup, the Live pad view, the Crosstalk check and AUTO on the module.
- **SPLIT**: a cable you unlink on Tools → Kit layout (for example a splash on the Tom 1 rim input) plays as two separate pads, so the tom and the cymbal can sound together. Linked cables work as stock. The pad TRIGGER page shows SPLIT in orange above PIEZO / SWITCH on both inputs of a split cable.
- **Sensitivity past 99**: the pad SENSITIVITY knob goes on to 127 for pads that can't reach full velocity (100–127 = extra gain, the value shows in red).
- **LIVE threshold** (F5 on the pad TRIGGER page): one knob raises the threshold of every piezo pad, so stage vibration (bass amps etc.) doesn't trigger pads. One setting for all kits.
- **AUTO pad calibration** (F3 on the pad TRIGGER page): 5 guided steps (quiet, soft hits, hard hits, crosstalk, done) set sensitivity, threshold, retrigger and XTALK. UNDO puts the old values back.
- **BLEED** (F4 on the pad TRIGGER page): hits on one pad also play other pads you choose at 0–100 % of the hit's velocity, for example snare wires buzzing when you hit a tom. One set for all kits.
- **Layer velocity curves**: layers A and B of a pad each get their own velocity curve (VOICE → VEL page, or the Kit Editor), e.g. a "crack" layer that only fades in on hard hits.
- **Loading bar on the KITS list**: MB left, loaded / total MB and a bar while a kit loads, so you can watch it load without going back to the home screen.
- **>INT**: on the KITS list (USER view), F2 copies the selected SD-card kit and its sounds to the internal drive, where kits load a bit faster (8–10 kits fit, depending on size). The copy appears in the SD KITS category of the internal (PRESET) kits; the SD card is not changed.
- Pad meters: a hi-hat stomp filter mutes the soft bow note that a pedal chick can shake out of the bow sensor.
- MOD label now reads "MOD 0.9.4 BETA".

**Strike Companion**
- New **Tools → Kit layout** page: every cable, input and trigger setting in one table (receive, open, save, send, revert). Link or unlink each cable for SPLIT. Test link.
- **Auto setup**: noise check, pad test with a physical check, then proposed trigger settings with Apply and Undo.
- **Live pad view**: every hit as you play, with threshold, noise and crosstalk marked, and knob changes sent to the module.
- **Crosstalk check**: which pad shakes which, stray triggers and bumps.
- **Copy to internal** in the Kit Editor: copies an SD kit to the internal drive over USB.
- Showing the internal drive on the computer now lets the computer write to it (the Strike Editor's message made it read-only).
- Kit Screen Creator: outline view and "My picture shows the kit" (only the glows are drawn); which pad lights which piece is now set on the Kit layout page.
- Kit Editor: layer velocity curves.
- Firmware patcher: all the new features, quick choices (Kit screen only / App features, stock triggers / Everything).
- From Marco Antonini: all trigger curves decoded (#5), Copy settings between kits (#6), Practice recognises side-stick, rim shots and ride bell (#7), Save as fix in the Instrument Editor (#8), right-click menu to create folders, copy, delete and move instruments and kits (#9), Search for broken kits (#10).

## v1.57 — with Strike MOD FW 0.9.2-beta (2026-11-27)
- Fix: the module could freeze completely (even the power button) when you pressed Back from the kit List view while a kit was still loading. The LOADING box and the pad-page meters no longer ask for a screen refresh while a page is opening.
- Safer loading: the loader no longer sends screen updates from its own task.
- Unticking **LOADING box** now always gives the factory loading screen, also together with a custom kit screen.
- MOD label now reads "MOD 0.9.2 BETA".
- Practice: the kit picture is now the same one as in the Kit Screen Creator / Kit Editor, with the pads lighting up on it (contributed by Marco Antonini, #4).
- Questions such as the velocity-range **Add** button now open a window inside the app instead of a browser pop-up, which some browsers and app versions block; Practice: fixed notes sometimes not being assigned to the right row (contributed by Marco Antonini, #3).

## v1.56 — with Strike MOD FW 0.9.1-beta (2026-11-25)
- **New: faster instrument changes (memory fix).** The stock firmware never frees sample memory: every instrument selected, even while browsing, is added, and when the 200 MB fills up the whole kit is wiped and reloaded (up to ~2 minutes from SD). Now only the sounds the kit no longer uses are dropped and the rest are moved together; the kit stays playable and only the new instrument loads. Tested on a 193 MB SD kit.
- LOADING box: the bar now restarts when you switch kits while one is still loading, and it is red until the kit is playable (soft hits available), then turns blue.
- LOADING box fixes: it always closes when the kit has finished loading (an old copy of the box could come back frozen, e.g. "128/195 MB", after the load had finished), and it no longer leaves a faint outline in fading pad glows.
- MOD label now reads "MOD 0.9.1 BETA".
- Strike Companion: Kit Screen Creator Undo / Redo / Reset; trigger-chip update can be unticked; default updater folder Documents\Strike Updater; Tools → Module debug log (for test firmware); the patcher notes when all features are on (the combination tried on a module, minimal testing).

## v1.38 — with Strike MOD FW 0.9.0-beta (2026-11-23)
First public beta. Based on Alesis Strike firmware v1.5.

**Firmware features**
- Hi-hat page: OPEN / CLOSED calibration knobs, RESET (F1), CAL / OUT meters. Calibration is re-sent to the trigger chip at start-up.
- Trigger chip (Patch 7): pedal calibration maths and hi-hat choke fixes.
- Pad trigger pages: CAL / OUT meters with peak hold.
- Custom kit screen from the Kit Screen Creator (up to 23 hit glows). The standard layout matches the stock screen.
- LOADING box: "Preparing kit…", then loaded / total MB, "Initial samples loaded…", "Loading rest of samples…". It stays until the whole kit is loaded.
- Kick Rim (K2H) on the VOICE (Note Chase) and TRIGGER pages.
- "MOD FW 0.9 BETA" label at the top right of the home screen.

**Strike Companion**
- Firmware patcher: the trigger chip update can be unticked (this also unticks the HiHat page knobs, which need it).
- Firmware patcher: the default updater folder path is Documents\Strike Updater.
- Firmware patcher: builds into the updater folder, keeps the originals, and can put the originals back.
- Kit Screen Creator: Undo / Redo (Ctrl+Z / Ctrl+Y), Reset to the standard kit, presets (Standard kit; Example: 7 cymbals), info help, Save for patching. Without a saved layout, the patcher uses the standard layout.
- Kit Editor follows the Kit Screen Creator layout.

**Known limits:** tested on one Strike Pro only; SD card load time unchanged (hardware limited).

## v1.13 – v1.37
- Development builds: firmware research tools, the Kit Screen Creator, the firmware patcher and the hi-hat calibration work that became Strike MOD FW 0.9.0-beta.

## v1.12 — contributed by Marco Antonini (PRs #1 and #2)
- New Practice mode (PRACTICE button, F3): load a Guitar Pro (.gp3 .gp4 .gp5 .gpx .gp) or MIDI drum score and play along. Shows drum notation, a piano roll and a kit picture that lights up as pieces are played.
- Hit scoring with Easy / Normal / Pro strictness, latency calibration, per-bar accuracy heat-map, final report and progress trend.
- Transport with count-in, looping a selected section, "Loop the worst bars", and a metronome (sounds, subdivisions, accents, silent bars; click from the computer, the module or both).
- The score can be played with app sounds, with a kit's sounds, or on the module over MIDI (including the hi-hat pedal). Simulated-player demo and listen-only mode.
- Export a played lesson as .zip (score + results JSON) or as a PDF with notes coloured by result; load a lesson back later.
- Kit picture: piece names can be dragged and resized; "Pedal closed" option to hear closed hi-hat sounds without the module.
- Save As: folder picker listing the SD card's instrument folders; choose where exported kits are saved.
- File menu: save / load app settings (kit layout, names, practice options) to a file; disconnect all drives.
- Fixed some MIDI errors in practice mode.

## v1.11
- Kit Editor: the kit picture sits in a column on the right (drag its edge to resize), pad settings use the space on the left.

## v1.10
- Cleaned up for public release: About box with disclaimer, wording fixes.

## v1.09
- Hi-hat pedal positions follow the factory instruments (decoded from the factory hi-hats); Quick Hi-Hat cymbal and pedal import that sorts samples into positions by file name.

## v1.08
- Undo / redo in both editors, editor buttons in the top bar, compact resizable layout, kit size shown when a kit is selected, hi-hat pedal-position bar with Factory default / Revert.

## v1.07
- All kit settings confirmed (gate time, note off, MIDI channel, FX, EQ/compressor ranges); smaller kit picture; Arrange mode with custom pad names.

## v1.06
- Shows the module's internal drive on the computer via MIDI SysEx (as the Strike Editor does).

## v1.05
- New layout modelled on the Strike Editor: menus, kit picture, knobs, Edit FX, Kit Size, Instrument Editor, Quick Instrument.

## v1.04
- Internal drive and SD card open together; tree view and search; start from a preset and save as a user kit.

## v1.03
- Automatic kit size with 200 MB warning; factory content read-only; new instrument view.

## v1.02 and earlier
- Live hi-hat meter, MIDI-OX log and analysis, trigger settings editor; first kit and instrument editing.
