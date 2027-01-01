<p align="center">
  <img src="screenshots/icon.png" width="128" alt="Droid Station 5 icon">
</p>

<h1 align="center">Droid Station 5</h1>

<p align="center">
  Your Android phone, on your PS5, with the DualSense in your hands.<br>
  A PS5 homebrew app by <b>InsideMatrixDEV</b>.
</p>

<p align="center">
  <img src="screenshots/banner.jpg" alt="Droid Station 5">
</p>

## So, what is this?

I wanted to open the apps of my phone on the big screen without buying
anything, without casting, and without installing some weird companion app on
the phone. So I made this.

You plug your Android phone into the PS5 (or connect it over Wi-Fi), and the
console shows you all your apps. Pick one and it opens on the TV, full
screen, and you drive it with the controller. Thats basically it. Nothing
gets installed on the phone, no account, no cloud in the middle.

It is still a **test build** (`0.1 test 40` right now) and I push new ones
pretty often, so if you try it today you will probably find something
different next week. Some things below are rock solid, some are fresh out of
the oven. I tell you which is which, no surprises.

This one is the biggest update so far: a new home, a desktop made from zero,
themes, your own background. The full list is in the
[release notes](../../releases).

## Three ways to use your phone

**TV mode** is the one I use the most. The app opens on a screen of its own
on the TV, in 1080p, while your phone stays free. You can watch something on
the TV and keep texting on the phone, they dont get in each others way.

**Screen mirror** is the classic one: what you see on the phone, you see on
the TV.

**Desktop mode** got rebuilt from zero. Your apps open in windows, with a dock
at the bottom and a menu with all of them, and the controller moves the
pointer. Before, it was the phone's own desktop mode and it depended alot on
the phone: of the ones I tested only Samsung worked. Now the console draws it,
so the phone doesnt need a desktop of its own anymore. One thing to know: only
the window in front is live, the others show their last frame.

## What it can do

- **A home made for the TV.** All your apps with their real icons, in one big
  row or in a grid, favorites and recent ones first. You can search them, jump
  by letter, and hide the ones you dont want to see.
- **Make it yours.** Six themes, eight accent colors, the shape and the size of
  the icons, where the bar and the clock go. And your own picture as
  background, from the phone, the console or a USB drive.
- **A bar with everything close.** What the phone is playing with its buttons,
  the sound, the phone's screen off, notifications, downloads, files and
  settings.
- **The phone's sound comes out of the TV** (Android 11 or newer). And if
  you want it back on the phone, it is one press away.
- **The controller is your finger.** Or a mouse pointer, you choose. There
  is also an on-screen keyboard that types straight into the app.
- **Picture-in-picture.** A video that is playing keeps going in a small
  window when you go back to the main menu, with its own controls right under
  it. Only for apps that are actually playing something.
- **Game controls.** Open a touch game, put marks on the buttons you see on
  screen and give each one a button of the controller, sticks included. It
  is saved for every game, and you can export it to a file and use it with
  another phone. I have not tried it with many games yet, so tell me how it
  goes.
- **Go wireless.** Connect with the cable once, then unplug and carry on over
  Wi-Fi. The console remembers the phones it has seen and looks for them by
  itself the next time, or you pick one from the list.
- **Files.** Your phone's folders on one side, the console's on the other.
  Copy things across in both directions (a USB drive plugged into the console
  works too), plus copy and paste, move, rename, delete and properties.
- **Downloads land on the console.** Download something with a browser while
  it is open on the TV, and the file gets copied over to the console on its
  own. You can turn this off, or make it move the file instead.
- **Notifications on the TV.** A small plate shows up when one arrives and
  there is a panel with all of them. By default you only see which app it is,
  not the text, so nobody on the couch reads your messages. You can turn the
  text on, and mute the apps that annoy you.
- **Every phone keeps its own stuff.** Favorites, hidden apps, game controls
  and notification choices are saved per phone.
- **A proper settings screen**, with a developer corner for the curious
  (session log, video numbers on screen, bit rate, frame rate). The app also
  tells you when a newer build is out, and you can turn that off.

### Fresh, still rough

These are in the build but I am still working on them:

