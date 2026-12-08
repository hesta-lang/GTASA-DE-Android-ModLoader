# Android 10 compatibility audit

Status: initial repository audit; no Android 10 device test has been run.
Target: Android 10 / API 29, arm64-v8a, GTA SA DE 1.87.0 reference APK.

## Confirmed repository facts

- The repository targets package com.rockstargames.gtasa.de, version 1.87.0, ARM64.
- loader/build_aml_arm64.sh builds AML with APP_PLATFORM=android-21. This is the native build floor for AML, not proof that the game can run on API 29.
- loader/patch_apk_aml.sh injects AML after System.loadLibrary("UE4"). It does not currently change the manifest or adapt Android APIs.
- mods/hello/Application.mk also uses APP_PLATFORM=android-21.
- The APK inspection documented in docs/apk_injection.md reports minSdk 30 and targetSdk 36. That APK is a repacked reference build, not a verified clean Play Store installation.
- The repository README explicitly says the loader has not been tested on a device.

## What this means

Android 10 is API 29; Android 11 is API 30. A package declaring minSdk 30 is normally rejected by Android 10. Lowering that value to 29 may remove the install-time gate, but it does not make Android 11 APIs available and does not prove that UE4, Rockstar's Java code, or any native dependency is compatible.

Keep the current target SDK unchanged during the first compatibility experiment. Change only minSdk in a controlled test build after checking the manifest and API use. Lowering targetSdk at the same time would mix two different variables and make failures harder to diagnose.

## Required audit before changing the APK

1. **Manifest and DEX**
   - Inspect every manifest component, permission, feature declaration, provider, and exported setting.
   - Scan app and bundled SDK bytecode for calls introduced in API 30+.
   - Check whether newer calls are guarded by SDK checks or have API 29 alternatives.
2. **Native libraries**
   - Inventory every .so in every APK split.
   - Record ELF class, ABI, DT_NEEDED, symbol-version requirements, and imported Android/Bionic symbols.
   - Check 16 KB page alignment separately; it is not an Android 10 compatibility test.
3. **Unreal Engine startup**
   - Verify Java activity creation, libUE4.so loading, JNI_OnLoad, ANativeActivity_onCreate, engine pre-initialization, rendering, audio, input, and storage as separate checkpoints.
   - Do not infer Vulkan or graphics-driver incompatibility without device evidence.
4. **Storage and saves**
   - Verify the game's actual save location on the tested build.
   - Preserve the original app data and saves before any uninstall/re-sign operation.
   - Test the mod directory and file access on API 29 independently of Android 11+ scoped-storage behavior.

## Test gates

| Gate | Required evidence |
|---|---|
| APK install | Android 10 accepts the package; package manager output saved |
| Java launch | Launcher and GameActivity start without NoSuchMethodError, VerifyError, or permission failure |
| Native load | All required libraries load; no dlopen/linker errors |
| UE4 init | Engine reaches a known post-init log marker |
| Rendering | Menu and in-game scene render |
| Input/audio | Touch, controller if applicable, and audio work |
| Save compatibility | Existing save is detected, loaded, and saved without corruption |
| Stability | Repeated cold starts and a sustained gameplay session complete |

A gate is not considered passed merely because the previous gate passed.

## Implementation sequence

- Phase A: complete the static manifest/DEX/ELF inventory and identify concrete API 30+ blockers.
- Phase B: create a minimal API 29 test APK that changes only the minimum SDK declaration; retain targetSdk 36 and all game binaries unchanged.
- Phase C: fix only confirmed API 29 blockers, with guarded calls or compatible alternatives where technically possible.
- Phase D: validate AML and each mod separately after the base game reaches stable startup.
- Phase E: implement performance changes and save migration only after compatibility is established.

## Known limitations and risks

- The source repository does not contain the complete proprietary UE4/game source. Rebuilding the engine is not currently an available path.
- The reference APK inspection is not a substitute for inspecting the exact APK and splits intended for testing.
- A repack/re-sign can prevent in-place updates and can cause data loss if the original app is uninstalled. Back up saves and game data before testing.
- If UE4 or a required native dependency uses an API 30-only facility without a viable fallback, an APK manifest edit cannot solve that blocker.

## Current result

The branch contains this audit plan only. No game binary, manifest, AML source, or mod behavior has been changed. No Android 10 install or runtime test is claimed.