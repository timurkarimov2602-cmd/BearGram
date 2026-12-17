<p align="center">
  <img src="TMessagesProj/src/main/res-appicons/mipmap-xxxhdpi/ic_launcher.webp" width="128" alt="BearGram app icon">
</p>

<h1 align="center">BearGram</h1>

<p align="center">
  A community-built Telegram client for Android, based on Telegram and ExteraGram sources, with the BearGram sunset bear-and-paper-plane identity.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-orange.svg" alt="License"></a>
</p>

## App icon

The official BearGram launcher icon features a cheerful bear riding a paper plane against a sunset gradient. The same artwork is used for the Android launcher icon and its round legacy variant.

## Project direction

BearGram is an independent fork focused on a refreshed application identity and a modern
Material Design 3-inspired interface, while preserving the existing Telegram functionality
and ExteraGram plugin support.

## Current foundation

- Android Telegram client source tree.
- ExteraGram Python plugin runtime and SDK.
- Existing themes, icon packs, and client customizations.
- Material Components dependency already included in the Android app.

## Building

### Requirements

- Android Studio with support for Android Gradle Plugin 9.1, or JDK 17 and the command line
- Android SDK 36 and NDK 29.0.14206865
- Python 3.11 for the `full` flavor, on `PATH` as `python3.11` or set as `python.build` in
  `local.properties`

### Steps

1. Clone the repository with its submodules:
   ```bash
   git clone --recursive --shallow-submodules https://github.com/timurkarimov2602-cmd/BearGram.git
   ```
   If you cloned without `--recursive`:
   ```bash
   git submodule update --init --recursive --depth=1
   ```
2. Create a file named `API_KEYS` in the repository root:
   ```
   APP_ID = 123456
   APP_HASH = "abcdef0123456789abcdef0123456789"
   MAPS_V2_API = your-google-maps-key

   SIGNING_KEY_PASSWORD = key-password
   SIGNING_KEY_ALIAS = key-alias
   SIGNING_KEY_STORE_PASSWORD = keystore-password
   ```
   Get your own API credentials at https://core.telegram.org/api/obtaining_api_id.
   Do not ship builds with someone else's keys.
3. Generate a signing key and save the keystore as `TMessagesProj/config/exteraGram.jks`.
   Debug builds are signed with it too.
4. Build:
   ```bash
   ./gradlew :TMessagesProj:assembleFullArm64Debug
   ```
   The APK appears in `TMessagesProj/build/outputs/apk/`.

A `full` build compiles the plugins SDK from `plugins-pysdk/` and includes the Python runtime.
The `lite` flavor omits Python plugins and method hooking.

## License and attribution

BearGram retains the upstream licensing and attribution obligations. See [LICENSE](LICENSE)
and [ADDITIONAL_TERMS.md](ADDITIONAL_TERMS.md) before distributing builds.
