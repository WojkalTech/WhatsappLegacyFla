# WhatsAppLegacy (Android 1.5+)
A WhatsApp webview client for **Android 1.5 (API 3) and above** that requires a self-hosted Node.js server to function.

This is the Android 1.5+ build of the project. The Android 2.3+ build is the main version.

## Features

* **Text Messaging:** Fully supports sending and receiving plain text messages.

* **Media:** Supports showing videos and photos. Photos are shown in reduced size to fit the small memory of old phones. Videos open in the phone's own video player.

* **Chat History:** Ability to load and view past conversations.

* **Group Chats:** Full support for retrieving and displaying group chat sessions.

* **Emoji placeholders:** Depending on your Android version, you will receive emojis as emoticons (e.g. 😀 -> :D)

## 🔄 What is different from the main (2.3+) version

* Minimum Android version lowered from 2.3 to **1.5 (API 3)**.
* Removed calls that do not exist on old Android: `String.isEmpty()`, `Build.VERSION.SDK_INT`, `AudioAttributes`, `onBackPressed()`.
* `BitmapDrawable(Resources, Bitmap)` is only used on API 4+, with a fallback for 1.5.
* Images are decoded in reduced size (RGB_565, max 640 px) to save memory. Downloaded images are cached on disk as before.
* The file picker no longer crashes if no picker app is installed.
* Base theme is `Theme.Light`; the Holo theme is used only on API 11+.
* The launcher icon and the `no_internet` image are also in the default `drawable` folder, because Android 1.5 ignores density folders.
* The `▶` character was removed from the play buttons (missing in old fonts).

## ⚠️ Important for Android 1.5

* **HTTP only:** Android 1.5 cannot use modern HTTPS/TLS. The app connects with plain `http://`, so the server must be reachable over HTTP. Do not put it behind an HTTPS-only service.
* **Voice and video depend on the phone:** If your phone's player does not support the format the server sends (AAC/M4A, MP4), it will not play.
* **Small memory:** Old phones have about 16 MB of heap. Sending very large files may fail with an out-of-memory error.
* **Cache:** Downloaded photos stay in the app's cache. If the phone is running out of space, clear the app's cache in **Settings → Applications → Manage applications → WhatsAppLegacy**.

## 📥 Install

1. Download the APK from the **Releases** page.
2. Copy it to your phone.
3. Allow installs from unknown sources (Android 1.5 – 2.x: **Settings → Applications → Unknown sources**).
4. Open the APK from a file manager and press **Install**.

## 🛠️ Server Setup (for Debian based Linux distros)

**Note:** If you want to set the server up on your Android phone, check ReadMEforTERMUX_Android1.5.md

**Note:** If you want to use this on Windows, use a Linux emulator

The same `server.js` is used for the 2.3+ and the 1.5+ app.

You can create the server file on your Linux PC by following these steps:

1. **Prerequisites:** Ensure you have Node.js and npm installed on your system.
You can install them by opening a terminal and writing the command:
```bash
sudo apt install nodejs npm
```

2. **Create the Server Directory:** Open your terminal and create a dedicated folder in your home directory:
```bash
mkdir ~/wpl-server
```

3. **Navigate to the Directory:**
```bash
cd ~/wpl-server
```

4. **Install the Required Modules:** You need the WhatsApp library and Express framework. Run this command inside the folder:
```bash
npm install whatsapp-web.js express qrcode-terminal
```

Install git:
```bash
sudo apt install git -y
```
Then install this fork of the WhatsApp Web library:
```bash
npm i github:lindionez/whatsapp-web.js
```
Install multer:
```bash
npm install multer
```
Install ffmpeg:
```bash
sudo apt install ffmpeg
```

5. Copy and paste the "[server.js](https://github.com/WojkalTech/WhatsAppLegacy/blob/main/server/server.js)" file from the server folder into your "wpl-server" folder.

6. **Start the Server:** You can start your server in two ways:

* Default port (3000) by writing the command:
```bash
node server.js
```
* Custom port by writing the command:
```bash
PORT=ANY-PORT-YOU-WANT node server.js
```

**Note:** If you want to test this in your Wi-Fi and don't need to access it outside of your network, you can simply use the IP address of your PC and the port (e.g. `192.168.1.20:12345`). This is the easiest and most reliable way for Android 1.5, because it uses plain HTTP.

### Method 1: Tunneling via ngrok

**Warning for Android 1.5:** ngrok gives you an `https://` link, and Android 1.5 cannot do HTTPS. The app adds `http://` to the address you type. If the connection fails with an ngrok address, ngrok is redirecting to HTTPS and your old phone cannot follow it. In that case use your local IP address (same Wi-Fi) or the Serveo method from the Termux guide.

1. **Download ngrok:** Get ngrok for your OS from the [Official ngrok Website](https://ngrok.com/).

2. **Get your Free Authtoken:** Sign up for a free ngrok account. Go to your dashboard, copy your **Authtoken**, and run this command in your terminal to connect your machine:
```bash
ngrok config add-authtoken YOUR_AUTH_TOKEN
```

3. **Start your WPL server.**

4. After starting it, open another shell and type this command:
```bash
ngrok http yourporthere
```
(e.g. `ngrok http 3000`)

5. **Get the Public URL:** ngrok will generate a forwarding address that looks like this: `https://xxxx-xx-xx.ngrok-free.app`

⚠️ NOTE: This generated link is only meant for your use. DO NOT SHARE THIS LINK WITH ANYONE.

6. **Connect the App:** Open the WhatsAppLegacy app on your phone, and in the IP:port field paste your ngrok URL without the `https://` prefix, like this:
```
xxxx-xx-xx.ngrok-free.app
```
and that's it.

## Known Issues & Workarounds

* **Phone Number Formatting:** Entering your phone number with a leading `+` sign can cause a connection error. Please enter the number with the country code but without any symbols (e.g. `905xxxxxxxxx`).
* **Authentication Loading Indicator:** After you receive and enter the code on your primary device, the application will not display a loading spinner. Please do not panic and wait a moment for the process to complete.
* **Initial Connection Error:** The app may display an `error:null` message after the first launch. Simply open the app again and it will be fixed.
* **Voice/Video not playing:** Old phones may not support the audio/video format sent by the server. This is a limit of the phone.

## Project Status

* **Maintenance:** No maintenance

## Disclaimer

* **Security & Liability:** I assume no responsibility for any potential security risks. Use this software entirely at your own risk.
