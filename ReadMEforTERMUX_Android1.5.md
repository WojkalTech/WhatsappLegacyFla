# Server Setup (Termux) – Android 1.5+ Version

Follow these steps to set up your server on your Android phone using Termux. This is the server guide for the **Android 1.5 (API 3) and above** build of WhatsAppLegacy.

The server runs on a modern phone (with Termux). The old phone with Android 1.5 only runs the app and connects to this server.

> **Important for Android 1.5:** Old Android versions cannot use modern HTTPS/TLS. The app connects with plain **HTTP** only. Keep that in mind in Step 7 (Serveo) and Step 8.

---

## 📋 Step 1: Initial Repository & Mirror Setup
First of all, have Termux on your phone. You can download it from here: https://f-droid.org/tr/packages/com.termux/

Then, make sure you have a fresh environment. Open Termux and execute:

```bash
termux-change-repo
```
Instructions: Select multiple-mirrors + all mirrors option. Pressing the Enter key twice in succession is enough.

Next, add the user repository required for the Chromium build:
```
pkg install tur-repo -y
pkg update -y
```
Download the graphical environment repository as well:
```
pkg install x11-repo -y
pkg update -y
```

⚙️ Step 2: Update the packages and install Node.js alongside NPM:
```
pkg update
pkg install nodejs npm
```
Troubleshooting: If the command fails or hangs, repeat it 2 to 3 times. Errors might occasionally occur depending on network state.

🌐 Step 3: Chromium Installation
Install Chromium using this command:
```
pkg install chromium -y
```
Troubleshooting: If you get an error and fail to install Chromium, restart your current Termux session and execute it again.

Create the browser shortcut path:
```
ln -s $PREFIX/bin/chromium-browser $PREFIX/bin/chromium
```

📁 Step 4: Create a folder where your server will be located and go inside it using these commands:
```
mkdir wpl-server && cd wpl-server
```
Use this command afterwards:
```
npm init -y
```

If anything goes wrong during initialization, run these commands:
```
pkg upgrade -y
pkg install openssl libandroid-support nodejs-lts -y
```

Instructions: During this execution, you will be prompted with two system queries. Press Enter for both prompts to pass through using defaults.

📦 Step 5: Module Dependencies Implementation
Download the direct operational packages, skipping standard standalone binary downloads to save system memory:
```
PUPPETEER_SKIP_DOWNLOAD=1 npm install whatsapp-web.js express puppeteer-core --no-optional
```
Install multer:
```
npm install multer
```
Install git:
```
pkg install git
```
Install this fork of whatsapp-web.js:
```
npm i github:lindionez/whatsapp-web.js
```
Install ffmpeg (optional, not much needed):
```
pkg install ffmpeg
```

💾 Step 6: Create the server.js file
```
nano server.js
```

Actions: Inside this file, copy-paste the code from the "[Server](https://github.com/WojkalTech/WhatsAppLegacy/blob/main/server/server.js)" folder. The same `server.js` is used for both the Android 2.3+ and the Android 1.5+ app.

Save Controls: Press Ctrl + X, followed by Y, and then press Enter to save.
Then start the server:
```
node server.js
```

Now the server is working in your network. Currently you can't connect to this server if you are outside of this network. The tutorial on how to use it without staying connected to your Wi-Fi is down below.

Keep this session open and start another session.

If you only use the app at home on the same Wi-Fi, you can skip Step 7 and go to Step 8. Your server address is then `YOUR_PHONE_IP:3000` (find the IP in the phone's Wi-Fi settings).

---

🚀 Step 7: Global Traffic Routing (Serveo – to use your server outside of your Wi-Fi)
Inside the newly opened second terminal session, install the required packages:
```
pkg install dropbear
pkg install openssh
```

Option A: Dynamic Link (Not Recommended)
You can use Serveo with the command given below, but I don't recommend it as it gives you a random link each time you restart the server:
```
ssh -o ServerAliveInterval=30 -o ServerAliveCountMax=5 -R 80:localhost:3000 serveo.net
```
Disadvantage: Since you don't have a fixed link, every time you use Serveo it gives you a different random link.

Option B: Permanent domain (Optional but Highly Recommended)
Follow these steps if you want a fixed link (every time you use Serveo, you will be given the same link).

1. If you have started Serveo, shut it down using the Ctrl+C combo.

2. Run this command after changing it:
```
ssh-keygen -t ed25519 -C "your_email@example.com"
```
(Be sure to replace the placeholder with your actual email address.)

3. The command prints a SHA-256 fingerprint of your key. Copy it and open the Serveo website to reach its console (dashboard).

4. Create an account in the console, paste your key's fingerprint into the SHA-256 field, and register a custom subdomain name (let's take the word "queen" as an example).

5. Once your settings are saved, go back to the second Termux session (the one where the main server is NOT running). You need both the server in the first window and the persistent SSH bridge in this second one. Use the command below (you'd better pin it, because you will need it every time you start the server):
```
while true; do ssh -o ServerAliveInterval=30 -R queen:80:localhost:3000 serveo.net; echo "Connection lost, automatically reconnecting to "queen" link in 3 seconds..."; sleep 3; done
```
**Quick Note:** If you have any other nickname than queen for your SSH key, replace the "queen" part with that nickname.

The tunnel then assigns your global address:
Forwarding HTTP traffic from _https://queen.serveo.net_ or something similar. Use whatever link Serveo gives you.

* **Note:** Do not use the "https://" part of the link. Delete it and use only `queen.serveo.net`. The app connects with plain HTTP, and Android 1.5 cannot do HTTPS at all.

---

📱 Step 8: Connect your Android 1.5 phone
1. Install the WhatsAppLegacy APK (Android 1.5+ version) on the old phone. See the app's README for the install steps.
2. Open the app and fill in the fields:
   - **Server Address:** `192.168.1.50:3000` (same Wi-Fi) or `queen.serveo.net` (Serveo, without `https://` and without a port)
   - **WhatsApp Phone Number:** your number with the country code, like `+905xxxxxxxxx`
3. Press **Let's go!** and enter the code shown on the screen into WhatsApp on your main phone (Linked devices).

Write your number down and that's it.

* **Note:** Every time you restart the server, it's better to close your existing session terminal and remove your device from WhatsApp, otherwise you may encounter errors.

---

## 📝 Notes for Android 1.5

- **HTTP only:** Do not put the server behind an HTTPS-only service (like some tunnels or reverse proxies). Android 1.5 cannot connect to it.
- **Voice and video:** The old phone must support the audio/video format it receives. If voice messages or videos do not play, the phone's player does not support that format. This is a limit of the old phone.
- **Big files:** Sending very large files from a phone with a 16 MB heap may fail. Prefer small files.
