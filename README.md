HearThisAndroid
===============

Simple Scripture recording on Android Devices

Synchronizes (over local WiFi) with HearThis for Windows. Can display, record and play back Scripture.

# Building
The project targets Android SDK 36 (Android 16). The simplest way to get started is to install the latest stable version of Android Studio and open this repository as the project — Android Studio will handle the rest automatically.

> **Important:** use the latest stable version of Android Studio. Older versions may not recognise or be able to download the required Gradle version, causing the build to fail.

Build requirements:

- **Android Studio** — latest stable release (Panda 2 | 2025.3.2 or later); open the repository root as the project and let Android Studio sync and configure everything automatically
- **Android SDK Platform 36** — install via the SDK Manager in Android Studio (*SDK Platforms* tab, API level 36)
- **Android SDK Build-Tools** — any version compatible with API 36 (install the latest available via the SDK Manager)
- **Android SDK Platform-Tools** — the latest stable version
- **Minimum SDK**: API 23 (Android 6.0 Marshmallow) — required by the CameraX and ML Kit libraries
- **Java 21** — the project is compiled with Java 21 source and target compatibility; make sure the JDK in Android Studio is set to 21 or later
- **Gradle 9.3.1** and **Android Gradle Plugin 9.1.0** — these are managed automatically by the Gradle wrapper; no manual installation is needed

# Testing

**Unit tests** (no device or emulator required) live in `app/src/test/java/org/sil/hearthis/` and use JUnit 4 with Robolectric for any tests that need Android context. To run them in Android Studio, right-click the `org.sil.hearthis` package under that directory and choose *Run tests in 'org.sil.hearthis'*.

**Instrumentation tests** (require an emulator or connected Android device) live in `app/src/androidTest/java/org/sil/hearthis/`. To run them, right-click the package under that directory and choose *Run tests in 'org.sil.hearthis'*.

Shared test utilities (`TestFileSystem`, `TestScriptProvider`) live in `app/src/sharedTest/java/` and are automatically included in both test source sets via `sourceSets` configuration in `app/build.gradle`.

Test library notes:

- Unit tests use Robolectric and Java dynamic proxies rather than Mockito
- Instrumentation tests use `androidx.test` (`espresso-core`, `junit-ext`, `uiautomator`); versions are declared in `app/build.gradle`
- `espresso-intents` is available for testing intent-based navigation between activities

### Http Server

The app syncs with HearThis for Windows through an embedded HTTP server built on [NanoHTTPD](https://github.com/NanoHttpd/nanohttpd) (`SyncServer`, port 8087). Notable behavior:

- The server runs inside `SyncService`, a foreground service, and is stopped when the sync screen finishes. Starting an already running server, or stopping one that never started, is a no-op.
- All file handlers share one path-traversal check (`PathGuard`). Uploads (`/putfile`) must resolve strictly inside the app's files directory.
- Uploads must send a `Content-Length` (otherwise 411) of at most 100 MB (otherwise 413). The body is streamed to a temporary file and moved into place atomically only once it has fully arrived, so a dropped connection never leaves a truncated file. A failed upload deletes its temporary file, returns a 500, and is reported to the UI.
- `AcceptNotificationHandler` keeps its listeners in a thread-safe list, and `SyncActivity` registers its listeners in `onResume` and removes them in `onPause`, so the server never holds on to a stopped activity.
- Server callbacks arrive on NanoHTTPD worker threads; `SyncActivity` moves every UI update onto the UI thread.
- The device name reported to HearThis is the device model (`Build.MODEL`).

### Internationalization

The application supports the following languages:

- English
- Spanish
- French
- German
- Chinese (simplified)

### Edge-to-edge

The application is laid out edge-to-edge, as required for API 36, and adjusts the status bar to fit the screen layout.

### Camera and Scanning

QR code scanning (used by the sync screen) is built on two libraries:

- **ML Kit Barcode Scanning** (`com.google.mlkit:barcode-scanning`): on-device barcode scanning that does not require Google Play Services.
- **CameraX** (`androidx.camera:camera-core`, `camera-camera2`, `camera-lifecycle`, `camera-view`): manages the camera lifecycle and preview.

Both require at least API 23, which is why `minSdk` is 23.

### Build System

- Android Gradle Plugin 9.1.0 and Gradle 9.3.1 (via the wrapper); `compileSdk` and `targetSdk` 36, `minSdk` 23.
- Java 21 source and target compatibility, so that no unit tests are skipped.
- Dependencies come from `mavenCentral()` and are all AndroidX-native.
- `app/build.gradle` declares an explicit `namespace`, as required by current AGP.

### Known limitations

- **Audio performance:** on at least one device the chapter view lagged and then reported audio errors. Playback and recording otherwise work, but the audio code could be made more efficient. This may need attention for Google Play requirements; we have not confirmed.

# License

HearThisAndroid is open source, using the [MIT License](http://sil.mit-license.org). It is Copyright SIL International.
