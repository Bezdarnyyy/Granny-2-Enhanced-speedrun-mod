# G2E Speedrun Mod

A speedrun mod for **Granny 2 Enhanced** (v1.2.6), built on [MelonLoader](https://melonloader.xyz/).

Made by **bezdarnyyy**. Crosshair and keyboard/mouse overlay settings are
modeled after the Granny: Legacy speedrun mod by TL12 Mods (t300), including
the original Physical and Outline overlay artwork.

## Features

### Shop, skins and coins

- The shop is unlocked automatically, no regedit editing needed.
- All 32 capsule skins are unlocked.
- Coins are topped up to 9999 and cannot be reset by the game.
  `Insert` adds another 1000 coins.

### Crosshair

- Shapes: **Game, Cross, Gap, GapDot, X, Ring, Dot, Off**
- Colors: White, Cyan, Green, Purple, Orange, Red, Pink, Yellow, Blue, Rainbow
- Sizes: Small, Normal, Large, Extra large
- **Dynamic** crosshair (Gap and GapDot only)
- **Sync E button size**: the interaction prompt scales with the crosshair
- The native crosshair is hidden under the custom one, and the custom
  crosshair hides while the E prompt, the settings menu or the wake-up
  cutscene is on screen

### Keyboard and mouse overlay

- Variants: **Off, Minimal, Compact, Full, Physical, Outline**
- Physical and Outline use the original t300 artwork
- Accent color, size (50-150%) and opacity of the whole overlay
- Mouse is always shown together with the keyboard: buttons, wheel,
  scroll direction, side buttons and mouse movement dot

### Run

- **Auto skip wake-up animation**: the game skips the bed cutscene by
  itself. The skip key is faked inside the game only, nothing is pressed
  in other applications
- **Restart key**: rebindable, `F5` by default
- RTA/IGT timer with day, deaths, attempts, seed and personal bests

### Random presets

Things the game randomizes with no preset support can be fixed to a
spawn point instead of pure random:

- **Meat**: 8 spawn points (Kitchen left, Kitchen right top, Long cabinet, ...)
- **Grenades**: 4 grenade boxes (Street, ...)
- **Grandpa painting**: top, middle and bottom pieces, 3 spots each
  (Dinner table, Living room, Toilet, Street, By security room, ...)
- **NumberPad**: 7 positions

Presets are applied at the start of the run. `Random` keeps the game's
own behavior.

### Glitches

Like in Granny: Legacy, the game's main menu gets a **Glitches** toggle
in the Unlocked section. With it on, items can be thrown through walls
and grids: the drop-distance protection is removed and the drop point
is pushed forward, the same way the developer implemented it in Legacy.

## Installation

### Installer (recommended)

1. Download `G2E-Setup-v1.0.exe` from the releases page.
2. Run it, select your Granny 2 Enhanced folder and press **Install**.
3. Launch the game.

The installer contains MelonLoader and the mod, nothing else is needed.

### Manual

1. Install [MelonLoader](https://melonloader.xyz/) for Granny 2 Enhanced.
2. Put `G2ESpeedrun.dll` into the game's `Mods` folder.
3. Launch the game.

## Hotkeys

| Key | Action |
| --- | --- |
| `F2` | Mod settings menu |
| `F5` | Restart run (rebindable in settings) |
| `F8` | Unlock shop, skins and coins |
| `Insert` | +1000 coins |

## Settings

Press `F2` in game. The menu has four sections: **Crosshair**,
**Keys and Mouse**, **Run** and **Random Presets**. Everything is saved
automatically to `UserData/MelonPreferences.cfg`.

## Notes

- The mod is made for speedrunning and practice. Runs with fixed random
  presets or Glitches enabled are not comparable to vanilla runs.
- Granny 2 Enhanced is a fan game; this mod is not affiliated with its
  developer.
