# News Inbox

Auto-collected inbox of news, upstream updates, security fixes, and ideas relevant to this repo, appended daily by News Bot.
A Cursor planning agent should review these items and fold the useful ones into BUILD_PLAN; entries are append-only, newest at the bottom.


## 2026-11-13

**News and updates**

- Android 17 QPR2 stable: lock-screen widget editing, status-bar notification filters, share-sheet changes, brightness override. [source](https://www.androidauthority.com/android-17-qpr2-stable-3733645/)
- Kotlin 2.5.0-RC released (fixes a reified Enum<T> inference regression); Gradle 9.9.1 / 8.14.7 patch releases. [source](https://github.com/JetBrains/kotlin/releases/tag/v2.5.0-RC)

**Tasks for the planning agent**

- [x] Verify share flow against Android 17 QPR2 share-sheet changes — The share sheet is the app's core surface. Label: `[ADB]` · Priority: P2 · https://www.androidauthority.com/android-17-qpr2-stable-3733645/ (synced to BUILD_PLAN)
- [ ] Smoke-test Kotlin 2.5.0-RC and bump Gradle wrapper — Catches compiler regressions before stable. Label: `[AGENT]` · Priority: P3 · https://github.com/JetBrains/kotlin/releases/tag/v2.5.0-RC

## 2026-11-16

**News and updates**

- GitHub Actions will block `pull_request_target` runs in public repos by default from Dec 2 unless an Actions event policy allows them; today (Nov 16) 12:00–14:00 AST is the second brownout. [source](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/) Your `.github/workflows/pr-title.yml` uses it and only needs `pull-requests: read`.

**Tasks for the planning agent**

- [x] Switch pr-title.yml from pull_request_target to pull_request — The semantic PR-title check will fail on Dec 2 (and during brownouts), and plain pull_request works for same-repo PRs. Label: `[AGENT]` · Priority: P1 · https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/ (synced to BUILD_PLAN)

## 2026-11-18

Catch-up for Nov 17–18 (the daily brief did not run those mornings).

**News and updates**

- Both `pull_request_target` brownouts (Nov 9 and Nov 16) have passed, and `.github/workflows/pr-title.yml` is still on `pull_request_target`. The existing P1 to switch it to `pull_request` remains open; the default block becomes permanent on Dec 2. [source](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/)

**Tasks for the planning agent**

_No new tasks. See the news items above._

## 2026-11-19

**News and updates**

- Jetpack Compose November '26 release is stable: Compose BOM 2026.11.01 (Compose 1.13) with Material3 1.5.0. The BOM needs Kotlin 2.2+ and compileSdk 37.1. Material3 1.5.0 breaks Slider/RangeSlider source (stateless overloads deprecated, `onValueChange` now required, RangeSliderState activeRangeStart/End renamed to startValue/endValue); SecureTextField now defaults to system obfuscation, and clickables play platform click sounds by default. [source](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release) · [Material3 notes](https://developer.android.com/jetpack/androidx/releases/compose-material3)
- Material3 1.5.0 adds a `material3-ripple` artifact that draws keyboard/D-pad focus as inset focus rings, and Compose 1.13 clickables now play the system click sound by default (respecting system settings). [source](https://developer.android.com/jetpack/androidx/releases/compose-material3)

**Tasks for the planning agent**

- [x] Bump Compose BOM 2026.08.00 to 2026.11.01 (Compose 1.13 / Material3 1.5.0) and fix Slider/RangeSlider call sites — Material3 1.5.0 makes `onValueChange` required on Slider/RangeSlider (no Slider/RangeSlider calls found, but check other deprecations) and the BOM requires Kotlin 2.2+ and compileSdk 37.1, so a Dependabot/Argus BOM bump will fail unless AGP accepts 37.1 and the call sites are fixed first. Label: `[AGENT]` · Priority: P2 · https://developer.android.com/blog/posts/jetpack-compose-november-2026-release (synced to BUILD_PLAN)
- [ ] After the BOM 2026.11.01 bump, check keyboard/D-pad focus rings on the main flows and remove manual click sounds that would now double-fire — Inset focus rings make focus visible for keyboard and switch-access users, and stray double UI sounds are noticeable in an accessibility-focused app. Label: `[AGENT]` · Priority: P3 · https://developer.android.com/jetpack/androidx/releases/compose-material3

## 2026-11-20

**News and updates**

- Gradle 9.9.2 and 8.14.8 (Nov 19) fix four High-severity build-tool bugs: SFTP repositories didn't verify host keys, transitive snapshot dependencies skipped dependency verification, TestKit used a predictable temp directory, and the daemon registry was briefly readable by other local users. 9.9.2 also fixes a 9.9.0 plugin-resolution regression with registries that answer 401. Wrappers older than 9.9.1/8.14.7 also miss the earlier Critical fix (version-catalog values run as code). [9.9.2 notes](https://docs.gradle.org/9.9.2/release-notes.html) · [8.14.8 notes](https://docs.gradle.org/8.14.8/release-notes.html)
- Android developer verification goes global from January 2027 and will cover all install sources on certified devices: it starts with Play and six other distributors, then expands country by country over several months. Developers who ship only outside Play are told to create an Android Developer Console account and register package names plus signing-key SHA-256 fingerprints (a new open-source guide covers re-signing repos such as F-Droid). Unregistered apps stay installable only through a one-time "advanced flow" on each device; hobbyist accounts now allow 50 devices. F-Droid publicly opposes the scheme. [Android blog](https://developer.android.com/blog/posts/android-developer-verification-2027) · [open-source registration guide](https://developer.android.com/developer-verification/guides/open-source-app-registration) · [F-Droid open letter](https://f-droid.org/2026/02/24/open-letter-opposing-developer-verification.html)

**Tasks for the planning agent**

- [x] Bump the Gradle wrapper 9.9.0 to 9.9.2 and commit the regenerated wrapper jar and distributionSha256Sum — the patch fixes four High build-tool vulnerabilities (SFTP host keys, snapshot dependency verification, TestKit temp dir, daemon registry). It also picks up the 9.3 Critical version-catalog code-execution fix this wrapper lacks. Run ./gradlew wrapper --gradle-version=<ver> in the wrapper (gradle/wrapper/). Label: `[AGENT]` · Priority: P2 · https://docs.gradle.org/9.9.2/release-notes.html (synced to BUILD_PLAN)
- [x] Decide whether to verify your identity and register this app with Google before January 2027 — if yes, create an Android Developer Console account and register the package name(s) with the SHA-256 of the GitHub Releases signing key (plus F-Droid's key if F-Droid re-signs it); if no, add an "advanced flow" install note to the README. The app is sideloaded (GitHub Releases/Obtainium/F-Droid), exactly the installs the rollout gates, and this is a personal identity/policy call. Label: `[HUMAN]` · Priority: P2 · https://developer.android.com/blog/posts/android-developer-verification-2027 (synced to BUILD_PLAN)

## 2026-11-28

**News and updates**

- Gradle [9.9.3](https://github.com/gradle/gradle/releases/tag/v9.9.3) (Nov 27) is a regression-only patch: 9.9.2 failed to start on Windows when GRADLE_USER_HOME sits on an ImDisk RAM disk ([gradle#39909](https://github.com/gradle/gradle/issues/39909)). No new security fixes; 9.9.2's four High fixes are still why the open wrapper-bump row is P2, and Gradle now recommends 9.9.3, so landing on it avoids a second bump. The board row is unchanged. [Release notes](https://docs.gradle.org/9.9.3/release-notes.html)

**Tasks for the planning agent**

- [ ] Use Gradle 9.9.3 rather than 9.9.2 when doing the open wrapper bump — 9.9.3 has the same security fixes plus a Windows startup regression fix, so one bump covers both. Label: `[AGENT]` · Priority: P3 · https://github.com/gradle/gradle/releases/tag/v9.9.3 (BUILD_PLAN row left unchanged)

## 2026-12-04

**News and updates**

- JetBrains published the first [Kotlin Ecosystem Security Digest](https://blog.jetbrains.com/kotlin/2026/12/kotlin-ecosystem-security-digest-1-copy/) (Dec 4). Kotlin 2.5.0 fixes four CVEs (a high-severity path traversal in Kotlin Multiplatform dependency metadata, KAPT classpath snapshots, Kotlin/Native unpacking and Kotlin/JS package names); kotlinx.serialization before 1.12.0 can be knocked over by deeply nested JSON (CVE-2026-135271, low); Kotlin before 2.4.20 has a build-cache deserialization bug ([CVE-2026-53914](https://github.com/advisories/GHSA-r937-wjx7-w2jp)); Ktor 3.6.1/3.6.2 fix request smuggling and DoS in the CIO engine, session forgery, auth bypasses and client cookie/cache leaks. This repo is on Kotlin 2.4.10 and kotlinx-serialization 1.11.0 (gradle/libs.versions.toml), and decodes backup files, share snapshots and GitHub release JSON with `Json.decodeFromString` (core-domain BackupPayload.kt, ShareSessionStore.kt, GithubReleaseJson.kt), so a crafted backup could crash the app with a stack overflow. kotlinx.serialization [1.12.0](https://github.com/Kotlin/kotlinx.serialization/releases/tag/v1.12.0) had a breaking exception-propagation change that 1.13.0 rolled back, so 1.13.0 is the version to pick.

**Tasks for the planning agent**

- [ ] Bump kotlinx-serialization 1.11.0 to 1.13.0 and Kotlin 2.4.10 to 2.4.20 or later (2.5.0 if AGP allows) — 1.13.0 adds a JSON nesting-depth limit so a crafted backup import fails with an exception instead of a stack overflow, and 2.4.20 fixes the build-cache deserialization CVE. Label: `[AGENT]` · Priority: P3 · https://blog.jetbrains.com/kotlin/2026/12/kotlin-ecosystem-security-digest-1-copy/

## 2026-12-05

**News and updates**

- Android 18 [Beta 1](https://developer.android.com/blog/posts/the-first-beta-of-android-18) (Dec 4, API 38, platform stability targeted for February) adds per-process soft memory limits for processes running a service with no visible UI, including most foreground service types: crossing the limit doesn't kill the app, but the kernel evicts cold pages and swaps idle heap, so work slows if the service's own working set is too big. Google's advice is to drop hidden UI state and bitmaps as soon as the screen goes away, or move long UI-free work into its own process. `SharingService` is a `dataSync` foreground service in the main app process.

**Tasks for the planning agent**

- [ ] Run a large multi-app share on an Android 18 Beta 1 emulator with the app backgrounded and check `SharingService` against the new soft memory limit (dumpsys meminfo Memory Budget), releasing preview bitmaps when the UI goes away — the share service keeps the whole UI process alive in the background, which is the pattern the new limits target. Label: `[AGENT]` · Priority: P3 · https://developer.android.com/blog/posts/the-first-beta-of-android-18

## 2026-12-11

**News and updates**

- Gradle [9.9.4](https://docs.gradle.org/9.9.4/release-notes.html) and [8.14.9](https://docs.gradle.org/8.14.9/release-notes.html) (Dec 10) fix a **Critical (9.3)** code-injection bug in Kotlin DSL plugin accessors and a High (8.9) bug where the repository content filter includeModule matched module names as regular expressions, so a filter could let in modules it was meant to exclude. Both also bump bundled Apache Commons Codec, Apache MINA SSHD (4 CVEs) and dd-plist. This repo's wrapper is on 9.9.3; the target is 9.9.4.

**Tasks for the planning agent**

- [x] Bump the Gradle wrapper 9.9.3 → 9.9.4 and commit the regenerated wrapper jar and distributionSha256Sum (Critical Kotlin DSL plugin-accessor code injection, High includeModule regex filter; supersedes the open 9.9.2/8.14.8 wrapper row) — It closes a Critical build-time code-injection hole and a dependency-filter bypass in every Gradle build of this repo. Label: [AGENT] · Priority: P1 · https://docs.gradle.org/9.9.4/release-notes.html (synced to BUILD_PLAN)
