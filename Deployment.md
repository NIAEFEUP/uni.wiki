# Deployment
 
> **Read this before touching `.github/workflows/deploy.yaml`.**
> Releases are mostly automated for Android, but the automation is held together by a few fragile assumptions (merge commits, third-party actions, an untouched `app_version.txt`). iOS has no automation at all today. Know both halves before you change either.
 
## Overview
 
Every push to `develop` or `master` can trigger a full release: bump the version, build the app, sign it, and upload it to the Google Play Store. Pull requests are also checked before any of this happens, to make sure the code is formatted, linted, tested, and that nobody hand-edited the version file.
 
There are **three workflows** involved, plus a completely **manual iOS process**.
 
| Workflow | Runs on | Purpose |
| --- | --- | --- |
| `format_lint_test.yaml` | Pull requests, pushes to `master`/`develop` | Format check → lint → tests + coverage |
| `app_version_integrity.yaml` | Pull requests | Blocks the PR if `app_version.txt` was edited by hand |
| `deploy.yaml` | Pushes to `master`/`develop`, or manual dispatch | Bumps version, builds, signs, and deploys to Google Play |
 
iOS has no workflow file, no Fastlane setup, and no documentation — it is released by hand from a developer's Mac.
 
---
 
## Pull request checks
 
### `format_lint_test.yaml`
 
Runs on every pull request and on pushes to `master`/`develop`. Three jobs, run in order:
 
1. **Format** — checks that all Dart code is formatted correctly. Fails the build if not.
2. **Lint** — runs `flutter analyze` once formatting passes.
3. **Test** — runs `flutter test --coverage` once linting passes, then uploads results to **Codecov**.
Uses **Java 21** and whatever Flutter version is pinned in `.fvmrc`. Needs the `CODECOV_TOKEN` secret to upload coverage.
 
```
# ✅ before opening a PR
dart format .
flutter analyze
flutter test
 
# ❌ don't push unformatted code and hope CI fixes it — it will just fail
```
 
### `app_version_integrity.yaml`
 
Runs on every pull request. Compares `app_version.txt` against the base branch and fails the PR if a human edited it, with the message *"App version file was modified manually. Skipping deploy"*.
 
> 🚩 **Fragile.** This is enforced with low-level Git commands (`git cat-file`, `FETCH_HEAD`) that are hard to read. The intent is simple — only the deploy bot should ever touch this file — but the implementation is easy to break by accident.
 
**Never hand-edit `app_version.txt`.** Version numbers are only ever written by the `deploy.yaml` bot commit.
 
---
 
## The release workflow — `deploy.yaml`
 
This is the workflow that actually ships the app. It has two jobs: **Build & Bump Version**, then **Deploy to Play Store**.
 
### Job 1 — Build & bump version
 
1. Checks out the code using a bot account token.
2. If on `master`, figures out whether the incoming change came from `develop` (a normal release) or was a direct hotfix.
3. Asks Google Play for the current **beta** and **production** version numbers.
4. Calculates the next version:
   - `develop` → new **prerelease** (beta) version.
   - `master` from `develop` → new **minor** version (e.g. `1.2` → `1.3`).
   - `master` hotfix → new **patch** version (e.g. `1.2.0` → `1.2.1`).
5. Writes the new version into `app_version.txt` and `pubspec.yaml`.
6. Commits the change back to the repo as `Bump app version [no ci]`.
7. Sets up Java + Flutter.
8. Decodes the Android keystore and writes `key.properties` so the build can be signed.
9. Writes the `.env` file from the `UNI_ENV_FILE` variable.
10. Runs `flutter build appbundle`.
11. Uploads the resulting `.aab` as a build artifact for the next job.
### Job 2 — Deploy to Play Store
 
1. Downloads the `.aab` built in Job 1.
2. Uploads it to Google Play:
   - `develop` → **Beta** track.
   - `master` → **Production** track.
3. If it was a production release, triggers `deploy.yaml` again on `develop`, so `develop` picks up the new version number too.
### Secrets & config it depends on
 
