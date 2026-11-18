<p align="center">
  <img src="screenshots/icon.png" width="128" alt="Droid Station 5 icon">
</p>

<h1 align="center">Droid Station 5</h1>

<p align="center">
  Use the apps of your Android phone on a PS5, with the DualSense.<br>
  A PS5 homebrew app by <b>InsideMatrixDEV</b>.
</p>

<p align="center">
  <img src="screenshots/banner.jpg" alt="Droid Station 5">
</p>

<p align="center">
  <img src="screenshots/home-tv.png" alt="Droid Station 5 - TV mode">
</p>

> **Status: test builds.** The current build is `0.1 test 30`. It is being
> tested on one console (firmware 4.00) with a handful of phones. Expect rough
> edges: what is listed under "New, still being tested" has been tried on a PC
> with a stand-in phone, not yet on a console. The `app/` folder holds the
> built app as it is packaged; the source code will be published here shortly.

## How it works

Droid Station 5 connects to an Android phone over **USB or Wi-Fi** and shows
it on the TV. Nothing is installed on the phone: the console talks to it over
ADB and uses the [scrcpy](https://github.com/Genymobile/scrcpy) server, which
is copied to the phone's temporary folder and removed again.

Three ways to use the phone:

| Mode | What you get |
| --- | --- |
| **TV** | An app opens full screen on the TV, on a display of its own. The phone itself stays free for something else. |
| **Screen** | The phone's own screen, mirrored. |
| **Desktop** | The phone's desktop mode, with apps in windows and the pad as a mouse (where the phone supports it). |

## Features

- The list of every app on the phone, with their **real icons**, favorites
  and recently used apps
- The **phone's sound plays on the TV** (Android 11 or newer)
- The pad as a **finger or a mouse**: sticks, touchpad, scrolling
- An **on-screen keyboard** that types into the app open on the TV
- **Game controls**: put a mark anywhere on the picture and give it a button
  of the pad; place the left stick on the game's stick and the right stick
  where you look around. Saved for each app, and several buttons can be held
  at once
- **Go wireless**: connect once with the cable, then carry on over Wi-Fi
- Circle is Back. When an app is closed with it, the console returns to the
  main menu by itself
- No account and nothing to install on the phone

### New, still being tested

- **Files**: the phone's folders beside the console's, copy either way, and a
  file menu (copy and paste, move, rename, delete, properties)
- **Downloads to the console**: what a web browser downloads while it is open
  on the TV or desktop can be copied or moved to the console by itself
- **Copy a link, download on the console**: copy a link's address in the
  phone's browser and the console offers to download the file itself; the
  phone downloads nothing
- **Notifications on the TV**: a small plate when one arrives and a panel
  with all of them (R3). Only the app's name by default; their text only if
  you turn it on. Apps can be muted
- **Phones used before**: the console remembers them and looks for them over
  Wi-Fi by itself; pick one from the list to connect at once
- **Settings per phone**: favorites, hidden apps, game controls
- **Settings**: one screen for the app, the phones, the display,
  notifications, files, and a developer section (log, video numbers, bit
  rate, frames per second, a test of the console's internet)
- **Hide apps** you do not want in the lists, and bring them back
- **Hold Circle** to go back to the main menu; a video that is playing goes
  on in a small window you can move and resize

## Screenshots

The pictures below are rendered on a PC with demo apps and stand-in icons,
not captured from a console.

| | |
| --- | --- |
| ![All apps](screenshots/all-apps.png) All apps | ![Quick menu](screenshots/quick-menu.png) Quick menu (OPTIONS) |
| ![Game controls](screenshots/game-controls.png) Game controls editor | ![Keyboard](screenshots/keyboard.png) Keyboard |
| ![Screen mode](screenshots/screen-mode.png) Screen mode | ![Desktop mode](screenshots/desktop-mode.png) Desktop mode |

## What you need

- A PS5 that can run homebrew apps (tested on firmware 4.00 with kstuff and
  ShadowMount)
- An Android phone with **USB debugging** turned on (Developer options)
- A USB cable for the first connection

## How to use it

1. Mount `ANDL00000.ffpkg` on the console and start **Droid Station 5**.
2. Connect the phone with the cable and accept the "Allow USB debugging?"
   question on the phone (tick "Always allow from this computer").
3. Pick TV, Screen, Desktop or Files with L1/R1, then an app.
4. OPTIONS opens the quick menu: apps, main menu, pointer, keyboard, game
   controls, notifications, end session.

### Game controls

1. With the game open in TV mode: OPTIONS, then **Game controls**.
2. Move the mark with a stick and press the button that should touch there
   (Cross, Circle, Square, Triangle, L1, R1, L2, R2, the four arrows).
3. Press L3 to place the left stick (move), R3 for the right stick (look).
4. Touchpad click removes the nearest mark. OPTIONS saves, and you play.

## Tested with

| Phone | Android | Notes |
| --- | --- | --- |
| Honor Magic V3 | 16 (MagicOS 10) | USB and Wi-Fi; TV and Screen modes, sound, icons |
| Samsung Galaxy Z Fold4 | 15 (One UI 7) | USB and Wi-Fi; TV and Screen modes; Desktop shows a basic desktop |

Other phones should work when they accept ADB, but have not been tried.

## Known limits

- Desktop mode depends on the phone: some show only a wallpaper. The app's
  own list of apps (Triangle) works over it, and falls back to TV mode.
- Apps that forbid screen capture (banking, some video services) show black.
- Over Wi-Fi the picture follows the quality of your network.
- Game controls are new and have not been tried with many games yet.
- Wi-Fi has to be turned on again with the cable after the phone restarts.
- A copied link that needs the phone's sign-in cannot be downloaded by the
  console.
- A notification opens its app, not the exact conversation, and hiding it on
  the TV leaves it on the phone.

## Credits and license

Droid Station 5 is free software, released under the **GNU General Public
License, version 3 or later**.

- [scrcpy](https://github.com/Genymobile/scrcpy) by Genymobile (Apache
  License 2.0): the server that runs on the phone, and the protocol
- [FFmpeg](https://ffmpeg.org/) (LGPL/GPL): video decoding
- [curl](https://curl.se/) (curl license) with [OpenSSL](https://www.openssl.org/)
  (Apache License 2.0): the console's own downloads; Mozilla's list of
  certificate authorities (MPL 2.0)
- Space Grotesk and the other fonts, under their own licenses

Not affiliated with Sony Interactive Entertainment or Google. "PlayStation"
and "PS5" are trademarks of Sony Interactive Entertainment Inc.; "Android" is
a trademark of Google LLC. Use it with your own phone.

## Download

Get the latest build from the [Releases](../../releases) page:

- `ANDL00000.ffpkg` - the image to mount on the console
- `DroidStation5-app.zip` - the same app as a plain folder
