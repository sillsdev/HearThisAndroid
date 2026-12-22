HearThisAndroid
===============

Simple Scripture recording on Android Devices

Synchronizes (over local WiFi) with HearThis for Windows. Can display, record and play back Scripture.

# Building
HearThisAndroid targets Android SDK 36 (Android 16). The minimum Android version supported is SDK 23 (Android 6.0 Marshmallow). The simplest way to get started is to install the latest stable version of Android Studio and open this repository as the project — Android Studio will handle the rest automatically.

> **Important:** use the latest stable version of Android Studio. Older versions may not recognise or be able to download the required Gradle version, causing the build to fail.

Build requirements:

- **Android Studio** — latest stable release (Panda 2 | 2025.3.2 or later); open the repository root as the project and let Android Studio sync and configure everything automatically
- **Java 21** — the project is compiled with Java 21 source and target compatibility; make sure the JDK in Android Studio is set to 21 or later

# Testing

**Unit tests** (no device or emulator required) live in `app/src/test/java/org/sil/hearthis/` and use JUnit 4 with Robolectric for any tests that need Android context. To run them in Android Studio, right-click the `org.sil.hearthis` package under that directory and choose *Run tests in 'org.sil.hearthis'*.

**Instrumentation tests** (require an emulator or connected Android device) live in `app/src/androidTest/java/org/sil/hearthis/`. To run them, right-click the package under that directory and choose *Run tests in 'org.sil.hearthis'*.

Shared test utilities (`TestFileSystem`, `TestScriptProvider`) live in `app/src/sharedTest/java/` and are automatically included in both test source sets via `sourceSets` configuration in `app/build.gradle`.

Test library notes:

- Unit tests use Robolectric and Java dynamic proxies
- Instrumentation tests use `androidx.test` (`espresso-core`, `junit-ext`, `uiautomator`); versions are declared in `app/build.gradle`
- `espresso-intents` is available for testing intent-based navigation between activities

### Build System

- Android Studio, latest stable release (Panda 2 | 2025.3.2 or later)
- Java 21 source and target compatibility, so that no unit tests are skipped
- Dependencies come from `mavenCentral()` and are all AndroidX-native

# Publishing

Pushing a tag matching `vMAJOR.MINOR.PATCH` (e.g. `v1.0.2`) triggers
`.github/workflows/publish-release.yml`, which builds a signed release bundle and publishes it to
the Play Store's internal track. `versionName` and `versionCode` are not hand-edited in
`AndroidManifest.xml` — they're derived from the tag. `versionCode` is computed as
`MAJOR * 10000 + MINOR * 100 + PATCH`, so MINOR and PATCH must each stay below 100.

Release signing is configured in `app/build.gradle` from an untracked `keystore.properties` file
(`storeFile`, `storePassword`, `keyAlias`, `keyPassword`). The publish workflow writes that file
from repository secrets; without it (as in the regular build/PR-check workflow), the release build
is simply unsigned. The publish workflow needs these secrets configured on the repository:

- `RELEASE_KEYSTORE_BASE64` — base64-encoded contents of the upload keystore
- `RELEASE_KEYSTORE_PASSWORD`
- `RELEASE_KEY_ALIAS`
- `RELEASE_KEY_PASSWORD`
- `SERVICE_ACCOUNT_JSON` — a Google Play service account key with release-management access to `org.sil.hearthis`

To test signing locally, create a `keystore.properties` file at the repository root (it's
gitignored) with the same four signing keys, pointing `storeFile` at a keystore on disk.

# License

HearThisAndroid is open source, using the [MIT License](http://sil.mit-license.org). It is Copyright SIL International.