- **The new desktop.** It is brand new in this build, so expect some rough
  edges. Tell me how your apps look in it and which phone you have.
- **Open the app on the phone and it lets go of the TV.** If an app is on
  the TV and you open it on the phone itself, the TV side closes and it just
  continues on the phone.
- **Copy a link, let the console download it.** Copy a link in the phone's
  browser and the PS5 downloads the file by itself. Until now every download
  stopped at the secure connection, and that is fixed in this build. I still
  want to see more real downloads go through, so try it and tell me.

## What you need

- A PS5 that can run homebrew (I test on firmware 4.00 with kstuff and
  ShadowMount)
- An Android phone with **USB debugging** turned on (Developer options)
- A USB cable, at least for the first time

## Getting started

1. Mount `ANDL00000.ffpkg` on the console and start **Droid Station 5**.
2. Plug the phone in and say yes to "Allow USB debugging?" on the phone
   (tick "Always allow from this computer" so it does not ask again).
3. Pick a mode, pick an app. The buttons are always shown on screen, so you
   will find your way around.

## Tested with

| Phone | Android | How it went |
| --- | --- | --- |
| Samsung Galaxy Z Fold4 | 15 (One UI 7) | USB and Wi-Fi. TV mode, screen mirror, the phone's own desktop mode |
| Honor Magic V3 | 16 (MagicOS 10) | USB and Wi-Fi. TV mode, screen mirror, sound, icons, files, notifications |

The new desktop is not in the table yet, I will add it phone by phone.

Other phones should work as long as they accept ADB, I just have not had
them in my hands. If you try one, let me know.

## Good to know

- Apps that block screen capture (banking apps, some video services) show a
  black picture. Nothing I can do about that.
- Over Wi-Fi the picture is as good as your network is.
- After the phone restarts, Wi-Fi needs the cable once again.
- If you liked the phone's own desktop mode more, you can still pick it in
  Settings > Display. Not on Honor and Huawei: the swipe gestures of my Honor
  got stuck with it, so there it stays off.
- Some phones (Xiaomi, Oppo, OnePlus...) block the controller until you turn
  on one more developer option. The app tells you which one.
- A notification opens its app, not the exact chat. Hiding it on the TV does
  not remove it from the phone.
- The `app/` folder here is the built app, as it is packaged.

## Something not working?

Open an [issue](../../issues), I read all of them. It helps alot if you tell
me:

- which phone and which Android version
- your console firmware
- which build you are on (the one in the release name, like `0.1 test 40`)
- what you did, and what happened instead

Even better if you attach the log. The app writes one by itself every time it
runs: you find it in **Files > Console > Logs** as
`droidstation5-last-run.txt`, and from there you can copy it to a USB drive or
to your phone.

The log does not contain the text you copy, the text of your notifications or
your phone's serial number. It does have the names of the apps you opened,
your phone model and your home network addresses in it, so give it a quick
look before you post it.

## Credits and license

Droid Station 5 is free software, released under the **GNU General Public
License, version 3 or later** (see [LICENSE](LICENSE)).

- [ps5-homebrew-ui](https://github.com/JMUtechnologies/ps5-homebrew-ui) by
  BlackBearReloaded (GPL-3.0-or-later): the kit the interface is built with
- [scrcpy](https://github.com/Genymobile/scrcpy) by Genymobile (Apache
  License 2.0): the small server that runs on the phone while you use it (it
  is copied to the phone's temporary folder and removed again), and the
  protocol
- [FFmpeg](https://ffmpeg.org/) (LGPL/GPL): video decoding
- [curl](https://curl.se/) (curl license) with [OpenSSL](https://www.openssl.org/)
  (Apache License 2.0): the console's own downloads; Mozilla's list of
  certificate authorities (MPL 2.0)
- Space Grotesk and the other fonts, under their own licenses

Not affiliated with Sony Interactive Entertainment or Google. "PlayStation"
and "PS5" are trademarks of Sony Interactive Entertainment Inc.; "Android" is
a trademark of Google LLC. Use it with your own phone.

## Download

Grab the latest build from the [Releases](../../releases) page:

- `ANDL00000.ffpkg` - the image to mount on the console
- `DroidStation5-app.zip` - the same app as a plain folder

New builds come out often, so check back.
