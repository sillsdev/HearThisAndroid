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

# License

HearThisAndroid is open source, using the [MIT License](http://sil.mit-license.org). It is Copyright SIL International.
