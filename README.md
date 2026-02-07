# 🔭 APOD Wallpaper

**Transform your KDE Plasma desktop with NASA's Astronomy Picture of the Day.**

Every day, professional astronomers select a stunning image of our universe — from deep-field galaxy photographs to planetary nebulae close-ups — and write a detailed explanation of what you're seeing. APOD Wallpaper brings that directly to your desktop, automatically.

![License](https://img.shields.io/badge/license-MIT-blue) ![Platform](https://img.shields.io/badge/platform-Linux%20x86__64-lightgrey) ![Desktop](https://img.shields.io/badge/desktop-KDE%20Plasma%205%20%2F%206-blue)

---

## Features

- **Automatic wallpaper rotation** — fetches random APODs from the entire archive (back to June 1995) and rotates on a configurable timer
- **Three fetch modes** — random from all time, recent (last N days), or today's image only
- **Smart image filtering** — rejects portraits, diagrams, and images below your minimum resolution, with configurable upscale tolerance
- **APOD details viewer** — read the full astronomical explanation for the current wallpaper without leaving your desktop
- **Prefetch ahead** — downloads the next batch in the background so wallpaper changes are instant
- **System tray integration** — lives quietly in your panel with next/previous/pause controls
- **Desktop notifications** — shows the title and date when a new wallpaper is applied
- **Autostart support** — optionally starts with your desktop session
- **Wayland & X11** — works on both, with proper icon support under KDE Plasma 5 and 6

---

## Quick Start

### 1. Make it executable

```bash
chmod +x APOD_Wallpaper-1.0.0-x86_64.AppImage
```

### 2. Run it

```bash
./APOD_Wallpaper-1.0.0-x86_64.AppImage
```

If you get a FUSE error:

```bash
./APOD_Wallpaper-1.0.0-x86_64.AppImage --appimage-extract-and-run
```

### 3. Get a NASA API key

On first launch you'll be prompted to enter a NASA API key. These are free and take 10 seconds to get:

1. Visit [https://api.nasa.gov](https://api.nasa.gov)
2. Fill in your name and email
3. Copy the key from the confirmation page (or email)
4. Paste it into the settings dialog

You can also use `DEMO_KEY` for testing, but it's limited to 30 requests per hour.

### 4. That's it

The app will fetch a random APOD, set it as your wallpaper, and sit in your system tray. Right-click the tray icon for controls.

---

## Desktop Integration (optional)

To add the app to your application launcher, install the icon for Wayland, and optionally enable autostart:

```bash
chmod +x integrate-desktop.sh
./integrate-desktop.sh APOD_Wallpaper-1.0.0-x86_64.AppImage
```

This will:

- Copy the AppImage to `~/.local/bin/`
- Install the icon so it appears correctly in Wayland title bars and the taskbar
- Create a `.desktop` entry so it appears in your application menu
- Ask whether to start automatically on login

To remove the integration:

```bash
./integrate-desktop.sh --uninstall
```

---

## Tray Menu

| Action | Description |
|---|---|
| **Next wallpaper** | Skip to the next image |
| **Previous wallpaper** | Go back to the last image |
| **Pause / Resume** | Pause or resume automatic rotation |
| **Show APOD details** | View the full astronomical explanation, date, and copyright |
| **Open on APOD website** | Open the current image's page on apod.nasa.gov in your browser |
| **Settings** | Configure API key, fetch mode, rotation interval, resolution, and more |
| **Quit** | Exit the application |

---

## Settings

### Source

- **Random** — pulls from the entire APOD archive (June 1995 – today)
- **Recent** — only fetches from the last N days (default 90)
- **Today** — just today's single image

### Behaviour

- **Rotation interval** — how often to change wallpaper (default 30 minutes)
- **Minimum resolution** — reject images below this size (default 1920×1080)
- **Upscale tolerance** — accept images at a percentage of target resolution (e.g. 75% accepts ≥1440×810). Lower values give more variety with slightly softer images.
- **Prefer landscape** — skip portrait-oriented images
- **Notifications** — show a desktop notification when the wallpaper changes

### Cache

- **Cache size limit** — maximum disk space for cached images (default 500 MB)
- **Prefetch count** — how many images to download ahead (default 20)
- **Clear cache** — delete all cached images

---

## Files & Directories

| Path | Purpose |
|---|---|
| `~/.config/apod-wallpaper/config.json` | Settings (API key, preferences) |
| `~/.cache/apod-wallpaper/` | Cached wallpaper images |
| `~/.local/bin/apod-wallpaper.AppImage` | Installed AppImage (after integration) |
| `~/.local/share/applications/apod-wallpaper.desktop` | Application launcher entry |
| `~/.config/autostart/apod-wallpaper.desktop` | Autostart entry (if enabled) |

---

## Requirements

- **Linux x86_64** with a graphical desktop
- **KDE Plasma 5 or 6** (uses `plasma-apply-wallpaperimage` or DBus to set wallpaper)
- A free **NASA API key** from [api.nasa.gov](https://api.nasa.gov)

No other dependencies are needed — Python, PyQt6, and everything else is bundled in the AppImage.

---

## Troubleshooting

**FUSE error when running the AppImage**
Install FUSE with `sudo apt install libfuse2` or use the `--appimage-extract-and-run` flag.

**Generic icon in Wayland title bars**
Run the `integrate-desktop.sh` script to install the icon to the correct XDG location.

**Wallpaper doesn't change**
Check the terminal output for errors. The most common cause is an invalid or missing API key. You can test with `DEMO_KEY`.

**"Open on APOD website" doesn't open the browser**
Make sure `xdg-open` is installed (it should be on any KDE system). The app strips AppImage environment variables before calling it, so Firefox should launch cleanly.

---

## Support

If you enjoy APOD Wallpaper, please consider supporting its development:

### [☕ Buy Me a Coffee](https://buymeacoffee.com/johnhilltanner)

---

## Credits

- **APOD data**: [NASA Astronomy Picture of the Day](https://apod.nasa.gov/) via the [NASA Open API](https://api.nasa.gov/)
- **Built with**: Python, PyQt6, and the [python-appimage](https://github.com/niess/python-appimage) project

---

*APOD Wallpaper is not affiliated with or endorsed by NASA. Astronomy Picture of the Day images are credited to their respective authors and are used via NASA's public API.*
