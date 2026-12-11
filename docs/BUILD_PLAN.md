# MultiAppShare BUILD PLAN - Living Checklist

<!-- remaining-tally -->
**Remaining:** (tally on next sync)
<!-- /remaining-tally -->


> **Completed milestones:** A-T, **U**, **W**, **V**, **X**, **Y** (agent/auto), **Z**, **AA**, **AB**, **AD**, **AE**, **BH**, **UX**, **TU** - [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md)
> **Active:** **AE.59** `[HUMAN]` F-Droid MR · template **v1.6.0**
> **Agent workspace:** [`AGENTS.md`](../AGENTS.md) / [`AGENT_MEMORY.md`](../AGENT_MEMORY.md) / [`START_HERE.md`](START_HERE.md)
> **Human backlog:** [`HUMAN_BACKLOG.md`](../HUMAN_BACKLOG.md)
> **Gate log:** [`GATES.md`](GATES.md)

---

## Owner labels

| Label | Owner | When to use |
|-------|-------|-------------|
| `[AGENT]` | Cursor Agent | Code, docs, tests, CI config |
| `[HUMAN]` | Human developer | Approvals, GitHub settings, product decisions |
| `[ADB]` | Human (Android) | Device/emulator testing, F-Droid |
| `[AUTO]` | CI / scripts | GitHub Actions, Dependabot, gate scripts |
**Status markers (active board only):** 🔲 open / ✅ done / ❌ blocked - emoji only (never GitHub checkboxes).

**Agent rule:** Sequential lane first; after each `[AGENT]` step: `bash scripts/watch-agent-gates.sh --once --autofix`

---

## Milestone gates (mandatory)

1. `./gradlew lint test detekt koverXmlReport assembleDebug`
2. `bash scripts/validate-bootstrap.sh --quick`
3. `bash scripts/check-file-limits.sh`
4. Device smoke when UX touched - [`RELEASE_SMOKE.md`](RELEASE_SMOKE.md)
5. No untriaged **P1** defects

**Product scope:** Phones and tablets only.

---

## Pre-release gate (each `v*` tag)

Per [`PRE_RELEASE_AUDIT.md`](PRE_RELEASE_AUDIT.md). Prefer `/ship`.

---

> **Y** archived in docs/COMPLETED_TASKS.md @ `0b1880e`.
> **Z** archived in docs/COMPLETED_TASKS.md @ `0b1880e`.
> **AA** archived in docs/COMPLETED_TASKS.md @ `0b1880e`.
> **AB** archived in docs/COMPLETED_TASKS.md @ `0b1880e`.
> **AC** archived in docs/COMPLETED_TASKS.md (2026-08-30).
> **AD** archived in docs/COMPLETED_TASKS.md @ `080e11a`.
> **AE** archived in docs/COMPLETED_TASKS.md (2026-08-30).
> **BH** archived in docs/COMPLETED_TASKS.md @ `17836a5`.
> **BH-006–BH-007** remainder archived in docs/COMPLETED_TASKS.md (2026-09-15).
> **UX** archived in docs/COMPLETED_TASKS.md (2026-09-15).
> **TU** archived in docs/COMPLETED_TASKS.md (2026-09-15) — template **v1.6.0**.

## Human & device backlog (Unreleased)

| Status | ID | Label | Task |
|--------|----|-------|------|
| 🔲 | AE.59 | `[HUMAN]` | F-Droid `fdroiddata` MR for **1.10.1** after tagging (`FDROID_MAINTENANCE.md`); source-side phone screenshots + scan-tolerant signingConfig are in-tree |
## UX inventory

| Status | ID | Task |
|--------|----|------|
| ✅ | UX-081 | `[AGENT]` Settings glance redesign — section groups, icons, value subtitles, inline switches (no hairline dividers) — shipped in **v1.10.0** |

> **UX-081** archived with Milestone UX / v1.10.0 ship (2026-09-15).

## Milestone NEWS — News Bot follow-ups

<!-- parallel_exception: independent news follow-ups; run sequentially -->


#### Human & device (after automation)

1. 🔲 [ADB] Verify share flow against Android 17 QPR2 share-sheet changes (news P2, 2026-11-13) https://www.androidauthority.com/android-17-qpr2-stable-3733645/
2. 🔲 [HUMAN] Decide on Android developer verification before January 2027: register package name(s) and signing-key SHA-256 in an Android Developer Console account, or add an advanced-flow install note to the README (news P2, 2026-11-20) https://developer.android.com/blog/posts/android-developer-verification-2027

