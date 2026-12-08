# Neon Genesis Evangelion 2 — English Translation (PS2)

A complete English fan-translation of **Shin Seiki Evangelion 2 — Evangelions**
(PlayStation 2, SLPS-252.99, Japan-only).

This has only been tested on emulators not real hardware (softmod, hardmod, etc.).
I believe it works for most things but some dialogue causes freezes or crashes.
Try at your own peril, write to the Issue threads if you encounter a crash.

I used the original anime's script as well as the EoE movie's script to base my translation.
I manually edited each UI element that was in Japanese to translate it to English
while keeping the same style.
It took me a couple months, I hope you enjoy it :)

I haven't fully beat the game myself, I've gotten around 10 hours in.
If you encounter something untranslated, an error, or something else,
please [open a report](https://github.com/basilrum/eva2_ps2_eng_translation/issues/new?template=report.yml) with a detailed description and a
screenshot :)

Distributed as an xdelta patch: it contains only the difference from the
original disc, so you supply your own copy of the game. No copyrighted data is
distributed here.

---

## How to install

**You need:**
1. **Your own copy of the game** — an ISO of *Shin Seiki Evangelion 2 —
   Evangelions* (Japan, SLPS-25299).
2. **The patch** — `nge2_english.xdelta` from the
   [Releases page](https://github.com/basilrum/eva2_ps2_eng_translation/releases/latest).
3. **[Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases)** —
   a free click-and-go patcher for Windows, Mac and Linux.

**Steps:**
1. Open Delta Patcher.
2. **Original file:** pick your Japanese ISO.
3. **XDelta patch:** pick `nge2_english.xdelta`.
4. Click **Apply patch** and wait — it's a big file.
5. Open the patched ISO in **PCSX2**. No settings changes needed. Done!

### Check your source disc first

If you get a **black screen or freeze at boot**, your ISO is probably a
different dump. The patch only works on this exact one:

```
md5  cbe94757814172a7f210ca167154db0a
     Shin Seiki Evangelion 2 - Evangelions (Japan).iso
     3,105,521,664 bytes
```

The patched ISO should be `de86078fff0e757de8bab35799d7983a`
(3,162,275,840 bytes). Both are in [`patch/CHECKSUMS.txt`](patch/CHECKSUMS.txt).

<details>
<summary>Prefer Terminal?</summary>

**Linux / macOS**
```sh
xdelta3 -d -s "Shin Seiki Evangelion 2 - Evangelions (Japan).iso" \
           patch/nge2_english.xdelta \
           "NGE2 English.iso"
```

**Windows**
```
xdelta3.exe -d -s "Shin Seiki Evangelion 2 - Evangelions (Japan).iso" patch\nge2_english.xdelta "NGE2 English.iso"
```
</details>

---

## What is translated

* **All dialogue** — 10,754 pages across 451 scripts, every event and battle.
* **Every menu and HUD** — options, shop, save/load, status, map, battle
  displays, mission reports, the pilot and unit panels.
* All 11 A.T. Field tutorial screens.
* 103 episode subtitle cards.
* Item, unit and pilot names, and the equipment descriptions.
* The Kaworu dialogue choices in the Terminal Dogma battle.
* The free-time conversation menus and replies.
* System messages: controller check, memory card, save warnings.
* **The developer debug menus**, in the executable and in every overlay —
  555 menu labels plus 82 console/log strings, including the cut-scene tables
  and the battle prompt bar. These are not reachable in normal play; they are
  translated for completeness.

Every menu is fully navigable in English.

---

## Report a problem

If something is still in Japanese, does not fit its box, reads badly, or the
game misbehaves, please [open a report](https://github.com/basilrum/eva2_ps2_eng_translation/issues/new?template=report.yml).

The form asks for a screenshot — drag the image straight into the box, and in
PCSX2 <kbd>F8</kbd> takes one. Say roughly where in the game you were; that is
usually enough to find the exact string.

---

## Credits and licence

The reverse-engineering groundwork for the **PSP** version of this game
(`Neon Genesis Evangelion 2: Another Cases`) was done by an earlier
public-domain project, which is where the `.EVS` script format was first
worked out. This is the **PlayStation 2** translation, built on top of that
research.

The tooling that produced the patch -- extraction, texture and dialogue
editing, disc rebuild -- is not published here; this repository is the patch
itself.

Released to the public domain, no restrictions — the same terms as the upstream
project.

This is an unofficial fan project. Neon Genesis Evangelion is the property of
its respective rights holders; no game data is distributed here.
