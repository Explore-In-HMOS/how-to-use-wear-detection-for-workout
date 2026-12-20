# How to Use Wear Detection for Workout Data Validation on HarmonyOS Wearable

HarmonyOS smart watch codelab that validates workout heart rate samples with the `WEAR_DETECTION` sensor. A single scrolling page runs a workout state machine (Start, Pause/Resume, Finish, New workout): heart rate samples are rejected while the watch is off the wrist and for 5 seconds after it is put back on, removing the watch vibrates and starts an auto-pause countdown (5, 10 or 30 s), and putting it back on resumes automatically or shows a prompt. A summary shows active time, valid sample ratio, removals and time off the wrist; an event log and an active subscription counter prove that every sensor is released on Finish. A simulation mode replaces both sensors. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page; app forced to dark color mode |
| SDK | HarmonyOS 6.1.1(24) target, 6.0.1(21) compatible (`build-profile.json5`) |
| Kits | Sensor Service Kit (`sensor` `WEAR_DETECTION`, `HEART_RATE`; `vibrator`), Ability Kit (`abilityAccessCtrl`), Crypto Architecture Kit (`cryptoFramework.createRandom` for simulated heart rate), ArkUI, Performance Analysis Kit |
| Permissions | `ohos.permission.READ_HEALTH_DATA` (heart rate, requested at runtime on first Start), `ohos.permission.VIBRATE` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Page, workout flow, countdown, banners, controls, settings, event log |
| `entry/src/main/ets/model/WorkoutSession.ets` | State machine `IDLE`, `RUNNING`, `PAUSED`, `AUTO_PAUSED`, `FINISHED`; active and removed time |
| `entry/src/main/ets/model/SampleFilter.ets` | Sample verdicts (accepted, invalid, not worn, warm-up), average and max |
| `entry/src/main/ets/model/WearState.ets` | `WearState` and `SourceMode` (`off`, `real`, `sim`, `unsupported`) |
| `entry/src/main/ets/service/WearStateMonitor.ets` | `WEAR_DETECTION` subscribe/unsubscribe (1 = worn), simulated toggle |
| `entry/src/main/ets/service/HeartRateSource.ets` | `HEART_RATE` at 1 s interval, falls back to simulated samples |
| `entry/src/main/ets/service/Haptics.ets` | `vibrator.startVibration` wrapper |
| `entry/src/main/ets/common/` | `Constants` (warm-up, delays, intervals, log domain `0x0011`, tag `WornCheck`), `Format`, `Logger` |

## How validation works

- Only `RUNNING` samples are evaluated; paused samples are dropped and not counted.
- `UNKNOWN` wear state (no event yet) counts as worn.
- If the device has no `WEAR_DETECTION` sensor, filtering is disabled and a banner says data is unfiltered.
- No heart rate permission or no `HEART_RATE` sensor falls back to simulated heart rate, shown as `HR: sim`.
- `aboutToDisappear` and Finish call `stop()` on both sources; the subscription counter must read 0 after Finish. Keep that invariant when changing the sources.
- There is no continuous task: in the background the system can suspend the app.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (an SDK with API 24 is needed for the target); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Real wear and heart rate data need a physical watch; on the emulator turn on Simulated sensors. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Pair every `sensor.on` with `sensor.off` using the same callback reference.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