---

### Local agent (This Computer)

Standing queue for This Computer. Rows: `🔲 [AGENT][LOCAL] … — scope: path`.

<!-- local-agent-lane:begin -->
_No local agent items._
<!-- local-agent-lane:end -->

### Cloud agent (Cursor Cloud)

Standing queue for Cursor Cloud. Rows: `🔲 [AGENT][CLOUD] … — scope: path`.

<!-- cloud-agent-lane:begin -->
_No cloud agent items._
<!-- cloud-agent-lane:end -->

## Ongoing maintenance

- Weekly: `check-security-triage.sh` / `triage-dependabot-prs.sh` / `/verify`
- Pre-release: `/ship` / device smoke
- Template drift: `bash scripts/check-template-updates.sh` (after Y.3)

**Toolchain:** Gradle **9.5.1** / AGP **9.2.1** / Kotlin **2.4.0** / `compileSdk` **37** / `targetSdk` **36**

---

### Waiting on a person

## Child Repo Playbook

### Sprint — Visible queue

1. 🔲 [AGENT] Switch pr-title.yml from pull_request_target to pull_request — scope: .github/workflows/pr-title.yml (news P1, 2026-11-16) https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/
2. 🔲 [AGENT] Bump Compose BOM 2026.08.00 → 2026.11.01 (Compose 1.13 / Material3 1.5.0; needs Kotlin 2.2+ and compileSdk 37.1, check AGP) and fix Slider/RangeSlider call sites (`onValueChange` now required) — scope: gradle/libs.versions.toml,app/,core-ui/,feature-dashboard/ (news P2, 2026-11-19) https://developer.android.com/blog/posts/jetpack-compose-november-2026-release
3. 🔲 [AGENT] Bump the Gradle wrapper 9.9.0 → 9.9.2 and commit the regenerated wrapper jar and distributionSha256Sum (4 High security fixes: SFTP host keys, snapshot dependency verification, TestKit temp dir, daemon registry, also gets the 9.9.1 Critical version-catalog fix) — scope: gradle/wrapper/ (news P2, 2026-11-20) https://docs.gradle.org/9.9.2/release-notes.html
4. 🔲 [AGENT] Bump the Gradle wrapper 9.9.3 → 9.9.4 and commit the regenerated wrapper jar and distributionSha256Sum (Critical Kotlin DSL plugin-accessor code injection, High includeModule regex filter; supersedes the open 9.9.2/8.14.8 wrapper row) — scope: gradle/wrapper/ (news P1, 2026-12-11) https://docs.gradle.org/9.9.4/release-notes.html

## Archived sprints

| Sprint | Status | Archive |
|--------|--------|---------|
| A-T | Complete | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| U, W | Complete (2026-06-19) | [`BOOTSTRAP_TEMPLATE_MAP.md`](BOOTSTRAP_TEMPLATE_MAP.md) / [`GATES.md`](GATES.md) |
| V (V.1-V.3b, V.2) | Complete (2026-06-20) | [`TARGET_SDK_REVIEW.md`](TARGET_SDK_REVIEW.md) / [`SECURITY_TRIAGE.md`](SECURITY_TRIAGE.md) |
| X (audit + automation) | Complete (2026-07-12) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) / automation scripts |
| Y (agent/auto) | Complete (2026-08-20) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| Z | Complete (2026-08-20) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| AA | Complete (2026-08-20) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| AB | Complete (2026-08-20) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| AC | Complete (2026-08-30) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| AD | Complete (2026-08-30) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| AE | Complete (2026-08-30) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| BH | Complete (2026-09-15) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| UX | Complete (2026-09-15) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| TU | Complete (2026-09-15) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |

### Open PRs (synced)

> Auto-managed. Do not hand-edit inside the markers.

<!-- open-prs-sync:begin -->
_No open Dependabot or Release Please PRs._
<!-- open-prs-sync:end -->

### Template gaps (synced)

> Auto-managed. Do not hand-edit inside the markers.

<!-- template-gaps-sync:begin -->
_No template gaps._
<!-- template-gaps-sync:end -->

