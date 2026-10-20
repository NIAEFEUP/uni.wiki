Welcome! This guide walks you through setting up `uni` on your local machine.

Choose the instructions for your operating system. Linux and macOS contributors should use FVM so the project uses its pinned Flutter version. On Windows, the recommended setup uses VS Code to install Flutter.

## Linux and macOS

### 1. Install Git, VS Code, and Flutter support

Install [Git](https://git-scm.com/downloads) and [Visual Studio Code](https://code.visualstudio.com/). In VS Code, install the official **Flutter** extension by Dart Code. Install the Dart extension too if VS Code prompts you.

### 2. Install FVM

Open a terminal and run:

```bash
curl -fsSL https://fvm.app/install.sh | bash
```

Close and reopen your terminal, then check that FVM is available:

```bash
fvm --version
```

### 3. Install Android tools

If you want to develop or run the Android app, install [Android Studio](https://developer.android.com/studio). Open it and complete the setup wizard. In **Tools > SDK Manager**, make sure an Android SDK platform is installed. In **SDK Tools**, install **Android SDK Command-line Tools**, **Android SDK Build-Tools**, **Android SDK Platform-Tools**, and **Android Emulator** if you plan to use an emulator.

You can run the app on an emulator or a physical Android device. Create and start an emulator in Android Studio's **Device Manager**, or connect a phone with **Developer options** and **USB debugging** enabled.

### 4. Install iOS tools (macOS only)

To build or run the iOS app, install [Xcode](https://developer.apple.com/xcode/) from the Mac App Store.

Set up the Xcode command-line tools:

```bash
sudo sh -c 'xcode-select -s /Applications/Xcode.app/Contents/Developer && xcodebuild -runFirstLaunch'
```

Agree to the Xcode license:

```bash
sudo xcodebuild -license
```

Download iOS platform support and the latest simulator runtimes:

```bash
xcodebuild -downloadPlatform iOS
```

On Apple Silicon Macs, install Rosetta 2 if needed:

```bash
sudo softwareupdate --install-rosetta --agree-to-license
```

Install [CocoaPods](https://guides.cocoapods.org/using/getting-started.html#installation) to install the iOS project dependencies.

## Windows

### 1. Install Git and VS Code

Install [Git for Windows](https://git-scm.com/download/win) and [Visual Studio Code](https://code.visualstudio.com/).

In VS Code, open **Extensions**, search for **Flutter**, and install the official Flutter extension by Dart Code. Install the Dart extension too if VS Code prompts you.

### 2. Install Flutter from VS Code

1. Open the Command Palette with **Ctrl+Shift+P**.
2. Type **Flutter: New Project** and select it.
3. If VS Code says that it cannot find the Flutter SDK, select **Download SDK**.
4. Choose a short folder path without spaces, for example `C:\src\flutter`, then select **Clone Flutter**.
5. When the download finishes, select **Add SDK to PATH** if VS Code offers that option.
6. Close and reopen VS Code so its terminal can find Flutter.

Check that Flutter is available:

```powershell
flutter --version
```

This project's current Flutter version is in the `.fvmrc` file. The VS Code installer installs the current stable Flutter SDK. If you need the exact pinned version, follow Flutter's [Windows installation guide](https://docs.flutter.dev/install/manual) to install that SDK version.

### 3. Install Android tools

Install [Android Studio](https://developer.android.com/studio) and complete its setup wizard. In **Tools > SDK Manager**, make sure an Android SDK platform is installed. In **SDK Tools**, install **Android SDK Command-line Tools**, **Android SDK Build-Tools**, **Android SDK Platform-Tools**, and **Android Emulator** if you plan to use an emulator.

You can run the app on an emulator or a physical Android device. Create and start an emulator in Android Studio's **Device Manager**, or connect a phone with **Developer options** and **USB debugging** enabled.

## Project Setup

### 1. Clone the repository

In VS Code, open the Command Palette with **Ctrl+Shift+P** (macOS: **Cmd+Shift+P**), choose **Git: Clone**, and enter:

```text
https://github.com/NIAEFEUP/uni.git
```

Choose where to save the project, then open the cloned `uni` folder in VS Code.

### 2. Install the project's Flutter version and dependencies

Open a terminal at the top-level `uni` folder (the folder containing `.fvmrc`).

On Linux or macOS, install and select the Flutter version pinned by the project:

```bash
fvm use
fvm flutter --version
fvm flutter doctor -v
fvm flutter pub get
```

On Windows, use the Flutter SDK installed through VS Code:

```powershell
flutter doctor -v
flutter pub get
```

If you are using Android, accept the Android SDK licenses when Flutter asks you to. You can also run the command for your operating system yourself. On Linux or macOS:

```bash
fvm flutter doctor --android-licenses
```

On Windows:

```powershell
flutter doctor --android-licenses
```

All app code lives in `packages/uni_app`, which is where you will do most of your work. The repository's top-level folder is the Dart workspace, so run `pub get` there.

### 3. Install iOS dependencies (macOS only)

If you are developing for iOS, install the CocoaPods dependencies:

```bash
cd packages/uni_app/ios
pod install
```

## You're Ready to Go!

You should now be able to run the app. See the [[Running the App]] guide for next steps.

## Alternative Setup: Using Nix

If you use Linux or macOS and are already familiar with [Nix](https://nixos.org/), you can use it to create a reproducible development environment.

1. Install Nix using the [official installation guide](https://nixos.org/download.html).
2. From the repository's top-level folder, run `nix develop`. The first run downloads the dependencies defined in `flake.nix` and may take a while.
3. Continue with the **Project Setup** section above. The Nix shell provides the Flutter version and other tools required by the project.
