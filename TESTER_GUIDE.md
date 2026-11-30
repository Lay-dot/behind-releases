# Behind: how to install the test version on Android

**This is a testing release, not a Google Play release.** It is an early version of Behind for reviewers and testers. It is installed from a file, it may contain mistakes, and it is not intended for everyday family use yet. Please do not rely on it as your only child-safety tool.

## What you need
- An Android phone or tablet with **Android 9 or newer** (Samsung, Pixel, Xiaomi and others). Older Android versions cannot install this file.
- About 100 MB of free space and an internet connection.

## Install (about 3 minutes)
1. **Scan the QR code** (or open the link below) with your camera. It opens the Behind releases page in your browser.
   `https://github.com/Lay-dot/behind-releases/releases/latest`
2. Under **Assets**, tap **Behind-Android.apk** to download it. If Chrome says "This type of file can harm your device", choose **Download anyway**: it is a normal app file that is not from the Play Store.
3. When the download finishes, tap **Open** (or open it from your **Downloads** or **My Files** app).
4. **Android may ask you to allow installation from your browser.** You will see a message like "For your security, your phone is not allowed to install unknown apps from this source". Tap **Settings**, switch on **Allow from this source** for the browser you used (for example Chrome), then press **Back** and tap **Install**. You can switch that permission off again afterwards in Settings > Apps > (your browser) > Install unknown apps.
5. If Google Play Protect shows a warning about an app that is not in the Play Store, choose **More details > Install anyway** (or **Scan app** first if you prefer).
6. Tap **Open** and follow the on-screen steps.

### If Google blocks the install
In some countries Google Play Protect blocks apps that use an Accessibility service when they are downloaded from a browser. If you see **"This app can request access to sensitive data"** the app cannot be installed this way, and this is a Google rule, not a fault with your phone. Please do not switch Play Protect off. Ask the person who gave you this code for an invitation to the Google Play test version instead.

### Optional: check the file is genuine
The releases page also has **Behind-Android.apk.sha256**. It contains the file's SHA-256 fingerprint. On a computer, `certutil -hashfile Behind-Android.apk SHA256` (Windows) or `sha256sum Behind-Android.apk` (Linux, Mac) should print the same value.

## First use
- **Parent phone or tablet:** create an account or sign in, add a child, and choose "Link child device".
- **Child phone:** choose "Set up a child's device" and pair it with the code or QR code shown on the parent device.
- On the child device, **Review protection settings** lists each protection, says whether it is on, and opens the right Android screen for each permission. On **Android 13 or newer** an app installed from a file may find the Accessibility switch greyed out: open **App info > ⋮ (top right) > Allow restricted settings**, then try again. Behind never turns these on by itself.
- The **Behind AI Assistant** is for parents only. By default it answers using sample child data; real child data is switched off in this test version.

## Updating
Open the same link or QR code again, download the newest **Behind-Android.apk** and install it over the old one. Your account and settings stay in place. The QR code never changes between versions.

## Good to know
- Chats with the Behind AI Assistant are saved as text on the device only, and you can rename or delete them in Chat history.
- Pictures are not supported by the assistant in this test version.
- Some features are not finished: web filtering (VPN) is not implemented, and reading text inside images needs Android 11 or newer.
- To remove the app later: Settings > Apps > Behind > Uninstall. If a child device has the optional uninstall protection on, the parent's PIN may be needed.

Found a problem? Please write down the phone model, the Android version and what you were doing, and send it to the person who gave you this QR code.
