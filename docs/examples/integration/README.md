# ShowstreakExample

[Toolkit 1.6.1](../../TOOLKIT.md) · [English guide](../../MODDING_GUIDE_EN.md) · [Русское руководство](../../MODDING_GUIDE_RU.md) · [API](../../API.md) · [По-русски](#по-русски)

The combined example gives a new series a Rehearsal Deck, an optional Opening Ticket and a set of shop items. Try a run with the deck, then compare your starting cash with the resource declaration in `main.lua`.

**Tested host** 1.6.1 · **API** 1, revision 1.3.1 · **Example** 1.3.3 · **Minimum dependency** Showstreak 1.4.0

## Install a local copy

Use an isolated test setup with Showstreak installed. This example changes the available catalog and bans Credit Card in the series.

1. Extract the [Toolkit](../../TOOLKIT.md) outside `Mods`. Copy its `ShowstreakExample` folder into `Mods` next to `Showstreak`.
2. If you prefer the files here, create the same folder and save [the manifest](ShowstreakExample.json.example) as `ShowstreakExample.json` and [the source](main.lua.example) as `main.lua`. Use this **instead of** the Toolkit copy.
3. Restart Balatro and create a new test series. Look for the example in the content catalog. Shop offers depend on the seed.
4. Turn on **Opening Ticket** in Custom rules to see five choices and None. Pick one, start the run, save and resume. The award should appear once.

```text
Mods/
  Showstreak/
    Showstreak.json
    main.lua
  ShowstreakExample/
    ShowstreakExample.json
    main.lua
```

## What to look for

| Feature | Expected behavior |
| --- | --- |
| Rehearsal Deck | Starts with an extra $2. At default settings that means $6. |
| Spare Hand | Buying it puts it in inventory. Using it gives one extra hand each round of the next run. |
| Hands Off | Avoid manual discards against The Hook and win the entire run for four Stars. |
| Entrance Ticket | Prepare a Joker slot, $2 and one Blueprint together. |
| Authored Case | Choose two of three offers from a declared pool. |
| Lucky Tip | The seeded preview matches the starting cash. A saved run keeps its award on resume. |

The [SDK checks](../../TOOLKIT.md#checks) run the combined example in both load orders and compare the results with console logs on and off. Check the actual game separately.

Keep the example installed for any test series that depends on it. The current Opening Ticket contract uses version 2. A saved series requiring version 1 needs the original provider. Keep your own work in a separate mod with its own ID and follow the [license](../../../LICENSE).

## По-русски

Пример добавляет Репетиционную колоду, Стартовый билет и предметы для магазина. В серии также действует запрет на «Кредитную карту». Используйте отдельную тестовую установку с Showstreak.

1. Скопируйте готовую папку `ShowstreakExample` из [Toolkit](../../TOOLKIT.md#по-русски) в `Mods` рядом с `Showstreak`. Если берёте [манифест](ShowstreakExample.json.example) и [код](main.lua.example) с этой страницы, удалите суффикс `.example` у обоих файлов. Нужна только одна копия дополнения.
2. Перезапустите игру и начните новую серию. Найдите предметы в каталоге. Состав первого магазина зависит от сида.
3. Включите «Стартовый билет» в собственных правилах. Выберите один из пяти билетов, начните забег, сохранитесь и продолжите. Бонус должен начислиться один раз.
4. У Репетиционной колоды должно быть на $2 больше стартовых денег. «Запасная рука» попадает в инвентарь при покупке и даёт дополнительную руку в каждом раунде следующего забега после применения.

Версия самого примера 1.3.3. В манифесте указана минимальная зависимость Showstreak 1.4.0. Проверки проведены с Showstreak 1.6.1. Для старой серии со «Стартовым билетом» версии 1 потребуется исходная версия дополнения. Оставьте пример установленным, пока используете тестовую серию.

[Проверка дополнения](../../TOOLKIT.md#checks) · [Условия использования](../../../LICENSE)
