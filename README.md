# Shutdown Timer
**Free shutdown timer for Windows, by SpotLight Software**

![Shutdown Timer](Shutdown-Timer.png)

Shutdown Timer shuts down, restarts or puts your PC to sleep when the timer ends. Set a countdown or an exact clock time, start it with one click, and Shutdown Timer waits quietly in the system tray.

---

## Features

### Timer
- **Two modes** – countdown (e.g. in 45 minutes) or an exact clock time (e.g. at 23:30)
- **Set the time with the mouse wheel** – over hours, minutes or seconds; click to switch the mode
- **Shutdown, Restart or Sleep** – or switch on "Shutdown only" in Settings for a simpler window
- **4 presets** (15 min, 30 min, 1 h, 2 h by default):
  - left-click starts the timer right away
  - right-click picks a different time for the preset, or "Custom…"
  - middle-click resets the preset to its default
- **Pause, Resume and Cancel**

### Warning before shutdown
- A **warning window** always appears before the PC shuts down (1 minute by default, can be changed in Settings)
- Buttons in the warning window: **+10 min**, **Cancel**, **Now**
- Optional warning sound

### Safe by design
- **Never shuts down by mistake when the PC starts** – the running timer is never saved, so Shutdown Timer always starts with the timer stopped (also with "Start with Windows")
- **If the time passes while the PC is asleep**, the timer is cancelled and you see a message – the PC is **not** shut down when it wakes up
- **No hidden shutdown** – no Windows scheduled shutdown, no Task Scheduler. If Shutdown Timer is not running, nothing can shut your PC down
- **No forced shutdown** – programs with unsaved work can still ask you to save
- Only one copy of Shutdown Timer can run at a time

### Window and system tray
- **System tray** – the tray icon is grey when the timer is stopped and red while it runs; the tooltip shows the time left
- **Always on top** (option in Settings)
- **Close to tray** and **Start with Windows** (options in Settings)
- **Custom colours** – accent, background, buttons, text and timer digits, with favourites, a "reset to default" button and a "close" button
- Middle-click any control to reset it to its default value
- Built-in update (Settings → About → Check for update)

### Languages
Shutdown Timer is available in **24 languages**. By default it uses the language of your Windows (**Automatic (Windows)**); if your Windows language is not available, English is used.

English, Hrvatski, Deutsch, Español, Français, العربية, 日本語, Русский, Italiano, Português (Brasil), Polski, Nederlands, Türkçe, 简体中文, 한국어, Українська, Čeština, Srpski (latinica), Српски (ћирилица), Bosanski, Slovenščina, Magyar, Svenska, हिन्दी

Translations were not checked by native speakers. If you find a mistake, please open an **[Issue](../../issues)**.

---

## Download

👉 **[Download the latest version](../../releases/latest)**

1. Open the **Releases** page and download `ShutdownTimer.zip`.
2. Unzip the file.

The zip contains:
- `Shutdown Timer.exe` – the program
- `Open SLS Programs Folder` – shortcut to the recommended folder
- `README.txt` – this information
- `EULA.txt` – license terms

**Download Shutdown Timer only from the official GitHub page:**
https://github.com/spotlight-software/Shutdown-Timer/releases
Copies from other websites may be changed or unsafe.

---

## Installation (Windows)

Shutdown Timer is **portable** – no installation needed. Copy `Shutdown Timer.exe` to any folder and start it.

SpotLight Software recommends:
```
Documents\SpotLight Software\Programs
```

The zip includes the shortcut **Open SLS Programs Folder**. It opens `Documents\SpotLight Software\Programs` (and creates the folder if it does not exist yet). It always finds your Documents folder, even if you moved it to another drive.

⚠️ **The shortcut only opens the folder. It does not copy the program.** Copy `Shutdown Timer.exe` into the opened folder yourself.

**Antivirus check on first start:** when you start a new version for the first time, your antivirus or Windows SmartScreen may check the program before it opens. This can take a few seconds up to a minute, and nothing seems to happen meanwhile. Please wait and start the program only once. Shutdown Timer was tested with **Avast Free Antivirus**.

If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**.

---

## Requirements

- Windows 10 / 11 (64-bit)

---

## Files and folders

Shutdown Timer saves its settings in your Documents folder:
```
Documents\SpotLight Software\
```
- `Settings\shutdowntimer.sett` – settings for Shutdown Timer (presets, colours, language)
- `Settings\yourglobal.sett` – shared settings for all SpotLight Software programs and plugins (colour favourites)

Nothing is saved in AppData. The running timer is never saved. New versions read your settings from there, so you keep them after updating.

"Start with Windows" adds one entry to the Windows startup list. Switch it off in Settings before you delete the program.

---

## Updating

Open **Settings → About** and click **Check for update**. If a new version is available, click it: the built-in SLS Updater downloads the new version from GitHub, checks it, replaces `Shutdown Timer.exe` in the same folder and starts the program again.

---

## Privacy

Shutdown Timer **does not collect or send any personal data** to SpotLight Software.

- No tracking, no analytics, no ads.
- No registration, account or email address needed.
- No strings attached. You don't have to follow any social media accounts or sign up for anything to download and use the program. Free means free!
- The program connects to the internet only:
  - to **GitHub**, when you click **Check for update** (in the About window). No data about you or your computer is sent.
  - when you click **Update**: the built-in SLS Updater downloads the new version from GitHub, checks it, and replaces the old version in the same folder.
  - when you click a link in the About window (Code, Issues): it opens in your web browser.

When you use GitHub, its own privacy policy applies.

---

## Bugs and ideas

Found a bug or have an idea? Open an **[Issue](../../issues)**.
Please include your Windows version, the Shutdown Timer version, and the steps that cause the problem.

---

## License

Shutdown Timer is **freeware**: free to use and free to share (original, unmodified, with the EULA). You may **not** sell, modify or repack it. See [EULA.md](EULA.md) for the full terms.

© 2026 SpotLight Software. All rights reserved.
