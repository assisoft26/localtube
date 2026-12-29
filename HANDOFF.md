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
- Use `desugar_jdk_libs_nio` for Android core library desugaring, as required by
  `NewPipeExtractor` for `minSdk < 33`.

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

### Pending

- Android 5.0 / API 21 app compatibility changes in `localServerApp`.
- Documentation update in `README.md` and final handoff update.

## Verification Status

- Extractor `:extractor:compileJava`, `:extractor:compileTestJava`, and
  `:extractor:checkstyleMain` passed locally using the JDK 21 toolchain with `--release 11`.
- `SubtitlesStreamBuilderTest` passed; live `YoutubeParsingHelperTest` passed, validating
  `sw.js_data` extraction.
- Android assemble/lint has not been run: no Android SDK is available in this environment
  (`ANDROID_HOME` / `ANDROID_SDK_ROOT` unset). Do not install an SDK without user approval.
- CI status has not been verified (no GitHub CLI/API token; unauthenticated API was rate-limited).
- `gradle.properties` contains a Windows-specific `org.gradle.java.home`; a Linux Gradle
  invocation would need a command-line override with the installed JDK 21.

## Next Steps

1. Apply Android 5 / API 21 fixes: `minSdk = 21`; NIO core library desugaring; guard API 23+
   `PendingIntent.FLAG_IMMUTABLE` and typed `getSystemService`; guard API 26+ PiP callback
   super call; add legacy WebView `shouldOverrideUrlLoading(WebView, String)` methods; replace
   API 26-only layout attributes; add an API 21-safe launcher icon fallback and a one-time old
   WebView warning; update `README.md`.
2. Run XML/static checks, inspect diffs, privacy-scan, commit, and push the Android 5 change.
3. Build and lint with an Android SDK when available and verify on an API 21 device/emulator.
