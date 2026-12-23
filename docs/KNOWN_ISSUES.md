# Showstreak · Compatibility and troubleshooting

[Download the mod](https://github.com/TraditionalDimension/Showstreak/releases/latest/download/Showstreak-BMM.zip) · [Player guide](PLAYER_GUIDE_EN.md) · [Русская инструкция](PLAYER_GUIDE_RU.md) · [По-русски](#по-русски) · [Changelog](../CHANGELOG.md) · [Report a bug](https://github.com/TraditionalDimension/Showstreak/issues)

| | Lovely | Steamodded |
| --- | --- | --- |
| Minimum declared by the mod | 0.9.0 | 26.829.0 |
| Tested on Windows with Balatro 1.0.1o-FULL | 0.10.0 | 26.1002.0 |

The release checks covered the shop, Bet results, save upgrades, all 15 languages and selected interactions with Polychrome Stake 1.0.0. Other operating systems, controllers and mod combinations have had less coverage.

## Troubleshooting

### The sign above Profile is missing

Close the game and check for a single installed copy at `%AppData%\Balatro\Mods\Showstreak\main.lua`. Remove any extra folder level. Reinstall from **Showstreak-BMM.zip** in the [latest release](https://github.com/TraditionalDimension/Showstreak/releases/latest) and confirm both loaders are active. See [installation steps](PLAYER_GUIDE_EN.md#install-on-windows).

### Where are the new items?

An existing series keeps its saved catalog and effects. A new series uses the current **150 items** and **50 conditions**. You can start one in a different profile while keeping your existing streak. To keep playing the current one, open **Series Rules → Add new content** between runs and review the compatible additions. They can change future offers. An item that already belongs to your series keeps its saved definition.

### Do I need to convert my save?

A save already using profile format 8 normally opens without conversion. An older save that needs conversion prompts you to review the update. Showstreak verifies a backup before writing. Choosing **Later** leaves the save untouched and postpones continuation.

Close Balatro before copying `showstreak-a.jkr`, `showstreak-b.jkr` and `showstreak-run.jkr` together from your profile. Keep settings and personal presets too. Store backups outside `Mods`. For recovery, open **Mods → Showstreak → Saves**. To roll back to an older mod version, use its matching backup.

### Why is Use unavailable?

Hover over the item in storage. If the counter is missing, check **Config → Interface → Item use limits**. Hiding the counter leaves the limit in effect. The first number under **Uses per preparation** counts uses already spent. At **1 / 1**, save the spare for the next preparation. Rerolling the shop does not reset the counter. **Lucky Glove** can be used again while hand size can still increase. Each attempt spends one copy, even on a miss. If the game refuses the action, the copy stays in storage. [Check repeat uses and limits](PLAYER_GUIDE_EN.md#can-i-use-another-copy).

If a starting addition does not declare its starting Jokers, Showstreak may block **Blue Skittles** or **Red Brain**. Try a start without the addition. **Quiet Entrance** and **Private Audience** also require room for the Joker they grant.

### Why did the price stay the same?

**Doorman** requires a paid deck change with **Change**. It discounts one randomly chosen offer that still costs Stars. Look at the message below the shop to find the item. Free deck changes and **Reroll** do not trigger it. Replacing an offer clears its discount.

### Where is the Masks button?

Buy **Jury Clerk** in the Showstreak shop. Complete pending selections and close any open pack. If a Mask costs more than your balance, the panel shows how many Stars you still need. The second temporary Mask can first appear in the following preparation, and only if temporary conditions are enabled.

### Why did I miss a Bet bonus?

Open **Run Info → Showstreak → Bets** during the run. **Met** means the objective is complete. You still need to win the run. A single purchase can break more than one Bet. The current spending counter resets in each new shop, but a failed Bet stays failed. Hover over a missed Bet on the victory screen to see what happened. An older save may lack the details needed to explain a miss. Only one Bet can set the boss schedule, including **On a Needle**. A boss ban or conflicting schedule can make a Bet unavailable.

### My series needs another mod

On **Series paused**, choose **Show details**. Use the provider, saved key and location to find the missing object. A card supplied by a different mod can have the same key. Restore the original provider, check that it loads, restart Balatro and choose **Continue**. If the panel is still open, use **Check again**. A missing cosmetic mod alone does not block a run. Older checkpoints may lack provider details.

If the panel says **Cannot read this run**, keep the untouched files and check [your backups](PLAYER_GUIDE_EN.md#updating-an-existing-series) before restoring anything.

Keep the mods used by that series installed and enabled. A [Polychrome Stake](https://github.com/survovoaneend/Polychrome-Stake) series needs the integration to resume. Ordinary series work without it. With Polychrome active, the Act draw skips automatically when there are no legal upgrades left.


### Why did the debt total stay the same?

The debt target uses a dated figure. The game can reuse a cached or bundled value when a refresh fails. If a mod represents money as an approximation, Showstreak skips any contribution it cannot count exactly. Normal run rewards still apply. A custom purchase can also go uncounted if its mod never reports the payment.

## Authoring tools

**Lore is still in development.** The player screen has no story catalog yet. You can preview a story in the separate [Lore Workshop](TOOLKIT.md) with LÖVE 11.5. Back up the full project folder to keep checkpoints and editing data. The exported `.sstory` contains the playable data only.

## Reporting a problem

Open a [GitHub issue](https://github.com/TraditionalDimension/Showstreak/issues) with your platform, game and loader versions, enabled mods, steps, and what happened. For a Bet, include its name and a screenshot of the result. For a save problem, keep an untouched copy and mention the version that started the series. Remove private information from any logs you share.

## По-русски

Нужны Lovely 0.9.0+ и Steamodded 26.829.0+. Проверки проходили в Windows с Balatro 1.0.1o-FULL, Lovely 0.10.0 и Steamodded 26.1002.0. Для других систем, физических геймпадов и сочетаний модов проверок меньше.

### Установка и сохранения

- **Нет вывески над профилем.** Установите [Showstreak-BMM.zip из последнего релиза](https://github.com/TraditionalDimension/Showstreak/releases/latest/download/Showstreak-BMM.zip). Проверьте, что в `Mods` лежит одна копия мода, а путь к точке входа выглядит как `%AppData%\Balatro\Mods\Showstreak\main.lua`. [Инструкция по установке](PLAYER_GUIDE_RU.md#установка-на-windows).
- **В магазине нет новых предметов.** Серия хранит свой каталог. Между забегами откройте «О забеге» → «Правила серии» → «Добавить новый контент» и изучите доступные дополнения. Предметы из прежнего каталога сохраняют записанные эффекты. Опробовать все 150 предметов и 50 усложнений по новым правилам можно в новой серии на другом профиле.
- **Игра предлагает обновить сохранение.** Файлы профиля в формате 8 обычно открываются без преобразования. Для более раннего формата игра сначала создаст и проверит резервную копию. Нажав «Позже», вы отложите обновление и продолжение серии.
- **Нужно восстановить серию.** Закройте игру и скопируйте вместе `showstreak-a.jkr`, `showstreak-b.jkr` и `showstreak-run.jkr` из папки профиля. Сохраните настройки и личные наборы правил. Для восстановления откройте вкладку «Сохранения» в Showstreak. Для отката нужна резервная копия соответствующей версии. [Пути к файлам](PLAYER_GUIDE_RU.md#как-обновиться-и-сохранить-серию).
- **Серия на паузе.** Нажмите «Подробнее». Проверьте, какой мод предоставил объект, его ключ и где он используется. Верните исходный мод, убедитесь, что он загружается, перезапустите игру и нажмите «Продолжить». Если окно осталось открытым, нажмите «Проверить снова». Старые сохранения могут не содержать названия мода. При сообщении «Забег не удалось прочитать» сохраните исходные файлы и проверьте резервные копии.

### Магазин и забег

- **Нельзя применить вторую копию.** Если счётчик пропал, проверьте «Настройки» → «Интерфейс» → «Лимиты применения». Лимит действует и при скрытом счётчике. В строке «Применения за подготовку» первое число показывает, сколько раз вы уже использовали карту. При 1 / 1 отложите копию до следующей подготовки. Переброс товаров не сбрасывает счётчик. У «Счастливой перчатки» каждая попытка расходует копию, даже при неудаче. Если размер руки уже максимальный, карта останется в запасе. [Как работают повторные применения](PLAYER_GUIDE_RU.md#можно-ли-применить-ещё-одну-копию).
- **Недоступен стартовый джокер.** Для Мима и Барона нужны свободные слоты. Если дополнение не сообщает состав стартовых джокеров, «Синий Скитлс» или «Красный Мозг» могут быть недоступны. Попробуйте старт без дополнения.
- **«Швейцар» не снизил цену.** Нужна платная смена колоды кнопкой «Сменить». Сообщение под магазином укажет, какой товар подешевел. Бесплатная смена и «Обновить» не дают скидку. При замене товара его скидка пропадает.
- **Недоступны «Маски».** Купите ваучер «Секретарь жюри», завершите обязательные выборы и закройте набор. Если не хватает звёзд на снятие маски, внизу показана недостающая сумма. Вторая временная маска может появиться со следующей подготовки, если такие усложнения включены.
- **Не пришёл бонус за пари.** Во время забега выберите Showstreak → «Пари» в сведениях о забеге. После выполнения условия нужно ещё выиграть забег. Одна покупка может нарушить несколько условий. При входе в следующий магазин счётчик трат обнуляется. Уже проигранные пари не восстанавливаются. В итогах победы наведите курсор на карточку, чтобы увидеть причину. В старых сохранениях этих сведений может не быть.
- **Нет выбора карты Polychrome Stake.** Оставьте интеграцию включённой для продолжения такой серии. Если доступные повышения закончились, игра пропустит выбор карты в начале акта.
- **Вклад в погашение долга не учтён.** Если сумму из другого мода нельзя определить точно, вклад пропускается. Обычные награды сохраняются.
- **В разделе лора нет историй.** Раздел в разработке. Для предпросмотра служит отдельный [редактор в Toolkit](TOOLKIT.md).

В [сообщении об ошибке](https://github.com/TraditionalDimension/Showstreak/issues) укажите систему, версии игры, загрузчиков и модов, шаги для повторения и текст ошибки. Для пари приложите снимок результата. Перед отправкой удалите из логов личные сведения.
