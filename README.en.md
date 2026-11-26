[Português](README.md) | **English**

# Clipoteca

Download YouTube videos as **MP4**, or just the audio as **MP3**, with a download queue and a built-in player. A free Windows
application.

## [⬇ Download the latest version](https://github.com/adrianosantostreina/Clipoteca/releases/latest)

On that page, download the `Clipoteca-Setup-<version>.exe` file.

## What it does

- Paste a link and see a preview: thumbnail, title, channel and duration.
- **MP4** as **Melhor disponível** (best available: the highest resolution in H.264, which on YouTube goes up to 1080p) or at
  2160p, 1440p, 1080p, 720p, 480p or 360p, depending on what the video offers. For 1440p or 2160p, pick the resolution.
- **MP3** at 320, 192 or 128 kbps.
- A **queue** with progress, 1 to 4 simultaneous downloads, with pause, resume, cancel and retry.
- **Completed** list: play inside the app, open with Windows, show in folder.
- Choose the destination folder (the default is `Downloads\Clipoteca`).
- A `clipo` terminal command, for automation and AI assistants.

One video per link: playlists and channels are not supported yet.

**The application's interface and messages are in Portuguese.** The Portuguese labels are shown below next to their English
meaning.

## Requirements

- Windows 10 or 11, 64-bit.
- An internet connection.
- About 1.5 GB of free disk space to install; afterwards the app takes about 710 MB.
- No administrator password needed.

## Install

1. Double-click `Clipoteca-Setup-<version>.exe`. The installer is in Portuguese.
2. If you see **"Windows protected your PC"**, click **More info** and then **Run anyway**. The warning appears because the
   installer is not digitally signed. If you prefer, [verify the file](#verify-the-downloaded-file) first.
3. Follow the wizard. Two options are unchecked by default: a desktop shortcut, and adding the `clipo` command to your PATH.
4. At the end, the installer downloads [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [FFmpeg](https://ffmpeg.org/), which do
   the downloading and converting (about **230 MB**; it may take a few minutes). If it fails, it asks whether to try again. If you
   answer "No", installation finishes and the app offers a **Baixar agora** (Download now) button on first launch.

The app is installed for your user only, in `%LOCALAPPDATA%\Clipoteca`.

## How to use

1. In **Baixar** (Download), paste the video link (**Colar**, Paste) and click **Analisar** (Analyze).
2. Choose **MP4** or **MP3**, the quality and the folder, then click **Baixar** (Download).
3. Follow it in **Fila** (Queue). When it finishes, the file appears in **Concluídos** (Completed).

### Player

In **Concluídos** (Completed), **Reproduzir** (Play) plays the video or audio in a bar at the bottom of the window, which keeps
playing while you switch screens. Click the small video to expand it.

| Key | Action |
| --- | --- |
| Space | pause or resume |
| ← / → | skip back or forward 5 seconds |
| M | mute or unmute |
| F | full screen |
| Esc | collapse |

### MP4 above 1080p

YouTube offers the H.264 codec only up to 1080p. At 1440p and 2160p the file comes in another codec (VP9 or AV1), which may not
open on older devices and programs. The app warns you before downloading.

## If a download stops working

YouTube changes often. Go to **Configurações → Atualizar yt-dlp** (Settings → Update yt-dlp) and try again. After many downloads in
a row, YouTube may refuse requests for a while: wait a bit and repeat.

## Command line

`clipo.exe` is in the application folder. If you did not check the PATH option, use the full path:
`& "$env:LOCALAPPDATA\Clipoteca\clipo.exe" doctor` (PowerShell).

| Command | What it does |
| --- | --- |
| `clipo info <link>` | shows the video data without downloading |
| `clipo download <link...>` | downloads one or more videos |
| `clipo update` | updates yt-dlp |
| `clipo doctor` | checks the required programs and shows their versions |
| `clipo deps` | downloads yt-dlp and FFmpeg if missing |
| `clipo --help` | shows help (in Portuguese) |

| `download` option | Values | Default |
| --- | --- | --- |
| `-f`, `--format` | `mp4` or `mp3` | `mp4` |
| `-q`, `--quality` | mp4: `best`, `2160`, `1440`, `1080`, `720`, `480`, `360`; mp3: `320`, `192`, `128` | `best` (mp4) or `192` (mp3) |
| `-o`, `--out` | destination folder | `Downloads\Clipoteca` |
| `-c`, `--concurrency` | 1 to 4 simultaneous downloads | `2` |
| `--quiet` | hides progress | off |

Example (quote the link, because the terminal interprets `&`):

```powershell
clipo download "https://www.youtube.com/watch?v=jNQXAC9IVRw" --format mp3 --out C:\Music
```

Standard output contains only JSON, one line per result; progress goes to standard error. Exit codes: `0` success, `1` failure,
`2` wrong usage, `3` required programs missing, `130` interrupted.

## Update

Download the new installer and run it over the old one. History, settings and already downloaded programs are kept.

## Uninstall

**Windows Settings → Apps → Installed apps → Clipoteca → Uninstall** (on Windows 10: **Apps → Apps & features**). This removes
the app, yt-dlp and FFmpeg. Your videos and history (`%APPDATA%\Clipoteca`) stay on your computer.

## Verify the downloaded file

The release page also provides `SHA256SUMS.txt`. In PowerShell, inside your download folder:

```powershell
Get-FileHash .\Clipoteca-Setup-*.exe -Algorithm SHA256
```

The hash shown must match the one in `SHA256SUMS.txt` (upper or lower case does not matter).

## Questions and problems

Open an [issue](https://github.com/adrianosantostreina/Clipoteca/issues), in Portuguese or English. Include your Windows version,
what you did and the message you saw.

## Third-party software

| Software | License | How it reaches your computer |
| --- | --- | --- |
| [Electron](https://www.electronjs.org/), with Chromium and its libraries (including Chromium's `ffmpeg.dll`) | MIT and others; texts in `LICENSE.electron.txt` and `LICENSES.chromium.html`, in the application folder | inside the installer |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | source under The Unlicense; the distributed `yt-dlp.exe` is GPLv3+ | downloaded from the project's official page |
| [FFmpeg](https://ffmpeg.org/) programs (`ffmpeg.exe` and `ffprobe.exe`) | GPL | downloaded from [BtbN's builds](https://github.com/BtbN/FFmpeg-Builds); not included in the installer |
| [Inter](https://rsms.me/inter/) and [Outfit](https://github.com/Outfitio/Outfit-Fonts) fonts | SIL Open Font License | inside the installer |

## Responsible use

Only download content you have the right to download. Respect the Terms of Service of YouTube and other sites, and copyright law.

Clipoteca is an independent project, not affiliated with, endorsed by or authorized by YouTube or Google. YouTube is a trademark
of Google LLC.

## Terms

Free to use. All rights reserved. The program is provided as is, without warranties.

© 2026 Adriano Santos
