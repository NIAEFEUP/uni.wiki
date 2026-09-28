# Release Pipeline Guide

Our release process is fully automated using GitHub Actions. You don't need to manually build the app on your computer or upload files to the app stores. Everything happens automatically based on the branch you merge your code into.

### 1. Merging to `develop` (Beta / Testing)
When you finish a feature and merge a Pull Request into the `develop` branch:
- The pipeline automatically increases the app's internal **build number**.
- It builds both the Android and iOS apps.
- The Android app is deployed to the **Google Play Store (Beta track)**.
- The iOS app is deployed to **App Store Connect (TestFlight)**.

This allows the team to test new features internally before releasing them to the public.

### 2. Merging to `master` (Production Release)
When the code in `develop` is stable and you want to release a new version to the public, you create a PR from `develop` into `master`. 

**Important:** Before merging into `master`, you **must** assign one of the following labels to your PR so the pipeline knows how to change the version number (e.g., from `1.2.3` to `1.3.0`):
- `major`: Use this for massive changes or total overhauls (e.g., `1.0.0` -> `2.0.0`).
- `minor`: Use this for new features and normal updates (e.g., `1.2.3` -> `1.3.0`).
- `hotfix`: Use this for small bug fixes (e.g., `1.2.3` -> `1.2.4`).

Once the PR is merged:
- The pipeline automatically updates the version number based on the label you selected.
- It builds the Android and iOS apps.
- The Android app is deployed to the **Google Play Store (Production track)**.
- The iOS app is deployed to **App Store Connect (TestFlight)**.
- Finally, it syncs the new version number back to the `develop` branch so both branches stay aligned.

---

## How the Actions Work

The pipeline (`release.yaml`) consists of three interconnected jobs.

### 1. Bump Version (`version_bump`)
This job is responsible for semantic versioning (`major.minor.patch+build`), committing changes, and branch synchronization.

- **Version Calculation:** It fetches the absolute highest build number across both `master` and `develop` to prevent app store upload rejections due to duplicate build numbers.
- **Semantic Bumping:** On `master` merges, it uses the GitHub CLI to read the labels (`major`, `minor`, or `hotfix`) from the merged Pull Request and mathematically increments the respective semantic version segment.
- **File Update & Commit:** It updates the `version` field in `packages/uni_app/pubspec.yaml` using standard Unix tools and commits this change directly to the repository via the `git-auto-commit-action`.
- **Synchronization:** If the bump occurred on `master`, it cross-merges the `pubspec.yaml` update back into `develop` to ensure both branches remain perfectly aligned.

### 2. Build & Deploy Android (`release_android`)
This job compiles the Flutter application into an Android App Bundle (AAB) and uploads it. It runs automatically after `version_bump` completes.

- **Environment Setup:** Configures Java (Zulu 21.x) and Flutter (using the version defined in `.fvmrc`).
- **Keystore & Variables:** Securely decodes the Android keystore from GitHub Secrets and generates the `android/key.properties` file necessary for app signing. It also injects environment variables into `assets/env/.env`.
- **Build:** Runs `flutter build appbundle` to generate the production-ready AAB file.
- **Deploy:** Uses the `r0adkll/upload-google-play` action to submit the bundle. The release track (beta vs. production) is determined dynamically by whether the workflow runs on `develop` or `master`.

### 3. Build & Deploy iOS (`release_ios`)
This job compiles the application into an iOS App Store Package (IPA) and uploads it to TestFlight. It runs automatically after `version_bump` completes.

- **Environment Setup:** Runs on a macOS runner and initializes the required Flutter version.
- **Apple Signing Certificates:** Extracts the iOS distribution certificate (`.p12`) and provisioning profile from GitHub Secrets. It creates a temporary macOS keychain, securely installs the certificates, and extracts the `TEAM_ID` and `PROFILE_NAME` dynamically.
- **Environment Injection:** Creates the `assets/env/.env` file.
- **Build & Sign:** Modifies Xcode project files (`project.pbxproj`) on the fly to disable automatic code signing in favor of explicit manual signing. It creates an `ExportOptions.plist` mapped to the specific provisioning profile, then executes `flutter build ipa`.
- **Deploy:** Uses the `apple-actions/upload-testflight-build` action to push the resulting `.ipa` file using the App Store Connect API keys provided in the repository secrets.
