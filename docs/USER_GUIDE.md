# Strike MOD FW — User Guide

**Strike MOD FW 0.9.5-beta** · built with **Strike Companion v1.59**

Strike MOD FW is unofficial, community-made firmware for the **Alesis Strike Pro** drum module. It adds features to the official Alesis v1.5 firmware. You build it yourself from your own copy of the official v1.5 update files, in your web browser. Nothing is uploaded anywhere.

> ### ⚠ Use entirely at your own risk
> - This is **unofficial beta** firmware. It is **not made, tested, endorsed or supported by Alesis or inMusic**.
> - Modified firmware may make the module behave wrongly, or stop working until you flash the original files again (see [Going back to stock](#7-going-back-to-stock)).
> - It is **not covered by the Alesis warranty**. Flash the original firmware back before any service or warranty claim.
> - **Never turn off or unplug the module while an update is running.**
> - No warranty of any kind is given. You are responsible for any result.

---

## Contents
1. [What it adds](#1-what-it-adds)
2. [What you need](#2-what-you-need)
3. [Set up the updater folder](#3-set-up-the-updater-folder)
4. [Optional: design your kit screen](#4-optional-design-your-kit-screen)
5. [Build the firmware](#5-build-the-firmware)
6. [Flash the module](#6-flash-the-module)
7. [Going back to stock](#7-going-back-to-stock)
8. [Using the new features](#8-using-the-new-features)
9. [Troubleshooting](#9-troubleshooting)
10. [Known limits](#10-known-limits)
11. [Reporting problems](#11-reporting-problems)

---

## 1. What it adds

| Feature | Where you see it | Firmware part |
|---|---|---|
| **Hi-hat calibration**: OPEN / CLOSED knobs, a RESET key and live pedal meters | Trigger settings → **HiHat** page | main app + trigger |
| **Hi-hat choke fixes** and pedal calibration (Patch 7) | how the hi-hat plays | trigger |
| **Pad meters**: CAL (what the pad sent) and OUT (velocity after the curve) | Trigger settings → each pad's page | main app |
| **Custom kit screen**: your own drum layout, colours and pad lights | home screen | main app |
| **LOADING box**: shows loaded / total MB until the whole kit is in memory | while a kit loads | main app |
| **Kick Rim**: the kick jack's ring (K2H) can be used as its own pad | VOICE page (Note Chase) and TRIGGER page | main app |
| **Faster instrument changes**: when sample memory fills up, the kit stays loaded and only unused sounds are dropped | instrument editor, kit changes | main app |
| **PC link and live trigger data**: lets Strike Companion's Auto setup, Live pad view and Crosstalk check see every hit | while Strike Companion asks for it | main app (+ trigger for the live data) |
| **SPLIT**: an unlinked cable plays as two separate pads | e.g. a splash on the Tom 1 rim input | trigger |
| **Sensitivity past 99**: up to 127 for weak pads (shown in red) | each pad's trigger page | main app |
| **LIVE threshold**: one knob raises every piezo pad's threshold | pad trigger page, **F5** | main app |
| **AUTO pad calibration**: 5 guided steps per pad | pad trigger page, **F3** | main app + trigger |
| **BLEED**: a hit also plays other pads you choose | pad trigger page, **F4** | main app |
| **HEAD / RIM balance**: moves the line between head and rim notes | pad trigger page, **F2** (dual-zone pads) | main app + trigger |
| **Layer velocity curves**: a separate curve for layers A and B | VOICE → VEL page | main app |
| **Loading bar on the KITS list** | KITS list, top right | main app |
| **>INT**: copy an SD-card kit to the internal drive | KITS list, USER view, **F2** | main app |
| **Hi-hat stomp filter**: mutes the soft bow note a pedal chick can shake out | how the hi-hat plays | main app |
| **MOD 0.9.5 BETA** label | home screen, top right | main app |

You choose which features to build in. Each one can be left out.

**Tested on:** Alesis Strike Pro module, firmware v1.5 (the latest for all Strike modules).
**Strike Pro Special Edition (SE):** believed to use the same module and firmware, but **not confirmed**. If you try it on an SE, please report the result.
**Strike Kit / Strike MultiPad:** not supported.

---

## 2. What you need

- An Alesis Strike Pro module running firmware **v1.5**.
- A Windows PC with the official **Alesis Strike Firmware Updater** and the v1.5 update files:
  - `Strike updater app version 1.5.syx`
  - `Strike trigger firmware version 1.5.syx`
  (download from the Alesis Strike Pro product page; they come with the updater).
- A USB cable from the module to the PC.
- **Google Chrome** or **Microsoft Edge**. The "put into the updater folder" button needs a Chromium browser. Other browsers can use the **Download** buttons instead.
- `index.html` from this repository. Download it and double-click to open it in Chrome or Edge. It runs offline.

---

## 3. Set up the updater folder

Windows does not let a browser write into `Program Files`, so make a working copy of the updater:

1. Make a folder, for example `Documents\Strike Updater`.
2. Copy `Alesis Strike Firmware Updater.exe` and the two v1.5 `.syx` files into it.

Strike Companion will write the patched files into this folder with the exact names the updater expects. The first time, it also saves the untouched originals in a sub-folder called **`Original v1.5 files`**.

> Keep your own extra copy of the original v1.5 files somewhere safe as well.

---

## 4. Optional: design your kit screen

If you leave this step out, the **standard layout** is used. It has the same pieces in the same places as the stock kit screen.

Open **Tools → Kit Screen Creator**.

![Kit Screen Creator](images/creator.png)

- **Select** a piece by clicking it, or click its name in the list.
- **Move** it by dragging. Arrow keys move 1 pixel; Shift + arrow moves 5.
- **Resize** it with the mouse wheel over it, or type a size.
- **Add / remove / change type**: use the type list with **Add**, or the red **Remove**.
- **Colours**: drums have a shell and a head colour (**Use on all drums** copies them). Cymbals have a tone.
- **Background**: the built-in wood floor and mat (choose their colours) or **My picture** with a **Darken** slider.
- **Which pad lights which piece**: click a cable (e.g. Tom 1) under **Cable input** and choose which piece each of its inputs lights. Tick **Show the hit glows** to preview them. Up to 23 glows fit.
- **Photo mode**: with **My picture**, tick *My picture shows the kit* if your photo already shows a kit. Nothing is drawn over it; each piece becomes an outline that only places its hit glow. **Outlines** shows where every piece is.
- **Undo / Redo**: step back and forward through your changes (Ctrl+Z / Ctrl+Y).
- **Reset**: go back to the standard kit layout. **Presets…** offers other starting layouts, such as *Example: 7 cymbals, tom rims as cymbals*. Both can be undone.
- Click the **i** button for these tips at any time.

![Example preset with the hit glows shown](images/creator_example_lit.png)

Cable links for **SPLIT** are set on **Tools → Kit layout** (see [SPLIT](#split-two-pads-on-one-cable)) and are saved together with this layout.

When it looks right, click **Save for patching**. The patcher will then use this layout. **Save layout file…** keeps a copy on disk, so you can share it or load it later.

Keep pieces clear of the BPM box (top left), the MOD FW label (top right) and the soft keys along the bottom.

---

## 5. Build the firmware

Open **Tools → Firmware patcher**.

![Firmware patcher](images/patcher_top.png)

1. Read the warning and tick **I have read this and accept the risk**.
2. **1 · Updater folder**: click **Choose the updater folder…** and select the folder from step 3. Windows will ask to let the page edit files there; allow it. Both originals should show as found.
3. **2 · Choose features**: leave ticked what you want. The **HiHat page** knobs need the **Trigger chip update**, so unticking the trigger update also unticks the HiHat page. The trigger update can be used on its own; the HiHat page knobs can't.

   ![Choose features](images/patcher_features.png)

4. **3 · Build and download**: click **Build and put into the updater folder**.

   ![Build](images/patcher_build.png)

The patcher checks that your files are the genuine v1.5 files. It patches them and re-checks every checksum. It then writes the patched files and offers to open the folder. If anything does not match, nothing is written.

**No updater folder?** Open *No updater folder? Choose the files by hand*, pick the two original files, click **Build only** and then the two **Download** buttons. Put the downloaded files next to the updater with the exact original names. Remove any ` (1)` that the browser added.

---

## 6. Flash the module

1. Turn the module **off**.
2. Hold **RECORD** and turn the module **on**. It starts in update mode.
3. Connect USB to the PC.
4. In the updater folder, run **`Alesis Strike Firmware Updater.exe`** and follow its steps. It flashes both the main app and the trigger firmware.
5. **Do not touch the power or the cable until it says it has finished.**
6. Restart the module. You should see **MOD 0.9.5 BETA** at the top right of the home screen.

![Kit screen with the MOD 0.9.5 BETA label (simulator picture, Example: 7 cymbals layout)](images/module_kitscreen.png)

---

## 7. Going back to stock

1. In **Tools → Firmware patcher**, choose the same updater folder and click **Put the original files back**. Or copy the two files from `Original v1.5 files` back over the patched ones yourself.
2. Flash as in [step 6](#6-flash-the-module).

This has been tested: the module returns to the normal Alesis v1.5 firmware. Your kits and samples on the SD card and internal storage are not touched by either update.

---

## 8. Using the new features

### Hi-hat calibration (HiHat page)
![HiHat page with the OPEN / CLOSED knobs, RESET key and pedal meters (photo)](images/module_hihat.jpg)

Many Strike hi-hat pedals only use part of the sensor's range. The result is a hi-hat that jumps between open and closed, with little in between. The HiHat page now has **OPEN** and **CLOSED** knobs and a **CAL** meter, which shows the pedal position after calibration.

1. Go to the trigger settings and choose the **HiHat** page.
2. Release the pedal fully. Adjust **OPEN** until the CAL meter just reaches empty.
3. Press the pedal fully closed. Adjust **CLOSED** until the CAL meter just reaches full.
4. Move the pedal slowly. The CAL meter should now travel smoothly across its whole range. (Example from testing: OPEN 121, CLOSED 101.)
5. Press the module's **SAVE** button to keep the settings after power-off.

**RESET** (soft key F1) returns to factory auto-calibration. Press SAVE to keep that too.
The calibration is sent to the trigger chip automatically each time the module starts.
Tip: a pedal curve such as **LOG3** gives more half-open sound.

### Pad meters
Each pad's trigger page shows two meters with peak hold:
- **CAL**: how hard the pad was hit, before the velocity curve.
- **OUT**: the velocity actually sent after the curve.

Use them to set SENSITIVITY, THRESHOLD and CURVE by eye.

![Snare trigger page with the CAL and OUT meters (photo)](images/module_pad_meters.jpg)

### Custom kit screen
This is the layout you made in the Kit Screen Creator, or the standard layout. Pads light the pieces you chose.

### LOADING box
When you change kits, a box shows how much of the kit is in memory.

![LOADING box while the first part of every sample loads (red bar, illustration)](images/illus_loading_red.png)
![LOADING box once the kit is playable (blue bar, illustration)](images/illus_loading.png)

For a large kit on the SD card (around 200 MB), the box goes through these stages. The bar is **red** until the kit is playable, then **blue**:
1. **Preparing kit…** (red): the module opens every sample first. This takes roughly 25–30 s, and the count does not move yet.
2. **Loading initial samples…** (red): the start of every sample is read. Loud hits play first; soft hits may still sound like loud ones.
3. **Initial samples loaded… / Loading rest of samples…** (blue): every velocity layer now plays, including soft hits. The rest of each sound (the tails) keeps loading in the background for roughly 70–80 s more. The box closes when the whole kit is loaded.

Prefer the factory loading screen? Untick **LOADING box** in the patcher and rebuild; everything else stays the same.

Kits on the internal drive load a bit faster. The SD card speed (about 2 MB/s) is a hardware limit; a faster card does not help.

### Faster instrument changes (memory fix)
The module has 200 MB of sample memory. In the stock firmware every instrument you select (even while just browsing in the instrument editor) is added to memory and nothing is removed. With a big kit, memory fills up after a few changes, and the module then **wipes everything and reloads the whole kit** (up to 2 minutes for a large SD-card kit, with soft hits missing meanwhile).

With this feature the module instead drops only the sounds the kit no longer uses, moves the rest together, and loads just the new instrument. In testing on a 193 MB SD kit, an instrument change was playable again almost straight away (typically well under a second of work; you may hear a short mute while selecting). Switching between two big kits that share sounds is also quicker.

If the kit itself really is bigger than 200 MB, the module still shows "Kit is too large" as before.

### Loading bar on the KITS list
While a kit loads, the top right of the **KITS** list shows how many MB are left, loaded / total MB and a bar, so you can watch the kit load without going back to the home screen. (Selecting another kit starts a new load.) It needs the **LOADING box** option.

![KITS list with the loading bar (simulator picture)](images/module_kits_loadbar.png)

### >INT: copy an SD-card kit to the internal drive
Kits on the internal drive load a bit faster than kits on the SD card. **>INT** copies an SD-card kit there on the module itself:

1. Open the **KITS** list and press **USER** (the SD-card kits). Select the kit.
2. Press **>INT** (F2), then **YES**.
3. The screen shows which sound is being copied, MB copied and a bar. A large kit takes a few minutes. Don't switch off while it copies.
4. When it says **Done**, press **FINISH**.

![>INT key](images/module_int_key.png)
![Copying (simulator picture)](images/module_int_copy.png)
![Done (simulator picture)](images/module_int_done.png)

- The kit appears under the **SD KITS** category of the internal (**PRESET**) kits. Its sounds go to `Samples/SD` and `Instruments/SD` on the internal drive.
- Nothing on the SD card is changed. Sounds already on the internal drive (same name and size) are skipped, so if a copy stops, run it again to finish it.
- A Strike Pro's internal drive has roughly 2 GB free for copied kits: about 8–10 kits, depending on their size.
- Strike Companion can do the same over USB: **Copy to internal** in the Kit Editor.

### Kick Rim
The kick input's ring (**K2H**) can now be chosen as its own pad on the **VOICE** page (with Note Chase) and on the **TRIGGER** page, for a kick with a rim switch or a second trigger.

![Kick Rim trigger page (photo)](images/module_kick_rim.jpg)

### Trigger page keys: H/R, AUTO, BLEED, LIVE
Each pad's trigger page now has **AUTO** (F3), **BLEED** (F4) and **LIVE** (F5). Dual-zone pads also get **H/R** (F2). On the hi-hat page, **PEDAL** is now on F1 only.

![Pad trigger page with the AUTO, BLEED and LIVE keys and SPLIT shown for a split Tom 1 (simulator picture)](images/module_trigger_keys.png)

### Sensitivity past 99
For pads that can't reach full velocity, the **SENSITIVITY** knob goes on past 99 to 127 (extra gain, up to about 8×). Values over 99 show in red. Settings up to 99 work as before.

### LIVE threshold (F5)
Loud stage sound (bass amps, monitors) can shake pads enough to trigger them. **LIVE** raises the threshold of every piezo pad by the same number of steps, without changing each pad's own THRESHOLD. Switch inputs are not changed. **0 = off**; when LIVE is on, the LIVE text on the page turns red. It is one setting for all kits and is saved with the trigger settings.

![LIVE threshold page (simulator picture)](images/module_live.png)

### AUTO pad calibration (F3)
Select the pad on its trigger page and press **AUTO**. Follow the steps on screen:
1. **QUIET**: keep still while it measures the pad's noise.
2. **SOFT**: play about 10 soft ghost notes. The threshold goes just under your softest real hit.
3. **HARD**: play about 10 normal loud hits. Sensitivity comes from a middle hit, not the loudest. Uneven hits ask for a few more.
4. **XTALK**: hit every **other** pad on the kit. The pad's XTALK RECEIVE is set to block the pickups it measures.
5. **DONE**: the screen shows the old and new SENSITIVITY, THRESHOLD, RETRIGGER, SEND and RECEIVE.

AUTO won't be perfect: expect to tweak the values a little afterwards. If a pad feels wrong, run AUTO on it; it shows what it would change, so you can see if anything is way off. Press **UNDO** to put the old values back, or **SAVE** to keep them. Switch inputs keep their sensitivity and threshold. AUTO needs the **Trigger chip update** and **PC link** options.

![AUTO finished (simulator picture with example values)](images/module_auto.png)

### BLEED (F4)
On a real kit, a hard hit on one drum makes others ring (snare wires buzz when you hit a tom). **BLEED** adds that back on purpose: hits on the selected pad also play the pads you choose, at 0–100 % of the hit's velocity.
- The pad selected at the top (TRIG, or by hitting it with Note Chase) is the source.
- The cursor buttons pick a row, the dial sets the %.
- One set for all kits. Keep it with **SAVE → YES** (stored as `bleed.bin` on the internal drive).

![BLEED page: Tom 1 head also plays the snare at 45 % and the Tom 1 rim at 20 % (simulator picture)](images/module_bleed.png)

It isn't true mic bleed like a multi-miked drum VST (it plays the other pads' own sounds), but it adds some life to a dry kit. Remove unwanted crosstalk first (XTALK, or AUTO's XTALK step), then add the bleed you want here.

### HEAD / RIM balance (F2)
A dual-zone pad (snare, toms) sends the head and the rim on one cable, and the trigger chip decides which one you hit. On some pads hard head hits play the rim sound, or rim hits play the head sound. **H/R** moves that line for the selected pad:
- **Minus** = fewer false RIM notes (hard head hits stop playing the rim).
- **Plus** = fewer false HEAD notes (rim hits stop playing the head).
- **0 = stock.** The dial goes from −10 to +10.

Select the pad on its trigger page (head or rim, it is one setting for the pad) and press **H/R**. Play while you turn the knob, and use the smallest value that fixes the problem. Very high plus values can add a late second rim note after a hard head hit.

It is one setting per pad for all kits, and it saves by itself about a second after you stop turning the knob, or when you press BACK (file `hrbal.bin` on the internal drive). Sensitivity and threshold are not changed.

The key only shows on pads where the chip makes a head/rim choice: a **piezo** rim on a **linked** cable. A Switch rim, a SPLIT cable and single-zone pads have no H/R key. It needs the **Trigger chip update** option.

If your pads already play head and rim correctly, leave it at 0: you won't hear a difference.

![Snare trigger page with the H/R key (simulator picture)](images/module_trigger_keys_hr.png)

![HEAD / RIM balance page (simulator picture with an example value)](images/module_hr.png)

### SPLIT: two pads on one cable
A tom cable carries the head and the rim. Normally they are one pad: the louder zone wins. If you have plugged a separate pad into the rim input (for example a splash cymbal on the Tom 1 rim), **SPLIT** lets both play at the same time.
1. In Strike Companion, open **Tools → Kit layout** and click the chain in the **Link** column of that cable. A broken chain = two separate pads.
2. Open the **Kit Screen Creator**, click **Save for patching**, then build the firmware with **SPLIT** ticked.

On the module, the pad TRIGGER page shows **SPLIT** in orange above PIEZO / SWITCH (in the INPUT TYPE box) when you select either input of a split cable. It needs the **Pad trigger page meters** option too. No SPLIT means the cable is linked.

Bleed between the two pads is no longer locked out by the cable, so use XTALK or the threshold (Auto setup does this) if one triggers the other.

### Layer velocity curves
Each pad has two layers (A and B). Each layer can now have its own **VELOCITY CURVE** on the **VOICE → VEL** page, or in Strike Companion's Kit Editor (*Layer curve*). For example, give layer B an Exp curve so a "crack" sample only fades in on hard hits. Off = normal.

### Hi-hat stomp filter
Part of the **Pad meters** option. When you close the pedal hard, the bow sensor can shake and play a soft bow note. A soft bow note (velocity 15 or less) 60–120 ms after a pedal chick is now muted.

### Strike Companion: Kit layout and Auto setup
**Tools → Kit layout** shows every cable, its inputs, what they light on the kit screen, and all the module's trigger settings in one table. **Receive from module** (then SysEx Send on the module) or **Open .syx**, edit, then **Save .syx** or **Send to module**. **Test link** checks that the module runs MOD FW with PC link.

![Kit layout](images/companion_kit_layout.png)

**Auto setup** (same page) works out trigger settings for the whole kit: receive your current settings and save a backup, do a 20-second noise check, hit each pad when asked, then **Work out settings**. Untick anything you don't want and **Apply to module**. **Undo** puts your old settings back.

![Auto setup](images/companion_auto_setup.png)

The **Live pad view** shows every hit as you play, with threshold, noise and crosstalk marked, and can send knob changes straight to the module. The **Crosstalk check** lists which pad shakes which. Both need MOD FW with **PC link** and the **Trigger chip update**.

![Live pad view](images/companion_live_pads.png)

---

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| "Build and put into the updater folder" is greyed out | Tick the risk box and choose the updater folder first. Use Chrome or Edge. |
| It says a file is not the original v1.5 file | Use untouched files from Alesis. If the folder already holds patched files, click **Put the original files back** first. Or use the copies in `Original v1.5 files`. |
| The browser keeps asking for folder access | Allow it. Use a folder in Documents, not Program Files. |
| The updater does not see the module | Start the module holding **RECORD**, then connect USB. Try another USB port or cable. |
| Something behaves strangely after flashing | Go back to stock ([section 7](#7-going-back-to-stock)), then report it ([section 11](#11-reporting-problems)). |
| Hi-hat settings are gone after power-off | Press the module's **SAVE** button after changing them. |
| Auto setup, Live pad view or AUTO gets no answer | Build with **PC link** and the **Trigger chip update**, and connect MIDI. **Test link** on Tools → Kit layout should say *Link OK*. Don't run these while flashing. |
| A >INT copy stopped | Run it again on the same kit; sounds already copied are skipped. |
| The kit screen looks like the stock one | You built without saving a layout in the Creator. That is the standard layout. Make one and click **Save for patching**, then rebuild. |

---

## 10. Known limits

- Beta: only one hardware unit tested (Strike Pro, v1.5). Every feature has been tried on it, but not every combination.
- SD card kits still take as long to load as on stock firmware. The LOADING box only shows the progress; copy big kits to the internal drive with **>INT** for faster loading.
- Up to 23 hit glows on the kit screen.
- If you edit a copied kit and store it, the module saves it to the SD card (stock behaviour).

---

## 11. Reporting problems

Open an issue on this GitHub repository. Include:
- the MOD FW version (`0.9.5-beta`) and the Strike Companion version (shown at the top left, e.g. v1.59)
- which features you built in
- the md5 values shown after the build
- your module (Strike Pro / Strike Pro SE) and what happened

Do **not** attach the `.syx` firmware files to issues. They contain Alesis firmware. Each user builds their own from their own official files.
