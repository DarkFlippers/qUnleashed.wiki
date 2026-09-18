# Getting Started

Install the app, connect a Flipper Zero for the first time, and see what works on your platform.

## 1. Install

Every release on [GitHub Releases](https://github.com/DarkFlippers/qUnleashed/releases) carries one file per platform. `beta-*` is the release channel, `dev-*` is a pre-release.

| Platform | File | How to install |
|---|---|---|
| Android | `qunleashed_<ver>_android_arm64-v8a.apk` | Most phones. Open the APK and allow installing from this source. `armeabi-v7a` is for old 32-bit phones, `x86_64` for emulators and Chromebooks, `universal` contains all three and is bigger. |
| iOS | `qunleashed_<ver>_ios_arm64.ipa` | The app is not on the App Store and the IPA is not signed. Sideload it with your own Apple ID using AltStore, Sideloadly or a similar tool. |
| macOS | `qunleashed_<ver>_macos_universal.dmg` | Drag `qUnleashed.app` to Applications. The build is not signed or notarized, so macOS says the app is damaged. Clear the quarantine flag once, then open it: |
| Windows | `qunleashed_<ver>_windows_x64.exe` | Single-file launcher: run it, it unpacks itself into the temp folder and starts. SmartScreen warns about an unknown publisher: More info → Run anyway. `*_windows_x64_raw.zip` is the same build as a folder for those who prefer a portable copy: unzip and run `qunleashed.exe`. |
| Linux | `qunleashed_<ver>_linux_x64` | Single-file executable: `chmod +x`, run. Needs GTK 3 and `libayatana-appindicator3` installed. |

macOS, after copying the app to Applications:

```sh
sudo xattr -dr com.apple.quarantine "/Applications/qUnleashed.app"
open "/Applications/qUnleashed.app"
```

Linux, to use a USB cable, your user needs access to the serial port the Flipper creates (`/dev/ttyACM0`). Add yourself to the group that owns it and log in again:

```sh
sudo usermod -aG dialout "$USER"   # Debian, Ubuntu, Fedora
sudo usermod -aG uucp "$USER"      # Arch
```

## 2. Prepare the Flipper

- **Bluetooth:** on the Flipper go to **Settings → Bluetooth** and turn it on. The first connection shows a pairing request with a PIN on the Flipper screen.
- **USB:** plug in the cable and leave the Flipper on the main menu. An app that takes over the USB port must be closed first, see below.
- **Firmware:** any recent firmware works. Unleashed unlocks the extra features, such as GPS and internet sharing.

### USB tools and Bluetooth tools on the Flipper

The Flipper has one USB port and one Bluetooth radio. A Flipper app that takes over one of them cuts the link running through it; the other link is not affected. So pick the connection that leaves the port you need free:

| You want to use on the Flipper | Connect qUnleashed over |
|---|---|
| Bad USB, USB-UART bridge, U2F, mass storage, USB keyboard or remote | Bluetooth |
| BadKB in Bluetooth mode, Bluetooth spam apps, Bluetooth keyboard or remote | USB |

Opening one of these apps over the link it needs drops the connection. The Flipper is back once you leave the app, and qUnleashed reconnects by itself if auto-connect is on in **Settings → Device**.

## 3. Connect for the first time

1. Open the app. The home screen shows the device card in the **No device** state with a **Search** row.

   <p align="center">
     <img src="images/getting-started/02-no-device.png" alt="Home screen, no device connected" width="26%">
     <img src="images/getting-started/02-no-device-wide.png" alt="Home screen on a wide window" width="72%">
   </p>

2. Tap **Search**. The **Select device** dialog scans for Flippers over Bluetooth; a Flipper on a USB cable appears in the same list as soon as it is plugged in.
   The list shows only Flippers. **Can't find my device** shows every Bluetooth device around, **Show only devices** brings the filter back.

   <p align="center"><img src="images/getting-started/03-select-device.png" alt="Select device dialog with the same Flipper found over Bluetooth and over USB" width="40%"></p>

3. Tap your Flipper.
   - Over Bluetooth: confirm the pairing request on the Flipper and enter the PIN it shows into the system prompt on the phone or computer.
   - Over USB on Android: allow the USB access prompt from the system.
4. The card goes **Connecting → Connected → Syncing → Synced** and shows the firmware version, battery and storage.

   <p align="center">
     <img src="images/getting-started/05-connected.png" alt="Device card after the first connection" width="26%">
     <img src="images/getting-started/05-connected-wide.png" alt="Device card on a wide window" width="72%">
   </p>

The device is now remembered. Next time it is listed right under **Search**: tap it to connect, tap ✕ to **Forget** it. Automatic connection on start and on plug-in is set in **Settings → Device**.

If the connection fails, the app shows a dialog that names the cause: pairing out of date, pairing not completed, Bluetooth unavailable, too many paired devices, device not reachable. Each one is explained in [[Error Codes]] together with the fix.

The prompts that appear along the way, and what each one is for, are listed on [[Permissions]].

## 4. Where your files are

Everything the app stores is in **`Documents/qUnleashed`**: on Android the shared Documents folder, on desktop your user Documents, on iOS the app's Documents folder visible in the Files app. Each Flipper gets its own folder under `Devices/`. Details are on the [[Archive]] and [[Settings]] pages.

## 5. What works where

| | Android | iOS | macOS | Windows | Linux |
|---|:-:|:-:|:-:|:-:|:-:|
| Bluetooth | ✓ | ✓ | ✓ | ✓ | ✓ |
| USB cable | ✓ | X | ✓ | ✓ | ✓ |
| Repair from DFU mode (USB) | ✓ | X | ✓ | ✓ | ✓ |
| Command line (USB) | ✓ | X | ✓ | ✓ | ✓ |
| Link kept in the background | ✓ | ✓ | — | — | — |
| Home screen widget | ✓ | X | X | X | X |
| Building apps from source on the Flibler server | ✓ | ✓ | ✓ | ✓ | ✓ |
| Building apps from source on this machine (Flibler) | X | X | ✓ | ✓ | ✓ |

iOS is Bluetooth-only because Apple does not expose USB serial to apps.

**Link kept in the background** means the connection, and with it the internet and GPS the app proxies to the Flipper, keeps working after you switch to another app or lock the screen. On Android a foreground service with a status notification does that. iOS has no such service: the app hangs the link on the system's Bluetooth background task, which keeps the connection and the proxying alive without any notification and in practice holds up even better than the Android service, but it is still in beta. On desktop nothing is suspended, so there is nothing to keep alive.

**Building apps from source** works everywhere through the Flibler build server. Desktop can also build locally with its own toolchain, see [[Apps]].

**Next:** [[Connection]] for known devices, several Flippers at once and auto-connect.
