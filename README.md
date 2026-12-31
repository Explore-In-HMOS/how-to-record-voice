> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/how-to-record-voice/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# How to record voice

This is a minimalist VoiceRecorder app built with ArkTS and ArkUI for HarmonyOS devices. It focuses solely on recording
and saving voice clips quickly and easily.

# Preview

<div>
  <img src="./screenshots/img1.png" width="25%">
  <img src="./screenshots/img2.png" width="25%">
  <img src="./screenshots/img3.png" width="25%">
</div>

# Use Cases

- Voice Recording

# Technology

## Stack
- **Languages**: ArkTS, Typescript
- **Frameworks**: HarmonyOS SDK 5.1.0(18)
- **Tools**: DevEco Studio Vers 5.1.0.842
- **Libraries**: @kit.MediaKit, @kit.AbilityKit, @kit.CoreFileKit, @kit.BasicServicesKit

## Required Permissions
ohos.permission.MICROPHONE
ohos.permission.GET_NETWORK_INFO

# Directory Structure

```entry/src/main/ets/
|---services
| |---AudioService.ets 
| |---RecorderService.ets 
|---entryability
| |---EntryAbility.ets
|---entrybackupability
| |---EntryBackupAbility.ets  
|---pages
| |---Index.ets


```

# Constraints and Restrictions

## Supported Devices

- Huawei Watch 5

# LICENSE

VoiceFinder is distributed under the terms of the MIT License.
See the [LICENSE](/LICENSE) for more information.
