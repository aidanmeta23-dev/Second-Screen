# Second Screen

Turns an iPhone, or another Android device, into a second screen for an Android handheld, phone or tablet. There's nothing to install on the iPhone: it opens in Safari. Other browsers work too, including Fire TV's.

- Up to 120 frames a second, over Wi-Fi or a USB cable (USB-C to Lightning, or USB-C to USB-C)
- Its own home screen, app list and switcher, with your wallpaper
- Works as a real second display for dual-screen apps such as Cocoon
- Touch, back, home and swapping screens from the iPhone
- Start and stop it from Android's quick settings
- Goes to sleep 10 seconds after the Android device's screen turns off, and carries on when it's back on

## Install

1. Download [second-screen-v5.0.apk](second-screen-v5.0.apk) on the Android device and open it. It needs a 64-bit device with Android 10 or newer.
2. Open Second Screen, press Start, and start its helper in one of the ways below.
3. Scan the code with the other device's camera.

New versions show up in the app by themselves. Press **Update now** to install one.

## Android to Android

Over Wi-Fi, open the address in the other device's browser. Over a cable, there's no network needed:

1. Install this app on both devices, and connect them with a USB-C cable that carries data.
2. On the device that you play on, press **Start** and choose **USB-C Android**.
3. On the other one, tap **Use this as the second screen**. Tap OK when Android asks about the cable.
4. Enter the PIN there. It asks only the first time.

The second device needs no root, no helper and no developer options.

## Starting the helper

Android only lets a helper with extra rights make a second display. Start it once after each restart.

| The device has | What to do |
| --- | --- |
| "Run script as Root" in its settings (Retroid, AYN) | Save the script from the app and run it there |
| Magisk, KernelSU or APatch | Press **Start with root** |
| Neither | Use [Shizuku](https://shizuku.rikka.app/), which needs no root on Android 11 or newer |
| A computer with ADB | Run the command that the app shows |

The helper gives up root as soon as it has started.

It's made and used on a Retroid Pocket 6 with Android 13. Other devices should work, but haven't been tried by its maker.

## Privacy

- Nothing goes to a server: the iPhone talks straight to the Android device. The app only goes online to look for updates here, and once to get scrcpy's server from its official page.
- Anyone on the same network who has the PIN can see and control the second screen, and the picture isn't encrypted. Use a network that you trust.
- **Copy log** leaves out the PIN and hides most of each network address. It does include the names of apps that you opened.

## Thanks

It follows the approach of [scrcpy](https://github.com/Genymobile/scrcpy). [NOTICES.txt](NOTICES.txt) lists everything that it uses, with licenses.
