# Word Game Sport Watch

SportWatch crossword game ("Word Wonders"): a title page, a game page that draws the crossword grid and a circular letter selector on a 454×454 `canvas`, and a win page with level progress. The player drags across letters to form words; found words light up in the grid, wrong words shake it. Two hints per level reveal a random hidden cell, and a shuffle button reorders the letters. Nine hard-coded levels; after the last one the win page offers a restart. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

> **Known issue:** the UI renders with the Canvas component. It runs as expected on the SportWatch emulator, but Canvas rendering does not work reliably on physical SportWatch devices (README note).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` (FA model) |
| Language | JavaScript with HML and CSS (lite JS framework); no `.ets` code |
| SDK | target 6.0.1(21), compatible 5.1.0(18) (`build-profile.json5`) |
| Modules | `@ohos.router` (`replaceUrl`), `canvas` with `CanvasRenderingContext2D` |
| Permissions | None declared |
| Tested on | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/app.js` | Holds the current level index in `getApp().data.level` |
| `entry/src/main/js/MainAbility/lib/level.js` | The nine levels: letters, grid rows (`_` = empty), answer start and end cells |
| `entry/src/main/js/MainAbility/lib/grid.js` | Grid cells, answer lookup, highlight and shake, hints |
| `entry/src/main/js/MainAbility/lib/controller.js` | Touch handling, radial letter layout, shuffle, hint count |
| `entry/src/main/js/MainAbility/lib/renderer.js` | All canvas drawing |
| `entry/src/main/js/MainAbility/common/settings/` | Colors, sizes, canvas geometry (`CanvasSettings` singleton) |
| `entry/src/main/js/MainAbility/pages/index/`, `game/`, `win/` | Title, game and win pages |

## How the game works

- `game.js` builds a `Renderer` and a `Controller` in `onShow`; touch start, move and end on the canvas feed `Controller`, which collects letters within `LETTER_CIRCLE_TOUCH_RADIUS` and checks the word on touch end.
- An answer's word is read from the grid cells between `begin` and `end`, so level data and answers must stay consistent.
- A level completes when every answer is found (`Grid.nFound`); hints only reveal letters and do not count as found words.
- Shuffle and hint buttons are `image` elements placed over the canvas at positions computed by the controller.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later and let it sync.
2. Play on the SportWatch emulator: [Previewer and Emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator). Physical devices: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
3. Signing: `signingConfigs` is empty; add a profile before building for a device.
4. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.

## Conventions

- Lite JS framework: no `@kit.*` or ArkUI components. Keep the Canvas known-issue note right below the README index note.
- Write "SportWatch" in this repo, not "Lite Wearable" or "Sport Watch". Keep `liteWearable` and `lite_wearable` identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
