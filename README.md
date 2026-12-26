# Hallownest Log releases

Prebuilt releases of Hallownest Log, a read-only BepInEx mod and companion for
**Hollow Knight** that posts your run (bosses, finds, deaths and progress) to a Discord
channel. You need an invite link from the person who runs the Discord side. The
source is private; this repo only carries the release zips.

## Install (Windows, Steam)

1. Open the **setup page**: the link you were sent. It takes you through Tailscale, Discord and
   the installer, ticks each step when it sees it done, and you can close it and come back. Open
   it on the PC you play on.
2. When the page gets to the game, run **`install.cmd`** from it (the same file is in the newest
   release under **Releases** on this repo).
   Windows may say it "protected your PC": choose **More info**, then **Run anyway**.
   It finds Hollow Knight through Steam (if it can't, it asks you once for the game folder),
   installs BepInEx 5.4.23.5 and the mod into the game folder, makes a
   **Hollow Knight (Hallownest Log)** shortcut on your desktop, tells the setup page it is done, and
   starts the game.
3. Keep Tailscale running while you play. If it is off, the launcher says so and starts the game
   anyway; your posts go out the next time you play with Tailscale on. If it says to finish the
   setup page, open your link again and do the steps left.

From then on, start the game from that shortcut. Each time, it checks this repo for a newer
release, installs it, starts the companion in the background, and starts Hollow Knight through Steam.
The companion closes itself about 10 minutes after you quit, once your session recap is sent.

## What it does and doesn't touch

- The mod only reads the game. It never changes gameplay, your save, or achievements.
- No key or secret is stored on your PC. Everything lives in `%LOCALAPPDATA%\hallownest-log`
  (settings in `.env`, the companion's state, logs in `logs\`), plus `BepInEx\` and `winhttp.dll` / `doorstop_config.ini` in the game folder.
- It sends game events, progress and which version is installed to the Discord side over HTTPS
  through your Tailscale connection. It downloads updates from this repo and BepInEx from its own.

## Uninstall

- Delete `BepInEx\plugins\HallownestLog\` in the game folder, the desktop shortcut, and
  `%LOCALAPPDATA%\hallownest-log`.
- To remove BepInEx too: delete `winhttp.dll`, `doorstop_config.ini`, `changelog.txt` and
  `BepInEx\` from the game folder.
