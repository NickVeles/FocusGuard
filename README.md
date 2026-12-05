# Focus Guard

A small Android app (Kotlin) that puts a full-screen "think twice" warning in front of the apps you pick, so opening them becomes a deliberate choice instead of a reflex.

When you start a **trigger app**, Focus Guard shows your own warning message and today's usage of that app. You then choose to **open it anyway** (after a short forced pause) or **close it / jump to a productivity app** instead.

> Personal-use project. It has no network access, no accounts, and no analytics. Everything stays on the device.

---

## Features

- **Trigger apps**: pick any number of installed apps to guard.
- **Custom warning message**: your own text, with a sensible default when left empty.
- **Redirect app**: optionally send yourself to a productivity app instead of just closing the trigger app. A **None** button clears it.
- **Full-screen warning** with:
  - a large, bold **WAIT!** heading,
  - your warning message,
  - **"You used this app for Xh Ym Zs today."** (time in bold, counted since local midnight),
  - two equal-sized buttons: **Open anyway** and **Close** (or **Open \<redirect app\>**).
- **5-second reading delay**: *Open anyway* is disabled with a visible countdown for the first 5 seconds.
- **Quiet period**: after you choose *Open anyway*, that app does not warn again while you keep using it, or return to it, within a configurable number of minutes (1-30, default 10).
- **Master switch**: turn Focus Guard on or off without touching your trigger list or uninstalling.
- **Dark theme** throughout.

## How it works

Android has no API that lets a normal app intercept another app's launch. Focus Guard therefore uses an **Accessibility Service** that listens only for *window-state-changed* events (an app coming to the foreground). When the foreground app is a trigger app, the service starts `WarningActivity` on top of it.

Accessibility services are exempt from Android's background-activity-launch restrictions, which is what makes launching the warning from the service possible.

```
Foreground app changes
        │
        ▼
 WarningService (AccessibilityService)
        │  ignores: own windows, System UI, system dialogs, keyboards
        │
        ├─ not a trigger app ───────────────► stop timing the previous app
        │
        └─ trigger app
              ├─ already approved & recently used ─► no warning, keep timing
              └─ otherwise ─► WarningActivity (full screen)
                                 ├─ Open anyway ─► approve app, start timing
                                 └─ Close / Open <redirect> ─► Home / redirect app
```

### What counts as "started" vs. "already open"

Android does not tell a third-party app whether a foreground change is a fresh start or a switch back to an app sitting in Recents. Focus Guard approximates it:

- Choosing **Open anyway** marks the app as *in use*.
- Leaving and returning to it within the **minutes between warnings** setting does **not** warn again.
- Being away longer than that, or choosing **Close**, means the next open **does** warn.

Consequence: reopening a trigger app from its launcher icon within the quiet period is indistinguishable from switching back to it, so it will not warn either.

### How usage time is measured

Time is counted from the same accessibility events, per trigger app, since local midnight:

- Only time **after** you choose *Open anyway* is counted. The warning screen itself is not.
- Timing pauses when the screen turns off and resumes after unlock.
- Timing is off while Focus Guard is switched off.
- Totals reset at midnight and start from when the service was first enabled. Usage before that is unknown.
- Because it is event-based, it is an estimate rather than system-grade accounting (e.g. background audio or a killed service are not captured).

## Requirements

| Item | Version |
|------|---------|
| Android device / emulator | Android 8.0+ (API 26) |
| Android Studio | A recent stable release |
| JDK | 17 |
| Gradle | 8.9 (wrapper included) |
| Android Gradle Plugin | 8.7.3 |
| Kotlin | 2.0.21 |
| Compile / target SDK | 35 |

There are **no third-party dependencies**; the app uses only the Android platform APIs and the platform (Material) theme.

## Build and run

1. Open the project folder in Android Studio and let Gradle sync.
2. Run the `app` configuration on a device or emulator, or from the command line:

   ```bash
   ./gradlew assembleDebug
   # APK: app/build/outputs/apk/debug/app-debug.apk
   ```

## Setup on the device

