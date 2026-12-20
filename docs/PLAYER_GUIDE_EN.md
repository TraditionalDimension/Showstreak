# Showstreak 1.6.1 · Player guide

[Русская инструкция](PLAYER_GUIDE_RU.md) · [Download Showstreak-BMM.zip](https://github.com/TraditionalDimension/Showstreak/releases/latest/download/Showstreak-BMM.zip) · [Compatibility](KNOWN_ISSUES.md) · [Changelog](../CHANGELOG.md)

Beat the final Boss Blind and the Showman offers you another run with a fresh deck. Spend Stars between runs, decide how much to risk and see how long you can keep your streak alive. A loss ends the series. You can return to the main menu and **Continue** later.

## Install on Windows

1. Close Balatro. Install [Lovely 0.9.0+](https://github.com/ethangreen-dev/lovely-injector) and [Steamodded 26.829.0+](https://docs.smods.dev/Installation/Installing%20Steamodded%20windows/). Showstreak was tested with Balatro **1.0.1o-FULL**.
2. Get **Showstreak-BMM.zip** from [Releases](https://github.com/TraditionalDimension/Showstreak/releases/latest). The source archives contain documentation. The [Toolkit](TOOLKIT.md) is for mod authors.
3. Extract the `Showstreak` folder into `%AppData%\Balatro\Mods`. Check for `%AppData%\Balatro\Mods\Showstreak\main.lua`. If you see `Showstreak\Showstreak`, move the inner folder up one level.
4. Launch Balatro. On the sign above Profile, choose **To Show → New Series → Standard → Start Series**. You can drag the sign by its title.

If **New Series** is greyed out, this profile already has a series in progress. Choose **Continue** to pick up where you left off.

## Updating an existing series

**Coming from 1.5.2 or 1.6.0?** Installing 1.6.1 alone needs no extra confirmation. Your current series keeps its rules, catalog and item effects. A new series starts with all **150 built-in items**.

1. Save your run and return to the main menu. Under **Mods → Showstreak → Saves**, choose **Create backup**. Use the same tab to inspect or restore a backup.
2. Close Balatro. Keep a separate copy of these files and folders, where present, outside `Mods`. Paths start at `%AppData%\Balatro\`. Replace `<profile>` with your numbered profile folder.

   | Keep together | What it restores |
   | --- | --- |
   | `<profile>\showstreak-a.jkr`, `<profile>\showstreak-b.jkr` | Alternating copies of Showstreak progress |
   | `<profile>\showstreak-run.jkr` | The current run. The two progress files alone cannot recreate it. |
   | `config\Showstreak.jkr`, `config\Showstreak\presets\` | Shared preferences and personal presets |

3. Keep any personal JSON files from `Mods\Showstreak\presets\import\`. Replace only the installed `Mods\Showstreak` folder. Restart Balatro with the same required mods enabled.

If an older save needs conversion, review the prompt. **Update** creates and verifies a backup first. **Later** postpones the conversion and leaves that series on hold. To return to an older mod version, use a matching backup.

Want new items in your current series? Between runs, open **Shop → Run Info → Series Rules → Add new content**. Review available additions and any change to Dark Star eligibility before confirming. Future offers can change. Current offers and previous effects stay as saved.

## Pick your rules

The standard presets start with **3 Stars**. Three wins complete an Act. The table shows the starting victory target and the reward for an eligible completed Act.

| Preset | Blind score requirement | Win Ante | Dark Stars per Act |
| --- | ---: | ---: | ---: |
| Easy | ×0.5 | 8 | 1 |
| Standard | ×1 | 8 | 2 |
| Hard | ×1.25 | 10 | 3 |

- **Casting** offers up to seven Jokers before each run. Pick three, or fewer when the roster runs low. Those Jokers can now appear throughout your series. You still have to find them.
- **Customize** lets you change decks, starting resources and limits. Starting resources apply before deck and Stake effects. Limits constrain Showstreak effects. Check Dark Star eligibility before starting, especially with custom rules or optional starting choices such as Sleeves and Partners.
- A compatible **Bunco** installation offers six presets with an eleven-Stake ladder. See [compatibility](KNOWN_ISSUES.md) for supported combinations.

### Playing with Polychrome Stake

With [Polychrome Stake](https://github.com/survovoaneend/Polychrome-Stake) active, pick a Polychrome preset or enable the integration in **Customize**. Keep the mod enabled to resume that series.

Draw a face-down card each Act. A Joker gives one upgrade, a 2, 3 or 4 gives that many. Choose among legal standard effects, Polychrome chips and supported modded Stakes. Your draw survives reloading. Choices accumulate until you take an Intermission. The draw shrinks to fit the remaining options and stops when none are left.

Open **Stake** in the shop to see active effects, unlocks and rewards. Every full 200 points adds **1 Star** on a win, up to 5. If extra levels are locked, win with all seven standard effects active and check the point requirement for the chip you want. Unlocks earned here belong to the series.

## Prepare for the next run

In the [Showstreak shop](media/shop.png), check your deck, Stake and Win Ante. Use **Run Info** to inspect modifiers and starting resources. Resolve pending choices, such as a new Act condition or Casting, then choose **Start Run**. Spend Stars here and dollars during the Balatro run.

| Item | How to use it |
| --- | --- |
| 28 Props | Store one, then use it before a run. **Front Row** costs 4 Stars and pays $2 each time you beat a Blind in one hand that run. |
| 42 Tricks | Save them for the right moment. You can **Keep** Double Applause at zero Stars and **Use** it after earning some. |
| 38 Vouchers | Activate on purchase. **Variety Show** replaces the first regular item you buy in each Showstreak shop with a different one at half price, rounded down. |
| 30 Bets | Accept up to two compatible Bets for the next run. |
| 12 packs | Pick the rewards shown. [Dressing Room](media/dressing-room.png) lets you take one Prop and one Consumable. Benefit Night accepts a Bet and stores its paired Prop. |

A full inventory? Discard an item from inside the pack to free a slot. Discarding gives no refund. A blocked pick costs no choice. **Reroll** changes the two regular offers and leaves packs and the voucher in place. Browse all items under **Mods → Showstreak → Content catalog**.

### Why did I miss a Bet bonus?

[Read each Bet](media/bets.png) before accepting. **Original Cast** asks you to keep your first two Jokers until victory. **Last Cent** checks for a balance between zero and $3 *before* the final payout. Conditional bonuses require winning the whole run.

On the victory screen, hover or focus a missed Bet to see the target, what happened and the lost bonus. Older saves may lack the details. The run still counts as a win. With **Double Ticket**, meeting two conditional Bets earns another 2 Stars.

## What carries over?

- **Intermission** can appear after three completed Acts. Accept to restart at Act 1 with your starting Stars, clearing held items, vouchers, preparations and accumulated conditions. Your streak, Casting unlocks and profile progress survive. Decline to keep going with your current setup.
- **Showlection** records the Jokers you still own and cards left in your deck at each victory eligible for Dark Stars. You can discover variants before the Act ends. **Mod collection** is optional and off by default.
- **Dark Stars** stay on your profile after defeat. You can spend them in the **Dark Star Exchange** for the Showman’s US national debt challenge. Winning runs also contribute final cash after Cash Out multiplied by total spending, with each figure rounded up.

## Settings and help

Use Balatro’s language selector for the 15 supported locales. In **Mods → Showstreak → Config**, adjust dialogue, voice, effects and motion separately. If help icons are missing, enable **Tooltips and ? icons**. Under **Rules**, use **Edit a Copy → Save Copy** to make a preset for future series. **Open Folder** shows where to put preset JSON files. Select **Refresh** after copying them.

To uninstall, close Balatro and remove only `Mods\Showstreak`. Your profile files stay in place. If a series cannot resume, check its required mods before restoring a backup. For [bug reports](https://github.com/TraditionalDimension/Showstreak/issues), include versions, other mods, steps to reproduce and relevant error text from `Mods\lovely\log`.

[Showstreak](../README.md) · [Credits](../CREDITS.md) · [License](../LICENSE)
