The app code lives in `packages/uni_app`. Almost everything you do will happen inside this folder.

## Option 1: Running via VS Code (Recommended)

Since you set up VS Code with the Flutter extensions, this is the easiest way to work.

### 1. Open the Project

Open the repository root folder in VS Code.

### 2. Select Your Device

Look at the bottom right corner of the VS Code window. You should see something like No Device or the name of a connected device (e.g., Android SDK built for x86 or iPhone 14).

- Click it to open the device command palette.

- Select the simulator/emulator you want to launch. _Note: If you don't see any emulators, you might need to create one in Android Studio or Xcode first._

### 3. Start Debugging

- Open `packages/uni_app/lib/main.dart`.

- Press **F5** or go to the **Run and Debug** tab on the left sidebar and click the green "Play" button.

- The first build might take a few minutes (it has to compile a lot of native code). Be patient!

### 4. Hot Reload

Once the app is running, if you make a change to the code and hit Save (Ctrl+S / Cmd+S), VS Code will perform a "Hot Reload." This updates the app almost instantly without restarting it.

## Option 2: Running via Terminal

1. **Navigate to the app package:** You must be in the uni_app directory, not the root of the repo.

```bash
cd packages/uni_app
```

2. **Check connected devices:**

```bash
flutter devices
```

This will list the Device IDs of available simulators or phones.

3. **Run the app:**

```bash
flutter run
```

If you have multiple devices connected, you might need to specify one:

```bash
flutter run -d <DeviceId>
```

If you want to fill the app with mock data use:

### mock schedule

```dartvm
flutter run --dart-define=MOCK_SCHEDULE=true
```

### mock exams

```dartvm
flutter run --dart-define=MOCK_EXAMS=true
```

### mock both

```dartvm
flutter run --dart-define=MOCK_SCHEDULE=true --dart-define=MOCK_EXAMS=true
```

4. **Terminal Controls:** Once running, the terminal becomes your controller:

- `r`: Hot Reload (small changes).
- `R`: Hot Restart (restarts the app state).
- `q`: Quit.

## Physical Devices vs. Emulators

### Using an Emulator/Simulator

- **Android:** You can create and manage these via the "Virtual Device Manager" in Android Studio.
- **iOS:** You get the iOS Simulator automatically when you install Xcode. You can open it via Spotlight search (`Simulator.app`).

### Using a Physical Device

Real devices are much faster and better for testing touch gestures.

- **Android:**
    - Enable "Developer Options" on your phone (tap Build Number in settings 7 times).
    - Enable "USB Debugging".
    - Plug it in. You might get a popup on your phone asking to trust the computer.