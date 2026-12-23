# Showstreak Toolkit

[Download Toolkit](https://github.com/TraditionalDimension/Showstreak/releases/latest/download/Showstreak-Toolkit.zip) · [Latest release](https://github.com/TraditionalDimension/Showstreak/releases/latest) · [Documentation](README.md) · [По-русски](#по-русски)

Want to give a player an extra hand, write a line for the Showman or change a Bet illustration? Extract the Toolkit **outside** `Mods` and pick the tool you need. To play, follow the [player guide](PLAYER_GUIDE_EN.md).

## First integration

1. Install Showstreak in a separate test setup. Copy just `MinimalExamples/ShowstreakPropRecipe` into its `Mods` folder alongside `Showstreak`.
2. Restart Balatro, start a fresh series and look for **Spare Hand** in the catalog. Once it appears in the shop, buy it and use it. Check for an extra hand each round of your next run.
3. Open the example’s `main.lua` and compare its registration with the [English guide](MODDING_GUIDE_EN.md). Use [ShowstreakExample](examples/integration/README.md) when you want to see several features working together.

Showstreak uses **API contract 1, revision 1.3.1**. Profile schema 8 and story schema 2 have separate version numbers. See the [API reference](API.md), [current features](API_162.md) and [collection policy](SHOWLECTION_API.md).

## Examples

The Toolkit contains twelve small mods. Pick one folder from `MinimalExamples/` for a test. Each folder has its own manifest and entry point.

| Start with | Folder name after `Showstreak` |
| --- | --- |
| [Repeat use, conditions and opening vouchers](examples/ShowstreakOpeningBonus/README.md) | `OpeningBonus` |
| Prop, Bet or condition | `PropRecipe`, `ContractRecipe`, `MaskRecipe` |
| Stake by key or several resources at once | `StakeRecipe`, `BundleRecipe` |
| Native effects or a custom effect with an older saved version | `NativeResources`, `VersionedEffect` |
| Starting Joker, boss challenge or weighted pack | `PreparationRecipe`, `BossProgram`, `DeclaredPack` |
| Deck adapter, ban or action policy | `AdaptersPolicies` |

## Checks

The `lsp/` folder contains LuaLS annotations and `current_api.json` with 34 provider methods and eleven definition schemas. Keep the metadata in your editor workspace. Check the capabilities your mod uses at initialization.

Run these commands **from the extracted Toolkit root**. Replace paths with your own. Use Python 3.8+ and a compatible LuaJIT or Lua 5.1 shared library of the same architecture. Run only trusted code.

```text
python docs/examples/integration/verify_provider.py --provider MinimalExamples/ShowstreakPropRecipe --showstreak PATH_TO_SHOWSTREAK --lua-library PATH_TO_LUA_LIBRARY
python docs/examples/integration/verify_integration.py --showstreak PATH_TO_SHOWSTREAK --lua-library PATH_TO_LUA_LIBRARY
python docs/examples/integration/verify_toolkit.py --showstreak PATH_TO_SHOWSTREAK --lua-library PATH_TO_LUA_LIBRARY
```

The first checks the provider you select. The second checks the combined sample and both tutorials. The third checks all examples, schemas and annotations. These scripts use simulated game objects. Test the actual shop, controller input, save and resume in Balatro before releasing.

## Bets Atlas

Open `BetsAtlas/index.html` locally and drop in `Bets.pdn`. The included 24-layer template supplies 15 illustrations. Keep `figures.js` beside `atlas.js` for the other 15. A 39-layer template uses your own layers 20–34, including any deliberately empty centers.

Swap illustrations to keep each Bet’s difficulty and coordinates intact. Save both PNG sizes and the CSV map before closing the page. For your own items, use the [asset layout](ASSET_LAYOUT.md) and [item fields](API.md#4-items-fields).

## Lore Workshop

Open `LoreEditor/dist/ShowstreakLoreEditor.love` with [LÖVE 11.5](https://love2d.org/). Select **Example**, preview the story, then choose **Validate story** and **Export .sstory**. Keep your editable project for groups and undo history. The editor runs independently of Balatro. The in-game reader requires a development setup with `Showstreak.lore_development = true`.

## По-русски

[Скачать Toolkit](https://github.com/TraditionalDimension/Showstreak/releases/latest/download/Showstreak-Toolkit.zip) · [Руководство моддера](MODDING_GUIDE_RU.md) · [Пример интеграции](examples/integration/README.md#по-русски) · [Руководство игрока](PLAYER_GUIDE_RU.md)

Распакуйте Toolkit **за пределами** `Mods`. Для первой проверки скопируйте папку `MinimalExamples/ShowstreakPropRecipe` в `Mods` отдельной тестовой установки рядом с `Showstreak`. Перезапустите игру, начните новую серию и найдите «Запасную руку» в каталоге. Когда предмет появится в магазине, купите его и примените. В следующем забеге проверьте, что дополнительная рука есть в каждом раунде.

- **Дополнения.** В `MinimalExamples/` собраны 12 отдельных примеров. В папке `ShowstreakExample/` несколько механик работают вместе. В [справочнике](API.md) описан контракт API 1, ревизия 1.3.1. [Примеры работы с лимитами и условиями](API_162_RU.md) объясняют изменения для авторов.
- **Проверки.** [Три команды выше](#checks) запускаются из корня распакованного Toolkit. Подставьте пути к установленному моду и совместимой библиотеке LuaJIT или Lua 5.1 той же разрядности, что и Python 3.8+. Запускайте только доверенный код. Магазин, управление и продолжение забега проверьте отдельно в игре.
- **Атлас пари.** Откройте `BetsAtlas/index.html` и загрузите `Bets.pdn`. Для шаблона из 24 слоёв оставьте рядом файл `figures.js`. Если хотите заменить все рисунки, используйте шаблон из 39 слоёв по инструкции `BetsAtlas/README_RU.md`. Сохраните обе версии PNG и таблицу CSV.
- **Редактор историй.** Откройте `LoreEditor/dist/ShowstreakLoreEditor.love` через LÖVE 11.5. Проекты можно создавать и проверять без игры. Храните исходный проект вместе с экспортом `.sstory`. Для чтения в игре нужен режим разработки лора. Подробнее в `LoreEditor/README_RU.md`.

[License](../LICENSE) · [Credits](../CREDITS.md)
