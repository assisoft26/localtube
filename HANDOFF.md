# LocalTube Handoff

## Goal

Lower LocalTube's Android requirement from Android 9 (API 28) to Android 5.0 (API 21), and
selectively port safe/useful upstream `TeamNewPipe/NewPipeExtractor` commits while preserving
the important `diekaiju` fork patches and existing app functionality.

## Decisions

- Keep `compileSdk = 35`, `targetSdk = 34`, Java 11, and the no-Kotlin build.
- Base the extractor on `diekaiju` commit `5d27e9b4`, not upstream HEAD; port selected upstream
  commits only.
- Preserve `diekaiju` commit `519720b4` (Android/iOS/VisionOS fallback and
  `setFetchIosClient`) and `5d27e9b4` (Android-compatible `URLEncoder` fix).
- Exclude upstream PR #1529 (`9ed62db3` / `bf530ea1`) because it removes clients and makes
  `setFetchIosClient()` a no-op.
- Exclude Kotlin migration, Java 16 records / Java 17 syntax, dependency/tooling bumps,
  unrelated services, live chat, and large refactors.
- Reimplement `f71ec634` with Java 11 `String.join(...)` instead of Java 15 text blocks, and
  keep the legacy `reason.contains("private")` check alongside null-safe upstream `messages`
  handling.
- Host the extractor fork as branch `extractor-dev` in `assisoft26/localtube` because no
  `assisoft26/NewPipeExtractor` repository exists. `.gitmodules` points to that branch.
- Android 5 support uses `minSdk = 21` and switches core library desugaring to
  `desugar_jdk_libs_nio:2.1.2`, as required by `NewPipeExtractor` for `minSdk < 33`.
- Android 5 compatibility guards API 23 `PendingIntent.FLAG_IMMUTABLE` and typed
  `getSystemService`; guards the API 26 two-argument PiP super callback; adds the legacy
  WebView `shouldOverrideUrlLoading(WebView, String)` callbacks; replaces API 26 horizontal
  layout attributes with API 17 start/end equivalents; and moves the gradient launcher icon
  to `drawable-v24` with an API 21-safe solid-color fallback.
- Show a once-per-install warning on devices whose WebView reports Chromium < 80, keyed by the
  `old_webview_warning_shown` setting. While that notice is shown, defer the one-time YouTube
  subscription prompt until the next launch. The web UI itself still needs a modern WebView.

## Current Status

### Completed

- Extractor branch `extractor-dev` (HEAD `47a0e9bc`) pushed to
  `assisoft26/localtube`; `.gitmodules` updated to the hosted branch.
- Selective extractor ports:
  - `b5c6b645` Fix detection of private videos (null-safe; preserves legacy check)
  - `56325fa0` Update clients constants, retaining VISIONOS client
  - `3d9e6a6b` Expose `captionTracks` name on `SubtitlesStream` + test
  - `9e9c7d68` Extract client version from `sw.js_data`
  - `52a20557` Updated n-sig parsing and external JS interpreter (Java 11 compatible)
  - `f74e5a32` Parse avatar size from `=s` URL parameter
  - `0978398f` Fix parsing Shorts view count in channels
  - `47a0e9bc` Checkstyle fix in local Android-compatible `Utils.java` patch
- Outer repo commit `76419097` pushed to `origin/dev` with the extractor pointer and
  handoff/project instructions.
- Android 5.0 / API 21 compatibility changes implemented in `localServerApp`:
  - `minSdk = 21`; `desugar_jdk_libs_nio:2.1.2`.
  - API guards in `ServerService` (`FLAG_IMMUTABLE`, string-based notification manager
    lookup), `WebPlayerActivity` (PiP callback super call), and legacy WebView callbacks in
    both YouTube import fragments.
  - One-time old-WebView warning in `MainActivity`, with subscription prompt deferral.
  - API 17 padding/margin replacements in the five activity layouts.
  - API 21-safe launcher icon fallback plus API 24+ gradient icon.
  - `README.md` requirements section updated.

### Pending

- Android assemble/lint and device/emulator testing remain unverified because no Android SDK is
  available in this environment.

## Verification Status

- Extractor `:extractor:compileJava`, `:extractor:compileTestJava`, and
  `:extractor:checkstyleMain` passed locally using the JDK 21 toolchain with `--release 11`.
- `SubtitlesStreamBuilderTest` passed; live `YoutubeParsingHelperTest` passed, validating
  `sw.js_data` extraction.
- `git diff --check` passes for the extractor and Android 5 changes; XML parser check passed for
  all 21 app XML files (including `drawable-v24/ic_launcher.xml`).
- Static scan found no remaining `paddingHorizontal` / `layout_marginHorizontal` attributes,
  typed `getSystemService(Class)` calls, or unguarded `PendingIntent.FLAG_IMMUTABLE` call sites.
- A `javac` parse pass over the modified Java files found no syntax-level errors, but it could
  not resolve Android framework symbols because no Android SDK is installed.
- Resolved dependency AAR manifests were checked: all direct and relevant transitive AndroidX /
  Material / Media3 dependencies have `minSdk <= 21`. OkHttp 4.12 supports API 21+.
- Android assemble/lint has not been run: no Android SDK is available in this environment
  (`ANDROID_HOME` / `ANDROID_SDK_ROOT` unset). Do not install an SDK without user approval.
- CI status has not been verified (no GitHub CLI/API token; unauthenticated API was rate-limited).
- `gradle.properties` contains a Windows-specific `org.gradle.java.home`; a Linux Gradle
  invocation needs a command-line override with the installed JDK 21.

## Next Steps

1. With an Android SDK (platform 35) and JDK 21 available, run
   `./gradlew :localServerApp:assembleDebug :localServerApp:lintDebug` using a Linux-compatible
   `org.gradle.java.home` override (`-Dorg.gradle.java.home=...` or a temporary Gradle property).
2. Test on an Android 5.0 / API 21 emulator or device: launch, start/stop the server, foreground
   notification, WebView player and old-WebView warning, both import dialogs, native audio
   player, PiP guard on newer APIs, and launcher icon rendering.
3. Fix any SDK/lint/device issues found, update this handoff, and verify CI/release build.
