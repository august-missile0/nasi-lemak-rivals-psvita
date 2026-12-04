# Nasi Lemak Rivals — PS Vita edition

A Malaysian night-market card game for the PS Vita. Collect ingredients, cook packs of Nasi Lemak, keep the flies off your stall and beat up to three AI rival hawkers to the target score.

**Version 0.1.0** · Title ID `NASI00024` · 960×544 · homebrew (HENkaku / Enso)

## Install

1. Download `NasiLemakRivals.vpk` from the [Releases](../../releases) page.
2. Copy it to your Vita and install it with VitaShell.
3. Saves, settings and player slots are kept in `ux0:data/NasiLemakRivals/`. On first start the game moves any data from the old `ux0:data/NasiLemakCardGame/` folder there automatically.

## Features

- **Two rule sets:** **Rivals** (special ingredients, 7 extra action cards, a recipe menu worth 1–3 points, market events, target 6) and **Classic** (the original rules, target 5).
- **Game modes:** Quick game, Tournament, Boss battle, Night Market Survival, Cooking Championship and Challenge Mode (six challenges).
- **AI rivals** with five personalities (Mak Cik Pro, Pak Cik Strategist, Si Licik, Uncle Lucky, Sambal Queen), three difficulty levels and three bosses.
- **Market events:** Lunch Rush, Ingredient Shortage, Night Market Festival, Supplier Promotion and Recipe of the Day.
- **Progression:** XP and levels, coins, card packs with Rare / Epic / Legendary designs, a customisable stall, badges and daily challenges.
- **Three player slots** on one Vita, each with its own progress and saved match.
- **Save and resume** any time from the START menu (START also pauses).
- **Character voices:** each rival babbles in their own voice, or plays recorded lines if you add them (see [Voices](#voices)).
- **Full Vita controls** plus touch: drag cards to play, cook or trade.

The complete rules are in the game under **How to play**.

### Recipes (Rivals mode)

| Recipe | Ingredients | Points |
|---|---|---|
| Classic Nasi Lemak | All 5 basics, or Mak Cik's shortcut: any 3 different basics + Mak Cik Nasi Lemak card | 1 |
| Ayam Special | 5 basics + Ayam Goreng | 2 |
| Rendang Special | 5 basics + Rendang (rare) | 2 |
| Sambal Special | 5 basics + Special Sambal | 2 |
| Nasi Lemak Royale | Rice + Egg + Peanuts + Rendang + Ayam Goreng + Special Sambal | 3 |

Some market events add +1 to a pack. Mak Cik's shortcut always scores 1 and never gets a bonus. The Android version calls the Rivals rule set "2.0".

## Controls

| Button | Action |
|---|---|
| D-pad / left stick | Move the cursor (cards, buttons, menus) |
| ✕ | Select / view a card (○ if you choose it in Controls or the console uses ○ to confirm) |
| ○ | Back / cancel |
| △ | Cook |
| □ | Quick use: play the focused card straight away |
| L | Trade: opens with the best rival; L/R switches rival |
| R | End turn; during rival turns, tap to speed up or hold to fast-forward |
| START | Pause menu: resume, save / load, restart, rules, recipe book, settings, controls, quit |
| SELECT | Match log; L/R switches to Stats and Discards |
| Right stick | Scroll long screens |
| Touch | Tap anything; drag a card up to play it, onto your stall to cook, or an ingredient onto a rival to trade; tap the discard pile to see it |

✕/○ and L/R can be swapped in **Controls**.

## Voices

Settings → Sound → **Character voices**: *Voices* (recordings, otherwise babble), *Babble* or *Off*.

Recorded clips are optional. `voice/voice_script.csv` lists every line with its file name. Clips are OGG Vorbis or WAV (mono, 22–48 kHz), placed in `voice/<character>/`:

- `voice/<character>/<event>_<n>`: the character's own lines, e.g. `voice/makcik/turn_1.ogg`
- `voice/<character>/gen_<event>_<n>`: a shared market line in that character's voice
- `voice/common/gen_<event>_<n>`: fallback for shared lines

Characters: `makcik`, `strat`, `licik`, `lucky`, `queen`, `datuk`, `wok`, `legenda`.

The game looks in `ux0:data/NasiLemakRivals/voice/` first (copy clips there with VitaShell, no rebuild needed), then in `voice/` inside the VPK (clips in the project's `voice/` folder are packed by the build). Settings shows how many characters have recordings, and **Test voice** says whether it played a recording.

**Placeholder voices:** on a Windows PC with internet, put `voice/make_voices.py`, `voice/voice_script.csv` and `voice/Make voices.bat` in one folder and double-click the .bat. It makes every clip with free Microsoft Edge voices. These are for testing only; use licensed voices or recorded actors for a public release. Generated audio is ignored by git (see `.gitignore`).

## Building from source

### Requirements

- [VitaSDK](https://vitasdk.org/) (set `VITASDK`, default `/usr/local/vitasdk`) with SDL2 for Vita
- Python 3, Node.js, git
- For the PC test build: gcc and SDL2 development files

### Steps

```sh
tools/getdeps.sh      # fetch QuickJS-ng v0.14.0 and stb into third_party/
tools/vitabuild.sh    # build build/NasiLemakRivals.vpk
tools/pcbuild.sh      # optional: Linux test build at build/pc/nasi (run from build/stage)
```

`QUICKJS_DIR` and `STB_DIR` override the library locations.

### Project layout

| Path | What it is |
|---|---|
| `src/main.c` | Native host: SDL2 (GXM renderer), QuickJS-ng, stb_truetype / stb_image / stb_vorbis, a small synth and voice-clip mixer, Vita controls and touch, save files |
| `js/*.js` | The game. `tools/buildjs.py` joins them into `game.js`; `@@L(a,b)@@` markers include lines verbatim from the original game in `tools/original.html` |
| `assets/out/` | Packed sprite atlases and fonts used by the game |
| `assets/raw/` | Source art rendered from the original game |
| `assets/livearea/` | Vita home-screen icon and LiveArea art |
| `tools/` | Build, staging, asset and voice tools |
| `voice/` | Voice script, placeholder-voice maker, optional clips |
| `tests/autotest/` | Scripted input tests for the PC build |

### Asset tools

- `tools/extract.py` renders every card, portrait and effect from the original HTML in headless Chrome; `tools/pack.py` packs them into atlases.
- `tools/brand.py` redraws the logo, app icon and LiveArea art (then run `tools/pack.py`).
- `node tools/voicelist.js` regenerates `voice/voice_script.csv` from the game's line tables.

### Testing on PC

Run the PC build from `build/stage`. Copy a test from `tests/autotest/` into `build/stage/save/` and run it by name, e.g. `NL_AUTO=t1 ../pc/nasi` (needs a display; `xvfb-run` works headless). `NL_SIM=<games>` runs an AI-only balance simulation (`NL_MODE`, `NL_DIFF` optional). Some older game-mode tests (t25, t32, t40–t43, t46) predate the player-select start screen and need updating.

## Third-party components

| Component | License |
|---|---|
| [QuickJS-ng](https://github.com/quickjs-ng/quickjs) | MIT |
| [stb](https://github.com/nothings/stb) (stb_truetype, stb_image, stb_vorbis) | Public domain / MIT |
| [SDL2](https://www.libsdl.org/) | zlib |
| [Lato](https://www.latofonts.com/) font | SIL Open Font License 1.1 |
