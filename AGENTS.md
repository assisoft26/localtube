# Project Instructions (LocalTube)

Read `HANDOFF.md` before making changes and update it after every change with the goal,
decisions, current status, verification status, and next steps.

## Project Conventions

- Keep the Android app at Java 11 without Kotlin (`compileSdk = 35`, `targetSdk = 34`) and
  preserve Android 5.0 / API 21 compatibility.
- `NewPipeExtractor` is a submodule based on the `diekaiju` fork. Preserve `519720b4`
  (Android/iOS/VisionOS fallback and `setFetchIosClient`) and `5d27e9b4` (Android-compatible
  `URLEncoder` fix). Do not blindly merge upstream or remove the local fallback.
- The hosted extractor branch is `extractor-dev` in `assisoft26/localtube`; `.gitmodules`
  points there.
- Mark newly created or modified code sections with an English `AI-assisted change` comment
  (or a file-level block listing them). The project uses English comments.
- Before every commit or push, inspect the complete diff and run a privacy scan. Never commit
  `local.properties`, signing files/keystores, passwords, tokens, credentials, or local
  environment paths.
- Make each logical change in its own commit and push it immediately after verification.
- Handoff state and verification history live in `HANDOFF.md`.