| Name | What it's for |
| --- | --- |
| `NIAEFEUPBOT_PAT` | Bot account token — pushes version-bump commits, triggers workflows |
| `GOOGLE_SERVICE_ACCOUNT_JSON` | Credentials for reading/writing to Google Play |
| `ANDROID_PACKAGE_NAME` | App identifier on Google Play (e.g. `pt.up.fe.ni.uni`) |
| `ANDROID_KEYSTORE_BASE64` | The signing keystore, base64-encoded |
| `ANDROID_KEYSTORE_PASSWORD` / `ANDROID_KEY_PASSWORD` / `ANDROID_KEY_ALIAS` | Keystore credentials |
| `UNI_ENV_FILE` | Environment variables baked into the app at build time |
 
### ⚠️ Known fragile points
 
- **Merge commits are required on `master`.** The workflow finds the merged branch with `git rev-parse origin/master^2`, which only works if the PR into `master` produced a real merge commit. **Squashing or rebasing a PR into `master` will break the release.**
- **Depends on two third-party GitHub Actions** (`LuisDuarte1/google-play-latest-version-code` and `LuisDuarte1/semver-bump-environment`) for versioning logic. If either repo disappears or ships a breaking change, releases stop working.
---
 
## End-to-end Android release
 
1. A developer opens a PR from a feature branch into `develop`.
2. CI runs formatting, linting, tests, and checks nobody hand-edited the version file.
3. The PR is merged into `develop`.
4. `deploy.yaml` bumps the beta version, builds, signs, and uploads to the **Beta** track.
5. Later, `develop` is merged into `master` **via a merge commit** (not squash/rebase).
6. The same pipeline runs again: bumps a minor version, builds, signs, and uploads to the **Production** track.
7. `develop` is automatically re-synced with the new production version.
---
 
## iOS releases (currently manual)
 
There is **no CI, no Fastlane, and no documentation** for iOS. Every release is done by hand:
 
1. Pull `master` or `develop` on a Mac.
2. Open `packages/uni_app/ios/Runner.xcworkspace` in Xcode.
3. Manually bump the version (in Xcode or `pubspec.yaml`).
4. Select a signing certificate and provisioning profile (set up locally, per developer, on their own Apple Developer account).
5. **Product → Archive** in Xcode.
6. Upload the `.ipa` via Xcode Organizer or the Transporter app.
7. Distribute to TestFlight or submit for review from App Store Connect in the browser.
> Because none of this is automated, an iOS release depends entirely on one developer's local machine and Apple account being set up correctly.
 
---
 
## Constraints for any future rework
 
Keep these in mind before changing the pipeline:
 
- **Flutter/Dart version** is governed by `.fvmrc` — don't hardcode a version in a workflow.
- **Android** needs Java 21 (`zulu`). **iOS** would need macOS runners and a pinned Xcode version.
- All Android signing secrets already exist in GitHub and must keep working: `ANDROID_KEYSTORE_BASE64` and friends, plus `GOOGLE_SERVICE_ACCOUNT_JSON`.
- The bot account (`NIAEFEUPBOT_PAT`) is what allows CI to commit version bumps back to the repo — any rework still needs some way to do this.
- **Versioning strategy is an open question.** Today, Android versioning is derived by querying Google Play directly. If iOS is added, decide whether it should mirror this, or whether the project should move to a single source of truth (e.g. `pubspec.yaml`) instead.
- PRs into `master` **must** use merge commits, or the version-bump logic breaks.
---
 
## Glossary
 
| Term | Meaning |
| --- | --- |
| **App Bundle (`.aab`)** | Android's publishing format; Google Play uses it to generate optimized APKs per device. |
| **Keystore** | The secure file used to cryptographically sign an Android app. |
| **Artifact** (CI/CD sense) | A file produced by one job and passed on to another, e.g. a build output. |
| **Codecov** | Third-party service that reports how much of the codebase is covered by automated tests. |
 
---
 
## Do's and don'ts
 
### ✅ Do
 
- Let CI bump `app_version.txt` and `pubspec.yaml` — never edit them by hand.
- Merge PRs into `master` with a merge commit.
- Run `dart format`, `flutter analyze`, and `flutter test` locally before opening a PR.
- Treat an iOS release as a manual, one-person-at-a-time process until it's automated.
### ❌ Don't
 
- Hand-edit `app_version.txt` — `app_version_integrity.yaml` will fail your PR.
- Squash or rebase a PR into `master` — it breaks the version-bump step.
- Assume iOS releases are automated in any way — they currently aren't.
- Remove or rename the third-party actions (`LuisDuarte1/google-play-latest-version-code`, `LuisDuarte1/semver-bump-environment`) without checking every place they're used — versioning depends on them.