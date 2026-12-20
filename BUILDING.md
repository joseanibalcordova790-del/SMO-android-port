# Building the Android port

Super Mario Odyssey 1.0.0, statically recompiled (smo-recomp's lifter and runtime) and built as a native Android app.
The APK holds no game data. You supply your own dump and keys, and the game files are copied from your PC to your
own device.

## Build with GitHub Actions

The `Build Android APK` workflow is manual and uses a **self-hosted Linux x64 runner** so your own game dump and keys
stay on your machine. GitHub-hosted runners do not have these files. The generated APK contains code derived from the
game, so the workflow keeps it on the runner and does not upload it as an Actions artifact.

Use a dedicated runner with the labels `self-hosted`, `linux`, `x64`, and `android`. Keep it limited to trusted code:
the workflow only runs from `main`, and should not be changed to run untrusted pull requests. Install Java 17 and
Android SDK platform `android-35`, build-tools `35.0.0`, and NDK `28.2.13676358`. In the repository's **Settings →
Secrets and variables → Actions → Variables**, set:

- `ANDROID_HOME`: the Android SDK path on the runner.
- `SMO_DUMP_PATH`: path to your own base game dump directory, on the runner.
- `SMO_PROD_KEYS_PATH`: path to your own `prod.keys` file, on the runner.
- `SMO_OUTPUT_DIR` (optional): local directory where the APK should be kept; defaults to `~/smo-apks`.

Run **Actions → Build Android APK → Run workflow**, then choose `arm64-v8a` or `x86_64`. The APK is written to the
configured output directory on the runner. Do not put game dumps, keys, or generated game files in the repository.

## Toolchain (`../toolchain`, not in git)
