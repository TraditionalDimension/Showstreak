# Showlection API · Showstreak 1.6.1

[API reference](API.md) · [Collection metadata](API_140.md) · [Joker stickers](API_141.md#reachable-joker-stickers)

## Collection policy

`Showstreak.get_collection_info()` reports `modifier_policy='vanilla_only'`, `winning_stakes=false`, the storage version, known entity adapters and original counts: 8,340 playing forms + 4,085 Joker forms = 12,425.

The optional Mods section adds registered Joker identities and playing-card fronts, including new suits and exact rank keys. Only original editions, enhancements, seals and compatible Eternal / Perishable / Rental states participate. Original Legendary restrictions, mutually exclusive Eternal/Perishable and the exclusion of Negative playing cards remain intact. Stone Cards share one base identity.

Mod editions, enhancements, seals, stickers and categorical or numeric properties are ignored in collection descriptions. They do not add goals or change the source of an otherwise original entity. Capture leaves the live card untouched. Cosmetic replacement of an original definition does not itself create a new identity.

Tracking is opt-in: `preferences.collection_modded` defaults to false. Disabled catalogues enumerate only the fixed original manifest and skip new mod entities during capture. Neither mode invokes custom-axis capture, compatibility, preview or sticker-application callbacks.

## Persistence

The run marker, campaign, seed, victory and frozen Dark Star eligibility must agree. Retained Jokers and playing cards are recorded in the same verified A/B transaction as the victory and currency. Failed writes cannot grant partial discoveries; duplicate delivery cannot award the same victory twice.

New entries contain the normalized card identity, first/last run IDs and win count. Winning stakes are not captured, stored in new entries, filtered or displayed. Gameplay stakes and Dark Star admission remain separate APIs.

Storage version 1 remains readable. Old descriptions and optional stake metadata remain in raw records. `showlection.collection_data(store)` provides a read-only projection, removing excluded modifiers and merging identical identities. Historical observations do not multiply completion requirements. A later normalized capture of an already represented old form is not a new discovery. Missing resources retain an archived entity with a neutral preview; old mixed modifier-provider tables are not used to guess an absent entity's owner.

## Legacy declarations

`register_collection_axis` remains callable for integration load compatibility. Validation and registration timing remain, but declarations do not affect the current collection and their callbacks are not invoked. `api.capabilities.collection_axes` is 0; `get_collection_info().axes` is empty. A successful legacy declaration does not create goals or filters.

## Previews and adapters

Previews use a neutral constructor and inherited Steamodded visual definitions. Gameplay initialization, add_to_deck and modifier-application callbacks are bypassed. Declarative sizes and exact-version fixed tooltip defaults are reproduced. The current blind is not applied. Cleanup does not renumber the real deck or clear used_jokers. Both native win-badge fields are suppressed, including the lazily populated sticker_run.

Native sprite/draw/tooltip callbacks remain provider code and are not sandboxed. Specific versions require testing; arbitrary combinations are not certified.

Pantomime Mrs France 2/3 remain entity identities. Bunco's suits and Jokers remain entities, while Cassette sides, links and Bunco modifiers collapse. UnStable 1.2c adds 75 Jokers and 52 fronts; Magic Trick Card has one identity. New ranks are not excluded merely because runtime in_pool flags are false.

Collection declarations do not grant Dark Star admission. The candidate_v2 and audited bunco_v1 profiles remain independent of this modifier policy.

CardSleeves 1.9.4 previews suppress the active native sleeve only during synchronous disposable-card construction, restoring it on nested calls and errors. Native Checkered/Abandoned transformations cannot alter the preview or consume their RNG. Real cards retain their original callbacks. Sleeve-enabled campaigns do not receive candidate_v2 admission. New frozen catalogs record host and per-key provider versions; paired native saves must match the selected sleeve before any native constructor runs. Historical archives remain structurally readable without providers; legacy campaigns without a version proof are not assigned invented provenance. Cosmetic and unlock settings are not frozen gameplay semantics.

Starter offer lists and readiness checks use `start_content_preview(kind, key, campaign, {metadata_only=true})` to avoid allocating unused native tooltip objects. Description previews retain their main body and release unused title/info objects. Call `dispose_start_preview(view)` when discarding an unmounted description; objects already attached to live UI remain owned by that UI.

## 1.4.1 reachable sticker declarations

A modded Joker centre may declare an optional plain array:

```lua
SMODS.Joker {
    key = 'guest',
    rarity = 4,
    eternal_compat = true,
    perishable_compat = true,
    sstreak_collection_stickers = {
        'none', 'rental', 'eternal', 'eternal+rental'
    },
    -- Other ordinary Joker fields belong here.
}
```

The provider asserts that these combinations can actually be obtained and retained in eligible ordinary runs. `none` denotes no in-run sticker. The six possible strings are `none`, `rental`, `eternal`, `eternal+rental`, `perishable` and `perishable+rental`. Use canonical order within a combined string.

Declare one to six unique strings. Compatibility flags remain binding: `eternal_compat=false`, `perishable_compat=false` and `rental_compat=false` prohibit their respective states. Eternal plus Perishable and custom sticker axes are unsupported. A malformed declaration uses a conservative no-sticker catalogue and is recorded in `Showstreak.showlection.sticker_policy_errors[centre_key]` for author diagnostics.

The original 150 Jokers always use their fixed audited catalogue. A foreign Legendary without a declaration retains the conservative no-sticker policy. Other undeclared foreign Jokers retain compatibility-based combinations. Register metadata during loading; later registry changes need the existing collection invalidation path.

Saved forms outside the current catalogue remain browseable and do not create missing goals. Browsing and declarations never rewrite raw discovery records. `get_collection_info()` additionally reports `mod_joker_sticker_field='sstreak_collection_stickers'` and `archived_forms='preserved'`. Modifier vocabulary remains `vanilla_only`; winning-stake badges remain excluded.
