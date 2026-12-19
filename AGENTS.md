# How to Build Animated Icon Factory

Smart wearable (HarmonyOS watch) codelab: an "Icon Factory" studio built on `DrawableDescriptor`. It loads SVG media by name with `resourceManager.getDrawableDescriptorByName`, reports sizes with `loadSync()`, composes a `LayeredDrawableDescriptor` from a chosen background, foreground and the `icon_mask_watch` mask (the badge is an ArkUI overlay), and turns `getPixelMap()` frames into an `AnimatedDrawableDescriptor` with configurable frame count, duration, loop count and auto play. Mode cycles Base, Layered and Animated previews on a mock watch launcher; Start, Pause and Resume drive the `AnimationController` from `getAnimationController('factoryAnimatedPreview')`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Target HarmonyOS 6.0.0(20), compatible 5.1.0(18) (`build-profile.json5`) |
| APIs | `@ohos.arkui.drawableDescriptor` (`DrawableDescriptor`, `LayeredDrawableDescriptor`, `AnimatedDrawableDescriptor`, `AnimationController`, `AnimationOptions`), `@ohos.multimedia.image` (`PixelMap`), Ability Kit, Basic Services Kit |
| Permissions | `ohos.permission.INTERNET` (declared; the app makes no network calls) |
| Tested on | Huawei Watch 5, wearable simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Studio UI: metrics (Frames, Speed, Loops), layer buttons, mode and playback controls, launcher preview |
| `entry/src/main/ets/model/IconDescriptorFactory.ets` | Layer option lists, `buildDescriptorSet()`, `createAnimatedDescriptor()`, load summaries, type aliases |
| `entry/src/main/resources/base/media/icon_*.svg` | Backgrounds (aurora, pulse, solar), foregrounds (bolt, orbit, route), badges (check, heart, star), mask |

## How the descriptors are rebuilt

- Every layer or option change calls `refreshDescriptors()`, which rebuilds the whole `IconDescriptorSet` and bumps `revision` so the `Image` re-renders.
- The `AnimationController` exists only after the animated `Image` with id `factoryAnimatedPreview` is mounted; keep that id in step with the factory call.
- Media names in `IconDescriptorFactory` must match files in `resources/base/media`; a missing name throws at load time and shows in the status line.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
