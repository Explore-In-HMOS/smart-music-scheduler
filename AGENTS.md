# Smart Music Scheduler

HarmonyOS smart watch prototype for planning a song: pick a date with `CalendarPicker`, type a song title, save it, then open a player screen with start and stop. It is a UI flow only: nothing is played, no time of day is chosen and nothing starts on the saved date. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder |
| SDK | HarmonyOS 5.1.0(18) compatible, 6.0.1(21) target (`build-profile.json5`) |
| Kits | ArkUI, Ability Kit, Performance Analysis Kit |
| Permissions | `ACTIVITY_MOTION`, `PUBLISH_AGENT_REMINDER`, `KEEP_BACKGROUND_RUNNING`, `READ_CALENDAR`, `WRITE_CALENDAR`, `MEDIA_LOCATION`, `READ_MEDIA`, `WRITE_MEDIA`, `INTERNET` (all `ohos.permission.*`); no code uses any of them |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/WelcomePage.ets` | Only registered page; menu, `Navigation` host and page map |
| `entry/src/main/ets/pages/CalendarPage.ets` | Date picker, 2020 to 2030; returns the date with `pathStack.pop(result)` |
| `entry/src/main/ets/pages/SchedulePage.ets` | Song title input and save |
| `entry/src/main/ets/pages/PlayerPage.ets` | Start and stop; `AudioFacade` is an empty stub |
| `entry/src/main/ets/services/ScheduleStore.ets` | In-memory singleton: selected date, pending title, latest schedule |

## What is a stub

- `AudioFacade.playSong` and `stop` resolve without doing anything. Real playback goes there.
- `scheduleStore` keeps one schedule in memory; it is lost when the app closes.
- A real trigger needs a reminder or background task; the declared permissions hint at it, but there is no code.
- `SchedulePage` sets `status` after saving or on a validation error but never shows it.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Declare only permissions the code uses; remove the unused ones instead of adding more.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
