# auto deco 2.1 — SPECIAL / "crash" edition (prank)

A **harmless-but-aggressive horror prank** for Geometry Dash (Geode 6.1.0, GD 2.2091).
For pranking a friend on their own device. **Never upload it anywhere.**

## What happens — EVERY time the game is opened

1. Screen goes black, menu music stops, buttons and keys stop working.
2. Randomly chosen horror sounds play (a different mix each launch — drone, whispers or
   heartbeat, then a rising tone). The original MP3 is not used.
3. One small line appears in the middle of the screen: `you shouldn't have opened this.`
4. One jumpscare (random image, colour split, white flash, loud stab, shaking).
5. **Geometry Dash crashes and closes.**

There is no "it was a prank" message and no in-game way to skip or stop it. It repeats on
**every single launch**.

## How to stop it / recover the device

The game will not open past the menu until the mod is removed. Two ways:

- **Delete the mod file** `mortis.auto-deco-x.geode` from the Geode `mods` folder
  (on Android: `Android/media/com.geode.launcher/.../geode/mods/`), **or**
- Launch GD in **Geode safe mode** (hold the mod-loader bypass during launch) and disable
  the mod. This is a built-in Geode feature; a mod cannot block it, so it is the guaranteed
  recovery path even without a PC.

## Safety

- Nothing is written anywhere: no save data, no settings, no saved values, no files.
- The crash is an immediate process kill (`std::abort`), so GD never runs its save code —
  **your save files stay exactly as they were.** Nothing on the device is changed.
- Remove the mod and nothing of it remains. While the mod is off it does nothing.
- **Flashing-lights warning:** the jumpscare uses bright white flashes and strobing. Do not
  use on anyone with epilepsy or sensitivity to flashing light.

To change the on-screen line, edit `TERROR_TEXT` at the top of `src/main.cpp`.

## Build

Push this folder to GitHub, open **Actions**, download the `auto-deco-2.1-special` artifact
from a successful run, and extract the `.geode`. Requires **Geode 6.1.0** on the device.
