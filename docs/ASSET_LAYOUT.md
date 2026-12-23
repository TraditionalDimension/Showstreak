# Showstreak · artwork and sound

[Item atlases](#item-atlases) · [Showman atlas](#showman-atlas) · [Voice](#voice-and-feedback-sounds) · [Toolkit](TOOLKIT.md) · [Credits](../CREDITS.md)

Paths below start in the installed `Showstreak/` folder unless marked **Toolkit**. The [release page](https://github.com/TraditionalDimension/Showstreak/releases/latest) has both downloads.

## Item atlases

Showstreak composes four additional sheets in memory for the 120 built-in items outside the Bets category. See `scripts/visuals/series_art.lua`. The 30 Bets retain their own artwork. Level numbers stay in item titles. No tier plaques or miniature decks are drawn on the cards. The source coordinates below still describe the files on disk. External definitions keep their own `art` or `atlas` and `pos`. A provider can reuse a native image without changing the original center.

Five sheets cover **115 of the 150 built-in items**, including all 30 Bets. The remaining 35 items use their `art` keys to find cards in the installed game. Find the sheets under `assets/1x/items/` and `assets/2x/items/`.

| Sheet | Grid | Occupied cells | 1× pixels | 2× pixels |
| --- | --- | --- | --- | --- |
| `props.png` | 4 × 4 | 16 | 284 × 380 | 568 × 760 |
| `consumables.png` | 6 × 6 | 33 | 426 × 570 | 852 × 1140 |
| `vouchers.png` | 7 × 4 | 28 | 497 × 380 | 994 × 760 |
| `bets.png` | 5 × 6 | 30 | 355 × 570 | 710 × 1140 |
| `packs.png` | 4 × 2 | 8 | 284 × 190 | 568 × 380 |

Look up an item ID in `scripts/visuals/item_atlases.lua`. Coordinates start at `(0, 0)` in the upper left and stay the same at both scales. Each cell is **71 × 95** pixels at 1× or **142 × 190** at 2×. Keep transparent margins inside the cell. For example, `second_rehearsal` at `(2, 0)` starts at pixel `(142, 0)` at 1× and `(284, 0)` at 2×.

`scripts/visuals/item_sprites.lua` registers each sheet under `sstreak_items_` followed by the filename without `.png`. Shop order can change independently of this map. For your own mod, register the artwork through the [public API](API.md).

### Bets Atlas

Open **Toolkit** → `BetsAtlas/index.html` and load `Bets.pdn`. Keep `figures.js` and `mapping.csv` with the editor. The 24-layer template supplies the first 15 illustrations and `figures.js` supplies the other 15. An expanded 39-layer template takes priority, including any blank drawings in layers `Слой 20` through `Слой 34`.

Swapping two illustrations preserves the Bet IDs, coordinates and difficulty colors. The dagger and hand carry their painted backgrounds with them. The BET lettering stays on top. Save the CSV to keep your edits, then export both PNG sizes.

## Showman atlas

`assets/1x/emotions.png` and `assets/2x/emotions.png` share the key `sstreak_faces`. The **8 × 11** grid uses the same cell sizes as the cards. The full images measure **568 × 1045** and **1136 × 2090** pixels. Frame numbers start at zero and run left to right, then down.

| Frames | Contents |
| --- | --- |
| 0–4 | Neutral face, blink and gaze |
| 5–31 | Original expressions and variants, including `smirking` at 29 |
| 56–61 | Affectionate, with two directions and speaking poses |
| 62–64 | Laughing and speaking poses |
| 65–70 | Six expressions composed when the texture loads |
| 80–85 | Startled, asleep, eager grin, teasing, tense and moved |

The PNGs contain **47 drawings** each. Leave gaps intact. `scripts/showman/poses_v161.lua` copies the neutral face and samples other drawings to fill six cells in memory. Painting directly over those cells in the PNG will have no visible effect after loading.

| Frame | Expression ID | Detail |
| --- | --- | --- |
| 65 | `eye_roll` | Upward glance |
| 66 | `monocle` | Lens and chain |
| 67 | `skull` | Skull with the Showman’s moustache |
| 68 | `dizzy` | Crossed eyes |
| 69 | `speechless` | Wide eyes and no visible mouth |
| 70 | `side_smirk` | One raised corner of the mouth |

The original `smirking` and its alias `smug` still use frame 29. The animation map in `scripts/showman/animation.lua` pairs speaking poses with `joyful`, `affectionate` and `laughing`. Other expressions keep their drawings during speech.

## Voice and feedback sounds

`scripts/showman/audio.lua` reads `voice1.ogg`, `voice2.ogg`, `voice4.ogg`, `voice5.ogg`, `voice7.ogg`, `voice9.ogg` and `voice10.ogg` from Balatro’s installed `resources/sounds/`. It processes the clips in memory and falls back to native voices if preparation fails.

Showstreak registers `assets/sounds/purchase.wav` and `assets/sounds/ready.wav`. For the game sounds used by individual shop actions, see `scripts/visuals/shop_audio.lua`. The Showman’s voice and action sounds have separate controls.

## Currency, sign and interface atlases

| File under `assets/1x/` | Cell size | Atlas key |
| --- | --- | --- |
| `star.png` | 24 × 24 | `sstreak_star` |
| `dark-star.png` | 24 × 24 | `sstreak_dark_star` |
| `sign.png` | 192 × 44 | `sstreak_sign` |
| `lamp-state-0.png` through `lamp-state-2.png` | 9 × 9 | `sstreak_lamp_0` through `sstreak_lamp_2` |
| `icon.png` | 34 × 34 | `sstreak_modicon` |

Double both dimensions in `assets/2x/`. After a full restart, check both texture scales in the game. Pay attention to the edge of each card and the alignment of the Showman’s eyes and mouth.

## Lore typography and author tools

Comic rendering uses `assets/lore/DejaVuSans.ttf` with its notice at `assets/lore/LICENSE-DejaVu.txt`. The separate [Lore Workshop](TOOLKIT.md) also uses DejaVu Sans Bold.
