# How to Build Scroll Filter List

HarmonyOS smart watch codelab: a contact list for the round screen built on `ArcList` with an `ArcAlphabetIndexer` around the edge. The list starts with the N most recent contacts (N set in Settings with a `CounterComponent`, 1 to 8), then all 26 mock contacts sorted by name. The centered row scrolls long names with `Marquee`, rows show a type symbol (mobile, work, home) with `SymbolSpan`, and a selection mode with `Checkbox`/`CheckboxGroup` runs a mock batch operation on the selected contacts. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder; mixes V1 (`@Component`, `@StorageLink`) and V2 (`@ObservedV2` service) state |
| SDK | HarmonyOS 6.1.0(23), target and compatible (`build-profile.json5`); hvigor model 6.1.0 |
| Kits | ArkUI only (`ArcList`, `ArcListItem`, `ArcAlphabetIndexer`, `CounterComponent`, `Marquee`, `SymbolSpan`, `ComponentContent`); `ArcList` and `ArcAlphabetIndexer` need API 18 or later |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.how_to_build_scroll_filter_list` |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/NavigationPage.ets` | Entry page: sets `AppStorage` `maxRecent` to 3, `Navigation` routes to `ContactsPage` and `SettingsPage` |
| `entry/src/main/ets/pages/ContactsPage.ets` | `ArcList` (466 px circle) with a header `ComponentContent`, control row (Select, Settings, or select-all, Apply, close), recent rows, alphabetical rows, alphabet indexer sync |
| `entry/src/main/ets/pages/SettingsPage.ets` | Recent count counter and Back |
| `entry/src/main/ets/components/ContactItem.ets` | Row: checkbox in selection mode (not on recent rows), type and recent symbols, `Marquee` for the centered row |
| `entry/src/main/ets/components/AlphabetNavigation.ets` | `ArcAlphabetIndexer` wrapper |
| `entry/src/main/ets/components/SettingsCounter.ets` | Compact `CounterComponent` bound with `@Link` |
| `entry/src/main/ets/provider/MockContactProvider.ets` | 26 mock contacts; `getContacts` (sorted by name), `getRecentContacts(limit)` (by `lastInteractionTs`) |
| `entry/src/main/ets/utils/ContactIndex.ets` | `buildContactIndex`: letters, first row per letter, letter per contact (non A–Z goes to `#`) |
| `entry/src/main/ets/services/NavigationService.ets` | Singleton around the `NavPathStack`, `Page` enum |

## How the list indexes work

- List index = 1 control item + recent rows + alphabetical index; `firstAlphaListIndex()` gives the offset. Keep it in step if you add items before the contacts.
- Changing `maxRecent` in Settings triggers `@Watch('rebuildRows')`, which rebuilds rows and updates the header text through `AppStorage` `recentText`.
- `selected[]` is indexed by the alphabetical position (`alphaIndex`); recent rows have `alphaIndex: -1` and cannot be selected.
- Header and batch strings are plural resources read with `getStringSync(id, count)`.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a round watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- User-visible text lives in `resources/base/element/string.json`; use `$r('app.string...')`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
