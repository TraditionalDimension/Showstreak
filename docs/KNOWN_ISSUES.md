# Showstreak 1.6.1 · compatibility and troubleshooting

[Player guide](PLAYER_GUIDE_EN.md) · [Русская инструкция](PLAYER_GUIDE_RU.md) · [По-русски](#по-русски) · [Changelog](../CHANGELOG.md) · [Report a bug](https://github.com/TraditionalDimension/Showstreak/issues)

| | Lovely | Steamodded |
| --- | --- | --- |
| Minimum declared by the mod | 0.9.0 | 26.829.0 |
| Tested on Windows with Balatro 1.0.1o-FULL | 0.10.0 | 26.1002.0 |

The release checks covered the shop, Bet results, save upgrades, all 15 languages and selected interactions with Polychrome Stake 1.0.0. Other operating systems, controllers and mod combinations have had less coverage.

## Player-facing limitations

### Where are the new items?

An existing series keeps its saved catalog and effects. For all **150 items**, start a new series. To keep playing the current one, open **Series Rules → Add new content** between runs and review the compatible additions. They can change future offers. An item that already belongs to your series keeps its saved definition.

### Do I need to convert my save?

Updating from 1.5.2 or 1.6.0 normally needs no confirmation. Save format 8 is unchanged. An older save that needs conversion prompts you to review the update. Showstreak verifies a backup before writing. Choosing **Later** leaves the save untouched and postpones continuation.

Close Balatro before copying `showstreak-a.jkr`, `showstreak-b.jkr` and `showstreak-run.jkr` together from your profile. Keep settings and personal presets too. Store backups outside `Mods`. For recovery, open **Mods → Showstreak → Saves**. To roll back to an older mod version, use its matching backup.

### Why did I miss a Bet bonus?

Win the run and meet the Bet’s condition. Hover over a missed Bet on the victory screen to see what happened. An older save may lack the details needed to explain a miss. Only one Bet can set the boss schedule, including **On a Needle**. A boss ban or conflicting schedule can make a Bet unavailable.

### My series needs another mod

Keep the mods used by that series installed and enabled. A [Polychrome Stake](https://github.com/survovoaneend/Polychrome-Stake) series needs the integration to resume. Ordinary series work without it. With Polychrome active, the Act draw skips automatically when there are no legal upgrades left.

If a starting addition does not declare its starting Jokers, Showstreak may block **Blue Skittles** or **Red Brain**. You can choose to play without the starting addition.

### Why did the debt total stay the same?

The debt target uses a dated figure. The game can reuse a cached or bundled value when a refresh fails. If a mod represents money as an approximation, Showstreak skips any contribution it cannot count exactly. Normal run rewards still apply. A custom purchase can also go uncounted if its mod never reports the payment.

## Authoring tools

**Lore is still in development.** The player screen has no story catalog yet. You can preview a story in the separate [Lore Workshop](TOOLKIT.md) with LÖVE 11.5. Back up the full project folder to keep checkpoints and editing data. The exported `.sstory` contains the playable data only.

## Reporting a problem

Open a [GitHub issue](https://github.com/TraditionalDimension/Showstreak/issues) with your platform, game and loader versions, enabled mods, steps, and what happened. For a Bet, include its name and a screenshot of the result. For a save problem, keep an untouched copy and mention the version that started the series. Remove private information from any logs you share.

## По-русски

Для 1.6.1 нужны Lovely 0.9.0+ и Steamodded 26.829.0+. Сборку проверяли на Windows с Balatro 1.0.1o-FULL, Lovely 0.10.0 и Steamodded 26.1002.0.

- **В магазине нет новых предметов.** Серия хранит свой каталог. Между забегами откройте «Правила серии» → «Добавить новый контент» и посмотрите, что можно добавить. Для полного набора из 150 предметов начните новую серию.
- **Игра предлагает обновить сохранение.** После 1.5.2 и 1.6.0 это обычно не требуется. Если старому сохранению нужно преобразование, мод сначала проверит резервную копию. Нажав «Позже», вы отложите и обновление, и продолжение серии.
- **Нужно восстановить серию.** Закройте игру и скопируйте вместе `showstreak-a.jkr`, `showstreak-b.jkr` и `showstreak-run.jkr` из папки профиля. Сохраните настройки и свои наборы правил отдельно. Для восстановления откройте вкладку «Сохранения» в Showstreak. Для возврата к старой версии понадобится её копия сохранения.
- **Не пришёл бонус за пари.** Для выплаты нужно выполнить условие и победить в забеге. Наведите курсор на проваленное пари в итогах победы. В старом сохранении может не хватать данных о причине.
- **Не удаётся продолжить серию.** Проверьте, что нужные ей моды включены. Серия с Polychrome Stake требует эту интеграцию. Если доступные повышения закончились, игра пропускает выбор карты в начале акта.
- **Вклад в погашение долга не учтён.** Мод пропускает вклад, если сумму из другого мода нельзя определить точно. Обычные награды сохраняются.
- **В разделе лора нет историй.** Раздел ещё в разработке. Для предпросмотра служит отдельный [редактор в Toolkit](TOOLKIT.md).

При [сообщении об ошибке](https://github.com/TraditionalDimension/Showstreak/issues) укажите версии игры, загрузчиков и модов, шаги для повторения и текст ошибки. Пути к сохранениям есть в [инструкции](PLAYER_GUIDE_RU.md).
