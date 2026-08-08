# moonYT — YouTube Downloader

A simple desktop app for downloading YouTube videos or audio, built with Python (Tkinter) and [yt-dlp](https://github.com/yt-dlp/yt-dlp).

![Platform](https://img.shields.io/badge/platform-Windows-blue)
![Python](https://img.shields.io/badge/python-3.x-yellow)

## Features

- Paste a YouTube URL and download it as MP4 (video) or MP3 (audio only)
- Choose resolution: Best, 1080p, 720p, 480p, or 360p
- Pick a custom save folder
- Live progress bar during download
- **Smart filenames** — downloaded files are automatically suffixed with their actual resolution, e.g. `My Video (1080p).mp4` or `My Video (4K).mp4`
- **Duplicate handling** — if a file with the same name already exists, you're prompted to Replace, Keep Both (auto-numbered), or Skip
- **"Download another?" prompt** after each completed download, so you can queue up the next one without re-picking your folder/settings
- Bundled `ffmpeg` — no separate install needed for merging video/audio or converting to MP3
- Fixed-size window, no console window on launch

## Requirements

- Windows (uses Windows-style paths and a bundled `ffmpeg.exe`)
- Python 3.10+ (project has been built/tested with recent CPython 3.x)

Python dependencies:
```
yt-dlp
pillow
pyinstaller   # only needed to build the .exe, not to run from source
```

## Running from source

```bash
pip install -U yt-dlp pillow pyinstaller
python main.py
```

## Building the .exe

The project ships with a ready-to-use `main.spec` file, which is the recommended way to build (it already includes the ffmpeg binary, assets, hidden imports, and icon config).

```bash
# from inside the project folder, with your venv active
pip install -U yt-dlp pyinstaller

# clean old build artifacts
rmdir /s /q build dist   # Windows cmd
# or: rm -rf build dist  # PowerShell / Git Bash

# build
python -m PyInstaller main.spec
```

The finished `.exe` will be in `dist/`. Since YouTube's site changes frequently, always run `pip install -U yt-dlp` before rebuilding — an outdated bundled `yt-dlp` is the most common cause of "Requested format is not available" or download failures in a compiled build that don't happen when running from source.

### Debugging a build

If the compiled `.exe` fails silently, temporarily set `console=True` in `main.spec` and rebuild — this opens a terminal window alongside the app showing the actual yt-dlp error output. Set it back to `False` once you're done debugging.

## Changing the app icon/logo

- **In-app logo & title bar icon**: replace `assets/images/youtube logo.png` with your own image (same filename), or update the two references to it in `main.py` if you rename the file.
- **.exe file icon** (shown in File Explorer/taskbar): needs a `.ico` file, referenced via the `icon=` parameter in `main.spec`. Convert your PNG with:
  ```bash
  python -c "from PIL import Image; Image.open('assets/images/youtube logo.png').save('assets/images/app_icon.ico')"
  ```

## Project structure

```
YT/
├── main.py                  # App entry point (GUI + download logic)
├── main.spec                # PyInstaller build config
├── requirements.txt
├── pyuiWidgets/              # Custom Tkinter widgets (transparent image label)
├── assets/images/            # App logo / icon source
├── ffmpeg/ffmpeg.exe         # Bundled ffmpeg binary (merging/audio conversion)
└── yt-dlp.exe                # Standalone yt-dlp binary (not currently used at runtime — the app uses the yt-dlp Python package)
```

## Known limitations

- Some videos require sign-in / cookies to download (YouTube's own bot-check or age restriction) — this app does not currently support cookie authentication, so those specific videos will fail with an error rather than downloading.
- Windows only, due to the bundled `ffmpeg.exe` and Windows-specific path handling.

## Credits

Built by moon. Powered by [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [ffmpeg](https://ffmpeg.org/).
