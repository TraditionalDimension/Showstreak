# Showstreak · Player guide

[Русская инструкция](PLAYER_GUIDE_RU.md) · [Download Showstreak-BMM.zip](https://github.com/TraditionalDimension/Showstreak/releases/latest/download/Showstreak-BMM.zip) · [Compatibility](KNOWN_ISSUES.md) · [Changelog](../CHANGELOG.md)

Beat the final Boss Blind and the Showman offers you another run with a fresh deck. Spend Stars between runs, decide how much to risk and see how long you can keep your streak alive. A loss ends the series. You can return to the main menu and **Continue** later.

## Install on Windows

1. Close Balatro. Install [Lovely 0.9.0+](https://github.com/ethangreen-dev/lovely-injector) and [Steamodded 26.829.0+](https://docs.smods.dev/Installation/Installing%20Steamodded%20windows/). Showstreak was tested with Balatro **1.0.1o-FULL**.
2. Get **Showstreak-BMM.zip** from [Releases](https://github.com/TraditionalDimension/Showstreak/releases/latest). This ZIP contains the playable mod. The [Toolkit](TOOLKIT.md) is a separate download for authors.
3. Extract the `Showstreak` folder into `%AppData%\Balatro\Mods`. Check for `%AppData%\Balatro\Mods\Showstreak\main.lua`. If you see `Showstreak\Showstreak`, move the inner folder up one level.
4. Launch Balatro. On the sign above Profile, choose **To Show → New Series → Standard → Start Series**. You can drag the sign by its title.

If **New Series** is greyed out, this profile already has a series in progress. Choose **Continue** to pick up where you left off.

## Updating an existing series

Your current series keeps the rules, catalog and item effects it had when you started it. To play with all **150 built-in items** and **50 conditions** under the current rules, start a new series. You can use a different profile to keep your existing streak.

1. Save your run and return to the main menu. Under **Mods → Showstreak → Saves**, choose **Create backup**. Use the same tab to inspect or restore a backup.
2. Close Balatro. Keep a separate copy of these files and folders, where present, outside `Mods`. Paths start at `%AppData%\Balatro\`. Replace `<profile>` with your numbered profile folder.

   | Keep together | What it restores |
   | --- | --- |
   | `<profile>\showstreak-a.jkr`, `<profile>\showstreak-b.jkr` | Alternating copies of Showstreak progress |
   | `<profile>\showstreak-run.jkr` | The current run. The two progress files alone cannot recreate it. |
   | `config\Showstreak.jkr`, `config\Showstreak\presets\` | Shared preferences and personal presets |

3. Keep any personal JSON files from `Mods\Showstreak\presets\import\`. Replace only the installed `Mods\Showstreak` folder. Restart Balatro with the same required mods enabled.

If an older save needs conversion, review the prompt. **Update** creates and verifies a backup first. **Later** postpones the conversion and leaves that series on hold. To return to an older mod version, use a matching backup.

If Showstreak pauses a saved run, open **Show details**. Restore the listed content, restart the game and select **Continue**. See [missing mods and saved runs](KNOWN_ISSUES.md#my-series-needs-another-mod).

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

At the start of each Act, [one of four cards turns face up](media/polychrome.gif). Follow it through the shuffle or choose another card. A Joker gives one upgrade. A 2, 3 or 4 gives that many. Choose among legal standard effects, Polychrome chips and supported modded Stakes. Your draw survives reloading. Choices accumulate until you take an Intermission. The draw shrinks to fit the remaining options and stops when none are left.

Open **Stake** in the shop to see active effects, unlocks and rewards. Every full 200 points adds **1 Star** on a win, up to 5. If extra levels are locked, win with all seven standard effects active and check the point requirement for the chip you want. Unlocks earned here belong to the series.

## Prepare for the next run

In the [Showstreak shop](media/shop.png), check your deck, Stake and Win Ante. Use **Run Info** to inspect modifiers and starting resources. Once you accept a Bet, **Run Info → Bets** lists your commitments. Resolve pending choices, such as a new Act condition or Casting, then choose **Start Run**. Spend Stars here and dollars during the Balatro run.

| Item | How to use it |
| --- | --- |
| 28 Props | Store one, then use it before a run. **Front Row** costs 4 Stars and pays $2 each time you beat a Blind in one hand that run. |
| 42 Consumables | Save them for the right moment. You can **Keep** Double Applause at zero Stars and **Use** it after earning some. |
| 38 Vouchers | Activate on purchase. **Variety Show** replaces the first regular item you buy in each Showstreak shop with a different one at half price, rounded down. |
| 30 Bets | Accept up to two compatible Bets. **Spare Ticket** raises the limit to four for the next run if a third compatible Bet is available. |
| 12 packs | Pick the rewards shown. [Dressing Room](media/dressing-room.png) lets you take one Prop and one Consumable. Benefit Night accepts a Bet and stores its paired Prop. |

If your inventory is full, discard an item from inside a pack to free a slot. You get no refund. A blocked pick costs no choice. Browse all items and conditions under **Mods → Showstreak → Content catalog**.

### Can I use another copy?

A preparation lasts until you start the next run. Props and Consumables go into storage when you buy them. **Use** spends one copy when the game accepts the action. Hover over the card or focus it to check the limit. **Uses per preparation 1 / 1** means you have already used your allowance. Keep the spare copy for a later run.

| Item | What a second copy does |
| --- | --- |
| Lucky Glove | Each copy rolls separately. A miss spends the copy. Two successes give +2 hand size if your rules allow it. At the limit you keep the unused copy. |
| Quiet Entrance | You can bring in one Mime per preparation. **Private Audience** has a separate limit for Baron. Each needs a free Joker slot. |
| A Little Leniency | Reduce the Stake by one step, up to two steps per preparation. Ordinary Stakes stop at level 1. |
| A deck change | Choose a different deck first. The new choice replaces the current deck. |

**Using** an item and **triggering** its effect are separate. You can use **Front Row** once, then earn $2 on several Blinds. Reopening the shop, rerolling its offers and loading the save all preserve your use counts. An add-on may also require a resource to be above or below a specific value. By default, its tooltip shows the requirement.

Changed your mind? **Editing Scissors** can undo an eligible fixed-effect Prop and put it back in storage. A Lucky Glove roll is final.

### Reroll or change decks?

- **Reroll** replaces both regular items. The Voucher and packs stay. With **New Poster**, rerolling also restocks both pack slots, even sold ones. **Ticket Check** reveals and locks in the contents of the packs on display until they are replaced.
- **Change** picks a new deck. With **Doorman**, each paid change takes 1 Star off one random item, Voucher or pack that still costs Stars. A free change, including one with **Travel Pass**, gives no discount. Replacement offers start at their own price.
- **Discount Pass** cuts prices by 1 Star in the current shop, including **Reroll** and **Change**. Prices stop at zero.

### Masks

Buy **Jury Clerk** to open [Masks](media/masks.png) next to **Your Items**. Finish any pending choices first. **Tonight** lists temporary conditions for this run. Removing one costs 3 Stars. **Until intermission** lists longer effects. Removing one costs 11–15 Stars. Select a row to preview the change and the Stars you will have left, then choose **Remove**.

Starting with the next preparation, up to two temporary Masks can appear if you enabled them. The Clerk only removes Showstreak conditions. Bets and Stake effects keep their own rules.

### Track Bets and effects during a run

Open **Run Info → Showstreak**. **Bets** shows progress and the projected Star payout for winning the run. **Effects** lists active modifiers, eight per page. If you have no Bets, the tab opens on Effects.

[![Run Info after buying a Booster Pack. Two Bets failed and On Budget shows 4 dollars spent out of 8.](media/run-info.png)](media/run-info.png)

In this example a $4 Booster Pack in the first shop breaks both **Window Shopping** and **Unwrapped**. **On Budget** still allows another $4 in that shop, including paid rerolls. Spending starts at zero in the next shop. The two missed bonuses stay at zero. **No Repeats** tracks hand types separately each round.

### Why did I miss a Bet bonus?

[Check the condition](media/bets.png) and win the whole run. **Original Cast** asks you to keep your first two Jokers until victory. **Last Cent** checks for a balance of $0–$3 *before* the final payout. Hover over a missed Bet on the victory screen to see its target and the result. Older saves may lack these details.

Some Bets grant resources instead of Stars. The **On victory** total also includes your base reward and Voucher bonuses. **Double Ticket** pays another 2 Stars once for meeting at least two conditional Bets. With **Room Service**, accept at least two Bets and win them all to lower the next run’s Stake and Win Ante by one.

## What carries over?

- **Intermission** can appear after three completed Acts. Accept to restart at Act 1 with your starting Stars, clearing held items, vouchers, preparations and accumulated conditions. Your streak, Casting unlocks and profile progress survive. Decline to keep going with your current setup.
- **Showlection** records the Jokers you still own and cards left in your deck at each victory eligible for Dark Stars. You can discover variants before the Act ends. **Mod collection** is optional and off by default.
- **Dark Stars** stay on your profile after defeat. You can spend them in the **Dark Star Exchange** for the Showman’s US national debt challenge. Winning runs also contribute final cash after Cash Out multiplied by total spending, with each figure rounded up.

## Settings and help

Choose from 15 languages in Balatro. In **Mods → Showstreak → Config**, adjust dialogue, voice, effects and motion separately. Under **Interface**, enable **Tooltips and ? icons** to restore missing help icons.

The **Item use limits** switch under **Interface** is on by default. Turn it off to hide the extra lines about limits, separate rolls for each copy and resource requirements in the catalog and item tooltips. Item descriptions, gameplay and the API stay the same. You can toggle **Action previews** separately.

Under **Rules**, use **Edit a Copy → Save Copy** to make a preset for future series. **Open Folder** shows where to put preset JSON files. Select **Refresh** after copying them.

To uninstall, close Balatro and remove only `Mods\Showstreak`. Your profile files stay in place. If a series cannot resume, check its required mods before restoring a backup. For [bug reports](https://github.com/TraditionalDimension/Showstreak/issues), include versions, other mods, steps to reproduce and relevant error text from `Mods\lovely\log`.

[Showstreak](../README.md) · [Credits](../CREDITS.md) · [License](../LICENSE)