1. Open **Focus Guard**.
2. Tap **Open accessibility settings** and enable **Focus Guard** (usually under *Installed apps* or *Downloaded apps*).
   - On Android 13+, a sideloaded app may be greyed out. Go to **Settings → Apps → Focus Guard → ⋮ → Allow restricted settings**, then try again.
3. Back in the app, set your options and make sure the **Focus Guard enabled** switch is on.

## Using the app

| Setting | What it does |
|---------|--------------|
| **Focus Guard enabled** | Master switch. Off = no warnings, no timing. Settings are kept. |
| **Warning message** | Text shown on the warning screen. Empty uses the default. Saved as you type. |
| **Trigger apps** | Multi-select list of launchable apps to guard. |
| **Redirect app** | The app opened by the second button. **None** makes it a plain *Close* (goes to the home screen). |
| **Minutes between warnings** | 1-30, digits only. How long you can be away from an approved trigger app before it warns again. Invalid values are never saved. |

**On the warning screen**

- **Open anyway**: enabled after 5 seconds; reveals the app underneath.
- **Close / Open \<redirect\>**: goes Home, or launches the redirect app. The Back button does the same.
- Leaving the screen any other way (Home, Recents, screen off) simply dismisses the warning.

## Permissions and privacy

- **Accessibility service** (`BIND_ACCESSIBILITY_SERVICE`): required to detect which app is in the foreground. Android shows a generic "full control" notice for any accessibility service; this one is configured with `canRetrieveWindowContent="false"` and listens to `typeWindowStateChanged` only. It cannot read screen content, perform gestures, or capture keystrokes.
- **Package visibility** (`<queries>` for launcher apps): lets the app list and launch apps that have a launcher icon.
- **No `INTERNET` permission**, no backups (`allowBackup="false"`), and no data leaves the device. Settings and usage totals are stored in the app's private `SharedPreferences`.

## Project structure

```
app/src/main/
├── AndroidManifest.xml
├── java/com/example/focusguard/
│   ├── MainActivity.kt      Settings screen (switch, message, apps, minutes)
│   ├── WarningService.kt    Accessibility service: detects trigger apps, launches warning
│   ├── WarningActivity.kt   Full-screen warning UI, countdown, open/close/redirect logic
│   ├── Guard.kt             In-memory state: approved apps, quiet-period logic, duplicate-warning guard
│   ├── Usage.kt             Per-app daily usage timer
│   └── Prefs.kt             SharedPreferences wrapper and defaults
└── res/
    ├── xml/accessibility_config.xml
    └── values/{strings,themes}.xml
```

## Configuration constants

| What | Where |
|------|-------|
| Default warning text | `Prefs.DEFAULT_WARNING` |
| Minutes-between-warnings range and default | `Prefs.MIN_REWARN_MINUTES`, `MAX_REWARN_MINUTES`, `DEFAULT_REWARN_MINUTES` |
| Open-anyway delay (5 s) | `WarningActivity.OPEN_DELAY_MS` |
| Ignored system packages | `WarningService.onAccessibilityEvent` |

## Known limitations

- The warning appears **after** the trigger app has started; it cannot block the launch itself. With the full-screen warning the app is covered immediately, but you may see it flash briefly first.
- "Started" vs. "switched back" is approximated by the quiet period (see above).
- If a trigger app is also set as the redirect app, the redirect is ignored for that app and *Close* goes Home.
- The accessibility service must stay enabled. Some manufacturers' battery optimizers kill accessibility services; exempt Focus Guard if warnings stop appearing.
- Not intended for Play Store distribution as-is: it uses the default package name, has no launcher icon of its own, and no release signing configuration.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Service toggle is greyed out | Allow restricted settings (see *Setup*). |
| No warning appears | Check the master switch, that the app is in the trigger list, that the accessibility service shows **ON** in the app, and that you aren't within the quiet period for that app. |
| Warning stopped appearing after a while | Disable battery optimization for Focus Guard and re-enable the accessibility service. |
| Build error about a missing style | Make sure `res/values/themes.xml` defines `AppTheme` and that the manifest only references styles defined there. |

## License
[Apache License Version 2.0](./LICENSE)
