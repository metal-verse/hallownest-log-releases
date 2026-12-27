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
   installs BepInEx 5.4.23.5 and the mod into the game folder, tells the setup page it is done, and
   starts the game.
3. Keep Tailscale running while you play. If it is off, you can still play; your posts go out once
   it is on again while you play. If the installer says to finish the setup page, open your link
   again and do the steps left.

From then on, **just start Hollow Knight the way you always do**, from Steam or anywhere else. The
mod starts its companion in the background, with no window. As the game
starts, the companion looks for a newer release here. When there is one, the title screen asks
**"There is an update to the Hallownest Log mod. Restart to install?"** Choose Restart, or Later to
keep playing: it goes in when you close the game either way. The companion closes itself about 10
minutes after you quit, once your session recap is sent.

**Installed v0.1.0?** That version can't update itself: run **`install.cmd`** once more. It also
removes the desktop shortcut v0.1.0 made.

## What it does and doesn't touch

- The mod only reads the game. It never changes gameplay, your save, or achievements.
- No key or secret is stored on your PC. Everything lives in `%LOCALAPPDATA%\hallownest-log`
  (settings in `.env`, the companion's state, logs in `logs\`), plus `BepInEx\` and `winhttp.dll` / `doorstop_config.ini` in the game folder.
- It sends game events, progress and which version is installed to the Discord side over HTTPS
  through your Tailscale connection. It downloads updates from this repo and BepInEx from its own.

## Uninstall

- Delete `BepInEx\plugins\HallownestLog\` in the game folder and `%LOCALAPPDATA%\hallownest-log`.
- To remove BepInEx too: delete `winhttp.dll`, `doorstop_config.ini`, `changelog.txt` and
  `BepInEx\` from the game folder.
