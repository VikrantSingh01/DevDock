# DevDock

**Developer shortcuts, tools, and workflow hacks for iOS & Android engineers on macOS.**

A curated collection of lightweight, zero-dependency productivity tools built for mobile developers. Each tool solves a real, everyday pain point — no bloat, no frameworks, just scripts that work.

---

## Tools

| Tool | Platform | What It Does |
|---|---|---|
| [Android Emulator Dock App](#-android-emulator-dock-app) | Android | Launch the Android emulator from your Mac Dock in one click |
| *More coming soon...* | iOS / Android | |

---

## Android Emulator Dock App

**One-click Android Emulator from your Mac Dock. No Android Studio window required.**

Stop digging through Android Studio menus just to boot an emulator. This tool wraps your Android Virtual Device into a native macOS `.app` that lives in your Dock — click it, and your emulator starts. That's it.

### The Problem

Every time you need the Android emulator, you:

1. Open Android Studio
2. Wait for it to fully load
3. Navigate to Device Manager
4. Find your AVD and click "Play"
5. Wait some more

**That's 4 steps too many.**

### The Solution

A native macOS app bundle that launches your emulator directly:

```
Android Emulator.app/
├── Contents/
│   ├── Info.plist              # macOS app metadata
│   ├── MacOS/
│   │   └── launch             # Shell script launcher
│   └── Resources/
│       └── AppIcon.icns       # Dock icon
```

### Quick Install

**Prerequisites:**
- macOS 10.15+
- Android SDK installed (via Android Studio)
- At least one AVD created (API 30+)

**Automated setup:**

```bash
cd android-emulator-dock
chmod +x install.sh
./install.sh
```

The installer will auto-detect your SDK path, list your AVDs, and build the app.

**Then pin it:**
- Open from `/Applications` or Spotlight (`Cmd + Space` → "Android Emulator")
- Right-click Dock icon → **Options** → **Keep in Dock**

### How It Works

The launch script does three things:

**1. Sets up the environment**

macOS `.app` bundles launch with a minimal shell — your `.zshrc` exports don't apply. Without this, the emulator throws:

> *"Could not automatically detect an ADB binary"*

The script explicitly exports SDK paths:

```bash
export ANDROID_HOME="$ANDROID_SDK"
export ANDROID_SDK_ROOT="$ANDROID_SDK"
export PATH="$ANDROID_SDK/platform-tools:$ANDROID_SDK/emulator:$PATH"
```

**2. Prevents duplicate instances**

Checks if the emulator is already running and shows a dialog instead of launching a second one.

**3. Launches the emulator**

Boots the AVD directly using the `emulator` CLI — no Android Studio dependency at runtime.

### Customization

| What | How |
|---|---|
| **Change AVD** | Edit `AVD_NAME` in the launch script |
| **Custom icon** | Replace `AppIcon.icns` in Resources, then run `killall Dock` |
| **Enable snapshots** | Remove `-no-snapshot-load` from the launch script |

### Troubleshooting

| Issue | Fix |
|---|---|
| "ADB binary not found" | Run `sdkmanager --install "platform-tools"` |
| App blocked by Gatekeeper | System Settings → Privacy & Security → "Open Anyway" |
| Emulator binary not found | Verify SDK path: `echo $ANDROID_HOME` |
| Icon not updating | Run `killall Dock` to refresh |

### Uninstall

```bash
rm -rf "/Applications/Android Emulator.app"
```

No leftover configs, no background services.

---

## Philosophy

- **Zero dependencies** — everything is shell scripts and native macOS formats
- **No background processes** — tools run only when you invoke them
- **One pain point per tool** — each tool solves exactly one thing well
- **Copy-paste friendly** — every tool can be set up in under 2 minutes

---

## Contributing

Have a workflow hack that saves you time? Open a PR. The best tools are the ones born from real frustration.

---

## License

MIT — use it, modify it, share it.
