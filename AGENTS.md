# How to record voice

HarmonyOS smart watch codelab for a minimal voice recorder: one round button starts and stops an `AVRecorder` microphone recording (AAC, 48 kHz, stereo, 100 kbit/s, MPEG-4 audio container) into the app's files directory, a ring progress spins while recording, and afterwards the button turns into Play, which plays the clip with `AVPlayer`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]`; `syscap.json` adds FileIO and Media.Core |
| Language | ArkTS with ArkUI, Stage model, single page; `AudioService` uses `@ObservedV2`/`@Trace`, `Recorder` uses `@Observed` |
| SDK | HarmonyOS 5.1.0(18) compatible (`build-profile.json5`, no target set); hvigor model 5.1.0 |
| Kits | Media Kit (`media.createAVRecorder`, `media.createAVPlayer`), Audio Kit (renderer info), Core File Kit (`fileIo`), Ability Kit (`abilityAccessCtrl`), Basic Services Kit |
| Permissions | `ohos.permission.MICROPHONE` (requested at first build), `ohos.permission.GET_NETWORK_INFO` (declared, not used by the code) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Start/Stop and Play button, recording ring, microphone permission request in `onDidBuild` |
| `entry/src/main/ets/services/RecorderService.ets` | `Recorder`: creates and prepares `AVRecorder` with an `fd://` URL to `filesDir/example_audio1.mp3`, tracks `recorderState`, `stopAndSave` stops, resets and releases |
| `entry/src/main/ets/services/AudioService.ets` | `AudioService` singleton: `AVPlayer` state machine (`initialized` → `prepare`, `prepared` → `play`, `completed` → stop), progress timer, pause/resume/stop/release, unused `playEmbeddedMp3` for raw files |
| `entry/src/main/syscap.json` | Wearable system capability additions |

## Recording notes

- The output file is named `example_audio1.mp3` but holds AAC in an MPEG-4 audio container (`CFT_MPEG_4A`); keep the name in step between `RecorderService.ets` and `Index.ets` if you change it.
- Each recording overwrites the same file; there is no list of clips.
- Both services pass an open mode constant to `fs.close` in `finally` instead of the opened file, so the descriptors they open are not closed as intended. Close `file.fd` (after recording or playback ends) when changing this code.
- `AVRecorder` must go through `prepare` before `start`; `readyToRecord` only allows a new recording from `idle` or `released`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch with a microphone and speaker. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep `requestPermissions` in `module.json5` in step with the permissions the code uses.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
