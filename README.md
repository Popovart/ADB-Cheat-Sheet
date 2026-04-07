# ADB Cheat Sheet

This document provides quick ADB commands for checking connected devices, installing or uninstalling apps on a specific device, and finding where Android deployed the app.

## Check connected devices

```bash
adb devices
```

- Lists connected emulators and physical devices.

```bash
adb devices -l
```

- Shows the device serial, model, transport id, and more details.

```bash
adb -s SERIAL get-state
```

- Returns the state of a specific device: `device`, `offline`, or `unauthorized`.

```bash
adb -s SERIAL shell getprop ro.product.model
```

- Prints the model name for the selected device.

Notes:
- Use `SERIAL` from `adb devices -l`.
- If more than one device is connected, add `-s SERIAL` to every command.
- Quick shortcuts: `adb -d` targets the only USB device, `adb -e` targets the only emulator.

## List installed packages on a specific device

```bash
adb -s SERIAL shell pm list packages
```

- Lists all installed package names on the selected device.

```bash
adb -s SERIAL shell pm list packages -3
```

- Lists only third-party apps.

```bash
adb -s SERIAL shell pm list packages | grep example
```

- Filters packages by part of the package name.

## Install an APK on a specific device

```bash
adb -s SERIAL install app-release.apk
```

- Installs the APK on the selected device.

```bash
adb -s SERIAL install -r app-release.apk
```

- Reinstalls the app while keeping app data if the package/signature matches.

```bash
adb -s SERIAL install -r -t -g app-debug.apk
```

- Reinstalls a test/debug APK and grants all runtime permissions.

```bash
adb -s SERIAL install-multiple base.apk split_config.arm64_v8a.apk split_config.xxhdpi.apk
```

- Installs split APKs generated from an Android App Bundle.

Notes:
- Replace `app-release.apk` with the path to your local APK file.
- `-r` replaces the existing app, `-t` allows test packages, `-g` grants runtime permissions.
- If your deployment produces split APKs, use `install-multiple` instead of `install`.

## Uninstall an app from a specific device

```bash
adb -s SERIAL uninstall com.example.app
```

- Uninstalls the app and removes its data.

```bash
adb -s SERIAL uninstall -k com.example.app
```

- Uninstalls the app but keeps the data and cache directories.

```bash
adb -s SERIAL shell pm clear com.example.app
```

- Keeps the app installed but clears its data.

## Find where the deployed app lives on the device

```bash
adb -s SERIAL shell pm path com.example.app
```

- Prints the installed APK path for the package.

Example output:

```text
package:/data/app/~~abc123==/com.example.app-xyz456==/base.apk
```

```bash
adb -s SERIAL shell pm list packages -f com.example.app
```

- Shows the package name together with the APK path.

```bash
adb -s SERIAL shell dumpsys package com.example.app | grep -E "codePath|resourcePath"
```

- Shows the code path and resource path registered by Package Manager.

Notes:
- On modern Android, the main installed APK is usually under `/data/app/.../base.apk`.
- If the app uses split APKs, `pm path` can return multiple files: `base.apk` and one or more `split_config...apk`.
- Reading the APK path usually does not require root.

## Find the app data folders

```bash
adb -s SERIAL shell run-as com.example.app pwd
```

- Prints the internal app directory for a debuggable build.

```bash
adb -s SERIAL shell run-as com.example.app ls -la
```

- Lists files inside the app sandbox for a debuggable build.

```bash
adb -s SERIAL shell ls -la /storage/emulated/0/Android/data/com.example.app
```

- Lists the app's external storage files if present and accessible.

Notes:
- Internal app data is usually under `/data/user/0/com.example.app/` or `/data/data/com.example.app/`.
- `run-as` works only for debuggable apps.
- Without root or `run-as`, private internal files usually cannot be inspected directly.

## Common flow

```bash
adb devices -l
adb -s SERIAL uninstall com.example.app
adb -s SERIAL install -r path/to/app-release.apk
adb -s SERIAL shell pm path com.example.app
```

- Typical flow: identify the device, deploy to that exact serial, then verify where Android installed the APK.
