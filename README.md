# PawFeed Cloud — Setup Guide

Control your ESP32 food dispenser from **anywhere** (school, mobile data, any Wi-Fi).

---

## How it works (the idea)

```
 Your phone (anywhere)                         Your home
 ┌───────────────────┐                      ┌────────────────┐
 │ Website on Vercel  │ ◄──►  ☁️ Firebase  ◄──► │ ESP32 + Wi-Fi  │
 └───────────────────┘      (database)       └────────────────┘
```

- **Firebase Realtime Database** is the middleman. Both the website and the ESP32 can reach it.
- The **ESP32** uploads its status every 5 s and checks for commands about every 1–2 s.
- The **website** writes a command (like "feed"), the ESP32 runs it, then writes back an answer.
- **Firebase Authentication** makes sure only *you* (and your feeder) can read or change anything.

What is stored in the database:

| Path | Written by | What it is |
|---|---|---|
| `pawfeed/status` | ESP32 | food level, mode, fed today, next feed, time, etc. |
| `pawfeed/sched` | ESP32 | your feeding times |
| `pawfeed/log` | ESP32 | feeding history (one entry per feed) |
| `pawfeed/cmd` | Website | the latest command (feed, mode, sound, schedule) |
| `pawfeed/ack` | ESP32 | the answer to the latest command |

---

## Step 1 — Create the Firebase project

1. Go to **https://console.firebase.google.com** and sign in with Google.
2. Click **Create a project** (or **Add project**). Name it, for example `pawfeed`.
3. Google Analytics: you can turn it **off**. Click **Create project**.
4. The free **Spark** plan is enough for this project.

## Step 2 — Turn on login (Authentication)

1. Left menu: **Build → Authentication → Get started**.
2. Tab **Sign-in method** → click **Email/Password** → turn on **Enable** → **Save**.
3. Tab **Users** → **Add user** — make **two** accounts:

   | Account | Email (example) | Used by |
   |---|---|---|
   | You | your own email | you, on the website |
   | Device | `device@pawfeed.app` | the ESP32 |

   Use strong passwords. The device email does not need to be real.
4. In the Users table, copy each **User UID** (a long code). You need both in Step 4.

## Step 3 — Create the database

1. Left menu: **Build → Realtime Database → Create Database**.
2. Location: **Singapore (asia-southeast1)** — closest to the Philippines.
3. Choose **Start in locked mode** → **Enable**.
4. Copy the database URL at the top, for example:
   `https://pawfeed-xxxx-default-rtdb.asia-southeast1.firebasedatabase.app`

## Step 4 — Lock it so only you can use it (Rules)

1. In Realtime Database, open the **Rules** tab.
2. Delete everything and paste the contents of **`database.rules.json`** (in this folder).
3. Replace `PASTE_YOUR_UID` and `PASTE_DEVICE_UID` with the two UIDs from Step 2.
4. Click **Publish**.

> Why? Your website's settings are public (anyone can see them in the browser), so the **rules** are what keep strangers out. Only these two accounts can read or write.

## Step 5 — Get the web settings (config)

1. Click the **gear icon → Project settings**.
2. Under **Your apps**, click the **Web** icon `</>`. Name it `pawfeed-web` → **Register app**
   (you do **not** need Firebase Hosting — we use Vercel).
3. Firebase shows a `firebaseConfig = { ... }` block. Copy the values into **`config.js`**.
4. Check that `databaseURL` is in `config.js`. If it is missing, add the URL from Step 3.

## Step 6 — Set up the ESP32

Open `dispenser.ino` and find the **CLOUD (Firebase)** section near the top:

```cpp
const bool  CLOUD_ON         = true;
const char* FIREBASE_API_KEY = "PASTE_YOUR_API_KEY";        // same apiKey as config.js
const char* FIREBASE_DB_URL  = "https://....firebasedatabase.app";  // Step 3, no "/" at the end
const char* DEVICE_EMAIL     = "device@pawfeed.app";        // device account (Step 2)
const char* DEVICE_PASSWORD  = "PASTE_DEVICE_PASSWORD";
```

Also make sure `WIFI_SSID` / `WIFI_PASS` are a **2.4 GHz** Wi-Fi **with internet**.

Upload, then open **Serial Monitor (115200)**. You should see:

```
Cloud: starting...
Cloud: signed in
```

The LCD's website screen will show **CLOUD ONLINE**.

> The cloud only starts when the ESP32 is connected to Wi-Fi with internet. In hotspot mode
> ("PawFeed"), it works locally only.

## Step 7 — Test the website on your computer

ES modules don't work by double-clicking the file. Use **VS Code → Live Server**
(right-click `index.html` → *Open with Live Server*). Sign in with **your** account.

## Step 8 — Put it online with GitHub + Vercel

1. Create a new GitHub repository (for example `pawfeed-web`) and upload:
   `index.html`, `config.js`, `README.md`, `database.rules.json`.
2. Go to **https://vercel.com → Add New → Project → Import** your repository.
3. Framework preset: **Other**. No build command needed. Click **Deploy**.
4. You get a link like `https://pawfeed-web.vercel.app` — open it on any phone, anywhere. 🎉
5. In Firebase: **Authentication → Settings → Authorized domains → Add domain** and add your
   Vercel domain (for example `pawfeed-web.vercel.app`).

**Tip:** On your phone, open the site → Share → **Add to Home Screen** to use it like an app.

---

## What works where

| Feature | Cloud website (Vercel) | Local website (ESP32 page) |
|---|---|---|
| Feed now | ✓ | ✓ |
| Food level, history, fed today | ✓ | ✓ |
| Mode (Button / Sensor / Both) | ✓ | ✓ |
| Sound on/off | ✓ | ✓ |
| Add / delete / toggle schedules | ✓ | ✓ |
| Servo & sensor fine-tuning | — | ✓ (on home Wi-Fi) |
| Works from anywhere | ✓ | Same Wi-Fi only |

Commands take about **1–3 seconds** through the cloud. That is normal.

## Safety features built in

- **No replay after reboot:** when the ESP32 starts, it skips the last old command, so it
  never feeds by itself.
- **Old commands are ignored:** a command older than 1 minute is not run.
- **Login required:** without signing in, nobody can read or press anything.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Serial: `Cloud: sign-in failed (400) ... INVALID_LOGIN_CREDENTIALS` | Wrong `DEVICE_EMAIL` / `DEVICE_PASSWORD`, or Email/Password sign-in is not enabled (Step 2) |
| Serial: `sign-in failed (400) ... API key not valid` | Wrong `FIREBASE_API_KEY` |
| Website says **Offline** | ESP32 not on Wi-Fi with internet, or wrong `FIREBASE_DB_URL` (no `/` at the end) |
| Website: "Not allowed — check your account" | Rules (Step 4) do not have your UID |
| Website: "Add your Firebase settings in config.js" | `config.js` still has `PASTE_YOUR_API_KEY` |
| Login: "Wrong email or password" | Use **your** account from Step 2, not the device account |
| Blank page when opening the file directly | Use Live Server (Step 7) or the Vercel link |
| Commands are slow | Normal: 1–3 s. Check Wi-Fi signal near the feeder |
| "The feeder did not answer" | Feeder is off/offline, or it was busy feeding — try again |

**Security note:** the ESP32 uses HTTPS but skips certificate checking (`setInsecure()`),
which is fine for a school project. Your database is still protected by login + rules.
