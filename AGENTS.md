# How to Implement Standalone Network Requests Background Tasks

HarmonyOS smart watch codelab for going online without the paired phone and syncing in the background. A vertical `Swiper` has three pages: the live link (Wi-Fi, cellular, ethernet, or the phone's Bluetooth relay) with a standalone/relay/none badge; a direct HTTP request bound to the watch's own network with `connection.setAppNet`, showing DNS, TCP and TLS timing and the parsed weather; and background controls that start a continuous task (sync every 30 s) or a WorkScheduler job (every 20 min, any network), with a sync log. Every sync is skipped when only the relay or no network is available. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page with a vertical `Swiper` |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`) |
| Kits | Network Kit (`connection`, `http`), Background Tasks Kit (`backgroundTaskManager`, `workScheduler`, `WorkSchedulerExtensionAbility`), Ability Kit (`wantAgent`), ArkData (`preferences`), Basic Services Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.GET_NETWORK_INFO`, `ohos.permission.KEEP_BACKGROUND_RUNNING` |
| Background | `EntryAbility` `backgroundModes: ["dataTransfer"]`; `NetSyncWorker` extension of type `workScheduler` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Link, request and background pages; subscribes to `NetworkMonitor` and `SyncLog` |
| `entry/src/main/ets/network/NetworkMonitor.ets` | `LinkKind` from bearer types, `currentNetwork`, `findStandaloneNet` (Wi-Fi/ethernet first, then cellular), `NetConnection` listener |
| `entry/src/main/ets/network/DirectRequest.ets` | `bindStandalone` (`setAppNet`) and `fetchDirect`: GET with `performanceTiming`, parses a MET Norway forecast |
| `entry/src/main/ets/background/SyncJob.ets` | `runSync`: one connectivity-gated sync, shared by all triggers |
| `entry/src/main/ets/background/ContinuousSync.ets` | `startBackgroundRunning` with `DATA_TRANSFER` and a `setInterval` loop |
| `entry/src/main/ets/background/WorkSync.ets` | `workScheduler.startWork`/`stopWork`/`getWorkStatus` |
| `entry/src/main/ets/workers/NetSyncWorker.ets` | WorkScheduler extension, runs one `runSync` per `onWorkStart` |
| `entry/src/main/ets/background/SyncLog.ets` | Last 20 runs as JSON in the `netsolo_sync` preferences file |
| `entry/src/main/ets/common/Constants.ets` | Endpoint, User-Agent, timeouts, intervals, work id, bundle name |
| `entry/src/main/ets/common/Theme.ets`, `Format.ets`, `components/Widgets.ets` | Colors, symbols, formatting and small UI pieces |

## Before it runs

- `ENDPOINT` in `common/Constants.ets` is the placeholder `<MET_NORWAY_WEATHER_FORECAST_URL>`: set it to a MET Norway Locationforecast compact URL for a location. Their terms require an identifying `User-Agent` (`USER_AGENT`).
- `BUNDLE_NAME` in `Constants.ets` must match `bundleName` in `AppScope/app.json5`; WorkScheduler and the continuous task's `WantAgent` use it.
- The direct request needs the watch's own Wi-Fi or cellular link; with only the phone relay it is skipped on purpose.

## How the background sync works

- `NetSyncWorker` runs in a separate process, so `SyncLog.read` drops the preferences cache before every read, and the page reloads the log in `onPageShow`.
- WorkScheduler's minimum repeat cycle is 20 minutes (`WORK_REPEAT_MS`); `networkType: NETWORK_TYPE_ANY` is the first gate, `runSync` the second.
- The continuous task shows a system notification while running; stop it from the background page.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch with its own Wi-Fi or cellular; the emulator cannot show the standalone versus relay difference. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
