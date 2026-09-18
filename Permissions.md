# Permissions

What the app asks for, when the prompt appears, and why. Each permission is tied to one feature: nothing is collected in the background and nothing leaves the phone except what you send to the Flipper or to the firmware and apps servers you already use.

## Android

| Permission | When it is asked | What it is for |
|---|---|---|
| Nearby devices (Bluetooth) | When the **Select device** dialog opens | Scan for the Flipper and connect to it |
| All files access | At first launch | Read and write the archive in the shared `Documents/qUnleashed` folder, see [Why the files live in Documents](#why-the-files-live-in-documents) |
| Notifications | At launch, and again when the background link starts (Android 13+) | Firmware and app release notifications, and the permanent "background link" notification Android requires from a service that keeps a Bluetooth connection alive |
| Battery optimization exemption | Once, when the background link starts | Stops Android from suspending the app and dropping the Bluetooth link while the screen is off. You can decline; the link then survives only as long as the system lets it |
| Location | The first time the Saved Locations map opens, or the first time a Flipper app asks for GPS | Your position on the map; phone GPS for Flipper apps that request it |
| USB device access | System prompt every time a Flipper is plugged in | Talk to the Flipper over the cable, and re-flash it in DFU mode |

## iOS

| Permission | When it is asked | What it is for |
|---|---|---|
| Bluetooth | When the **Select device** dialog opens | Scan for the Flipper and connect to it. iOS keeps the link alive in the background through the Bluetooth background mode |
| Location, While Using | The first time the Saved Locations map opens, or the first time a Flipper app asks for GPS | Your position on the map; phone GPS for Flipper apps |
| Location, Always | After a Flipper app asks for GPS | Keeps sending the position to the Flipper while the app is in the background |
| Notifications | At launch | Firmware and app release notifications |
| Photos, add only | When you save a Flipper screenshot | Put the screenshot in the photo library |

## macOS, Windows, Linux

| Permission | When it is asked | What it is for |
|---|---|---|
| Bluetooth (macOS) | When the **Select device** dialog opens | Scan for the Flipper and connect to it |
| Location | At launch, where the system has a location prompt | Your position on the map; GPS for Flipper apps. Asked early so that neither the map nor a Flipper waiting for a fix has to wait for the prompt |
| Notifications (macOS) | At launch | Firmware and app release notifications |
| Serial port (Linux) | No prompt: your user must be in the group that owns `/dev/ttyACM*`, see [[Getting Started]] | Talk to the Flipper over the cable |

## Why the files live in Documents

The archive, downloaded firmware, app builds and the infrared library are kept in **`Documents/qUnleashed`**, not in the app's private storage. Two reasons:

- **Simplicity.** The folder is visible to any file manager. You can open a key in another program, copy it to a computer, put the folder under a backup or a sync client.
- **Reliability.** On Android and desktop the folder does not belong to the app. Uninstalling or reinstalling qUnleashed leaves every key in place, and a fresh install picks them up again.

That is what the *All files access* permission on Android is for. Without it the app cannot reach the shared Documents folder on Android 11 and newer.

On iOS the folder is inside the app's container. It is visible in the Files app under **On My iPhone → qUnleashed** and can be copied out from there, but iOS deletes it together with the app. Copy the folder or keep an iCloud backup before removing the app.

## Why location is asked ahead of time

The answer to the location prompt is remembered by the system, so the app asks for it as early as it can rather than in the middle of an action. On desktop that is at launch. On a phone it is the first time the map opens or the first time a Flipper app asks for a fix; from then on the Saved Locations map shows your position at once, and a Flipper app that requests GPS gets it without a prompt in between.

On iOS the app additionally asks for *Always* once a Flipper app has requested GPS: without it iOS stops delivering the position as soon as the app goes to the background, and the Flipper app loses its fix.
