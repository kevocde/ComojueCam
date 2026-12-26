# AGENTS.md

## Project overview

ComojueCam is a minimal, zero-dependency, landscape-only fullscreen Android camera recorder written in Kotlin (`minSdk = 24`, `targetSdk = 37`, Java 11, AGP `9.4.1`).

Use Android framework APIs exclusively unless explicitly requested otherwise:

- `Camera2` for camera access and preview.
- `MediaCodec` and `MediaMuxer` for H.264/MP4 loop recording.
- Native `Activity`, `SurfaceView`, `Canvas`, and `View` for the retro-style UI.
- Never add Compose, AndroidX, Material, AppCompat, CameraX, coroutines, or other third-party dependencies.

## Build and verification commands

Run all commands from the repository root with the Gradle wrapper (`org.gradle.configuration-cache=true`):

- Debug APK: `./gradlew :app:assembleDebug`
- Release APK (R8 + resource shrinking): `./gradlew :app:assembleRelease`
- Release APK output & size check: `ls -lh app/build/outputs/apk/release/app-release-unsigned.apk`

Build-time `TELEMETRY_URL` resolution order (default `ws://10.0.2.2:8080`):
1. Environment variable `TELEMETRY_URL`
2. Gradle property `telemetryUrl` (e.g. `-PtelemetryUrl=...` or `~/.gradle/gradle.properties`)
3. `local.properties` (`telemetryUrl=...`)

## Repository layout and boundaries

- `app/src/main/java/dev/polyrics/comojuecam/MainActivity.kt`: activity lifecycle, permissions, and feature coordination.
- `app/src/main/java/dev/polyrics/comojuecam/camera/`: Camera2 lifecycle and capture sessions.
- `app/src/main/java/dev/polyrics/comojuecam/recording/`: recording settings, `MediaCodec` loop buffer, backoff, and MP4 clip writing.
- `app/src/main/java/dev/polyrics/comojuecam/sensor/`: accelerometer-based collision detection.
- `app/src/main/java/dev/polyrics/comojuecam/sound/`: synthesized collision alert tones.
- `app/src/main/java/dev/polyrics/comojuecam/storage/`: public video export (`Movies/ComojueCam`) via `MediaStore` (API 29+) or legacy external storage (API 24-28).
- `app/src/main/java/dev/polyrics/comojuecam/telemetry/`: optional WebSocket telemetry (`TEL` tab), screen-frame sensor collector, file-based outbox (`filesDir/telemetry_outbox/`), and zero-dependency RFC 6455 client.
- `app/src/main/java/dev/polyrics/comojuecam/ui/`: `Canvas`-drawn retro overlay, settings/save panels, and low-power idle display.
- `app/src/main/AndroidManifest.xml`: permissions, landscape-locked activity, and launcher entry.
- `app/src/main/keepRules/rules.keep`: R8 keep rules.
- `app/build.gradle.kts` & `gradle/libs.versions.toml`: build config and plugin catalog (keep dependency-free).
- `docs/decisions.md`: chronological architectural decision log; read before changing existing behavior.

### Architecture guardrails

- Keep the release APK minimal; preserve R8 optimization and resource shrinking.
- Draw UI elements with `Canvas`; do not add image assets for UI unless explicitly requested.
- Preserve landscape orientation and immersive fullscreen behavior.
- Never block the UI thread: keep camera, encoding, and telemetry network I/O on dedicated `HandlerThread`s.
- Release `CameraDevice`, `CameraCaptureSession`, `MediaCodec`, `MediaMuxer`, and `Surface` on every shutdown path.
- Keep internal buffers and telemetry outbox in app-specific storage; only export user-saved clips to public media storage via `RecordingStorage`.

## Code style

- Follow official Kotlin style (`kotlin.code.style=official`).
- Write all code, identifiers, comments, and commit messages in English.
- Apply KISS, OOP (abstraction, encapsulation, inheritance, polymorphism), and SOLID principles.
- Keep classes and functions small, focused on a single responsibility, with clear, descriptive names.
- Avoid redundant comments; keep necessary comments brief and focused on *why*.

## Testing instructions

- This repository is intentionally dependency-free and has no unit or instrumentation test libraries configured (see `docs/decisions.md`). Do not add test dependencies unless explicitly requested.
- If tests are explicitly requested or configured for a change, follow TDD (write tests before implementation).
- Before completing any Kotlin, manifest, or Gradle change:
  1. Verify no dependency or resource was added when a framework API suffices.
  2. Run `./gradlew :app:assembleDebug` and `./gradlew :app:assembleRelease` until both succeed.
  3. Check the release APK size whenever dependencies, keep rules, or resources change.
- Physical Android device verification is required for camera and hardware encoder changes: test camera permission denial/grant, preview startup, recording start/stop, clip save, and activity destruction.

## Security and permissions

- Never commit secrets, personal telemetry endpoints, or local machine overrides (`local.properties`, `~/.gradle/gradle.properties`, `.env`).
- Keep `android:allowBackup="false"` in `AndroidManifest.xml`.
- Only declared permissions are allowed: `CAMERA`, `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_FINE_LOCATION` (requested at runtime only when telemetry is enabled), and `WRITE_EXTERNAL_STORAGE` (`maxSdkVersion="28"` for legacy clip export). Do not add audio or additional permissions unless explicitly required.

## PR and git instructions

- Always branch from `main` for features, bug fixes, or documentation changes.
- Never merge directly into `main`; open a pull request or instruct the user to create one.
- Align on expected behavior before implementing non-trivial changes (SDD).
- Keep commits small and focused (target fewer than 200 changed lines and fewer than 10 files per commit).
- Record significant architectural trade-offs or behavior changes at the top of `docs/decisions.md`.
