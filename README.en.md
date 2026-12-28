[Português](README.md) | **English**

# Clipoteca

Download YouTube videos as **MP4**, or just the audio as **MP3**, with a download queue, and listen and watch inside the app:
folders, favorites, playlists, lyrics and radio. A free application for Windows, with a test version for Mac.

![Clipoteca playing a video, with the Downloaded list and the player bar](imagens/topo.png)

## [⬇ Download the latest version](https://github.com/adrianosantostreina/Clipoteca/releases/latest)

- **Windows:** on that page, download `Clipoteca-Setup-<version>.exe`.
- **Mac with an Apple chip (test version):** the Mac stays on 2.7.0, without the features added since. Download
  `Clipoteca-2.7.0-arm64.dmg` from the [2.7.0 page](https://github.com/adrianosantostreina/Clipoteca/releases/tag/2.7.0). See [how to install on a Mac](#on-a-mac-test-version).

## What it does

- Paste a link and see a preview: thumbnail, title, channel and duration.
- **MP4** as **Melhor disponível** (best available: the highest resolution in H.264, which on YouTube goes up to 1080p) or at
  2160p, 1440p, 1080p, 720p, 480p or 360p, depending on what the video offers. For 1440p or 2160p, pick the resolution.
- **MP3** at 320, 192 or 128 kbps.
- A **queue** with progress, 1 to 4 simultaneous downloads, with pause, resume, cancel and retry.
- **Baixados** (Downloaded) list: play inside the app, open with Windows, show in folder.
- **Pastas** (Folders): plays everything in the downloads folder, including music and videos you copied there yourself, with
  subfolders.
- **Favoritos** (Favorites, ♥) and named **Playlists**; **shuffle** and **repeat**, also in the Windows media controls.
- **Organizar** (Organize): fills in the title, artist, album and cover of your music, with undo.
- Automatic **Listas** (Lists: most played, recently played, recently added) and **Letra** (Lyrics) that follow the song.
- Live **Rádios** (Radio) and a radio of your own library, which plays similar songs already on your computer.
- **System tray** and **mini player**, to listen or watch without the large window in the way.
- An **equalizer** with presets and a custom setting, and **spectrum bars** in several colors.
- Choose the destination folder (the default is `Downloads\Clipoteca`).
- A `clipo` terminal command, for automation and AI assistants.

One video per link: downloading YouTube playlists and channels is not supported yet.

**The application's interface and messages are in Portuguese.** The Portuguese labels are shown below next to their English
meaning.

## Requirements

- Windows 10 or 11, 64-bit. For Mac, see [On a Mac](#on-a-mac-test-version).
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

## On a Mac (test version)

For Macs with an Apple chip (M1 or later) and macOS 13 or later. The app and the programs it downloads take about 510 MB.

1. On the [2.7.0 page](https://github.com/adrianosantostreina/Clipoteca/releases/tag/2.7.0), download the `Clipoteca-2.7.0-arm64.dmg` file, open it and drag **Clipoteca** to **Applications**.
2. Open Clipoteca. The Mac will block it, because the app does not have Apple's paid signature. Click the button that closes the
   warning, not **Move to Trash**. If you prefer, [verify the file](#verify-the-downloaded-file) before going on.
3. Go to **System Settings → Privacy & Security**, scroll down to **Security** and click **Open Anyway**, next to Clipoteca's name.
   The button stays there for about an hour after the attempt.
4. Confirm and type your Mac password. After that the app opens normally; when you install a new version, repeat steps 2 to 4.
5. On first launch, click **Baixar agora** (Download now) so the app downloads yt-dlp and FFmpeg.

On a company or school Mac, the administrator may have turned this option off.

What is different from Windows:

- The red button **hides** the window, and the music and downloads continue; click the Dock icon to bring it back. To quit, use
  **Cmd+Q**.
- Instead of the system tray, right-click the Dock icon: **Reproduzir/Pausar** (Play/Pause), **Anterior** (Previous), **Próxima**
  (Next) and **Mini player**.
- The `clipo` command is not available on the Mac yet.
- FFmpeg comes from [Martin Riedl's builds](https://ffmpeg.martin-riedl.de/).

To uninstall, quit the app and drag **Clipoteca** from Applications to the Trash. To also delete the history, favorites, playlists,
yt-dlp and FFmpeg, delete the `~/Library/Application Support/Clipoteca` folder. Your videos stay in `Downloads/Clipoteca`.

## How to use

1. In **Baixar** (Download), paste the video link (**Colar**, Paste) and click **Analisar** (Analyze).
2. Choose **MP4** or **MP3**, the quality and the folder, then click **Baixar** (Download).
3. Follow it in **Fila** (Queue). When it finishes, the file appears in **Baixados** (Downloaded).

![Download screen with the video preview: thumbnail, title, channel, MP4 or MP3 and quality](imagens/baixar.png)

![Queue with an MP3 downloading](imagens/fila.png)

### Player

In **Baixados** (Downloaded), **Reproduzir** (Play) plays the video or audio in a bar at the bottom of the window, which keeps
playing while you switch screens. Click the small video to expand it. When a track ends, the next one starts.

| Key | Action |
| --- | --- |
| Space | pause or resume |
| ← / → | skip back or forward 5 seconds |
| M | mute or unmute |
| F | full screen |
| Esc | collapse |

**Anterior** (Previous) and **Próxima** (Next) — in the player bar, the mini player, the tray menu and your keyboard's media keys —
walk the list the track came from: the open folder, the favorites, the playlist or, in **Baixados**, items of the same kind (music
with music, video with video). The bar also has **shuffle** and **repeat** (off, all or one).

### Folders, favorites and playlists

![An open playlist with three songs](imagens/playlists.png)

- **Pastas** (Folders) shows the downloads folder and its subfolders: click a folder to enter it and **Voltar um nível** (Up one
  level) to go back. Playing a file plays the whole folder from it. Formats: MP3, M4A, AAC, FLAC, OGG, Opus and WAV (audio), MP4
  and WebM (video).
- **Adicionar pasta** (Add folder) shows other music folders on your computer without copying anything. Clipoteca only reads those
  folders: it never changes or deletes their files.
- The **♥** on each track (and on the player bar) saves it to **Favoritos** (Favorites); **Tocar todos** (Play all) plays the list.
- The **+** adds to a playlist. In **Playlists**, create, rename and delete your lists; deleting a playlist does not delete the
  files.
- If a file is moved or deleted, it disappears from Baixados and shows as **Arquivo não encontrado** (File not found) in Favorites
  and Playlists, where **Remover** (Remove) takes it out.

### Organize, lists and lyrics

- **Organizar** (Organize) looks up the title, artist, album and cover and writes them inside the file; the sound and the file name do
  not change. You review and choose what to write. **Corrigir downloads novos sozinho** (fix new downloads automatically) is on by default and only writes
  when it is certain. **Completar as músicas que já estão na pasta** (complete the music already in the folder) is off by default and
  only fills in what is empty. Anything written automatically can be undone.
- **Listas** (Lists) shows the most played, recently played and recently added songs.
- **Letra** (Lyrics) shows the lyrics of the current song. When they are timed, the current line is highlighted; click a line to jump
  to it.

### Radio and similar songs

- **Rádios** plays live stations, by name or style. The **♥** saves them to **Minhas rádios** (My stations).
- **Tocar parecidas com esta música** (play songs similar to this one), under each track's **⋯** button, and **Rádio da biblioteca**
  (library radio) play only songs already on your computer. The app does not download the suggestions.
- [ListenBrainz](https://listenbrainz.org/) is optional and free: it records what you listen to in your account. Paste your account's
  code in **Configurações** (Settings).

### System tray

Clipoteca **always stays in the taskbar** (large window, mini player or minimized). **Minimizing** is the normal Windows
minimize: the button stays in the taskbar and music and downloads keep going. Hover over the button in the taskbar and the
thumbnail has **Anterior** (Previous), **Reproduzir/Pausar** (Play/Pause) and **Próxima** (Next) buttons.

The **tray icon**, next to the clock (on Windows 11 it may be under the **^** arrow), is always there too: click it to open the
window, or right-click for **Pausar/Reproduzir**, **Anterior**, **Próxima**, **Mini player**, **Abrir o Clipoteca** (Open) and
**Sair** (Quit). Only the **✕ on the mini player** (or Alt+F4 on it) hides the app in the tray, still playing; a notice shows up
the first time. The **X** on the large window still closes the app.

### Mini player

| Music | Video |
| --- | --- |
| ![Mini player with music](imagens/mini-musica.png) | ![Mini player with video](imagens/mini-video.png) |

The **Mini player** button on the player bar turns the window into a small one, showing the cover art or the video. Drag it by any
spot that is not a button. It is compact: a square cover next to the title and controls. The pin keeps it on top of other windows
(some full-screen games stay above it anyway); the arrows go back to the large window; ✕ hides it in the tray.

### Spectrum bars and equalizer

![Equalizer with the Rock style](imagens/equalizador.png)

The **spectrum bars** appear on the player bar and in the mini player. Click them to change the color (Coral, Ciano, Verde, Roxo,
Amarelo, Branco, **Pela capa** — from the cover art — or **Por altura** — by height). In **Configurações** (Settings) you can pick
the color or turn them off.

In **Equalizador**, choose a preset (Neutro, Pop, Rock, Jazz, EDM, Eletrônico, Clássico, R&B, Acústico) or **Personalizado**
(Custom), with five bands, **Grave** (Bass) and **Surround**. It applies to music and video played in the app; your downloaded files
are not changed.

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

If Clipoteca is open (the window, the tray icon, or a `clipo` command running in a terminal), the installer asks **"O Clipoteca está aberto.
Fechar e continuar?"** (Clipoteca is open. Close it and continue?). If you answer **Sim** (Yes), a download in progress is
interrupted and comes back as **Pausado** (Paused) the next time you open the app; a running `clipo download` is terminated and
ends with an error. In a silent installation (no question windows), the open app is closed without asking. If you answer
**Não** (No), the installation is left unchanged. If the app cannot be closed, the installation is also left unchanged, although a
download may already have been interrupted: close the app and try again.

## Uninstall

**Windows Settings → Apps → Installed apps → Clipoteca → Uninstall** (on Windows 10: **Apps → Apps & features**). This removes
the app, yt-dlp and FFmpeg. Your videos and history (`%APPDATA%\Clipoteca`) stay on your computer.

From version 2.4.0 on, if Clipoteca is open, the uninstaller also offers to close it before continuing; in a silent
uninstallation, it closes the app without asking. A download in progress is interrupted and comes back as **Pausado** (Paused) if
you install the app again; a running `clipo download` is terminated and ends with an error. If you answer **Não** (No), no file is
removed. If the app cannot be closed, no file is removed, although a download may already have been interrupted; a silent
uninstallation then ends with an error and no message. Close the app and try again. In 2.2.0, close the app before uninstalling.

## Verify the downloaded file

The release page shows the SHA-256 code of the installer. In PowerShell, inside your download folder:

```powershell
Get-FileHash .\Clipoteca-Setup-*.exe -Algorithm SHA256
```

On a Mac, use Terminal: `shasum -a 256 ~/Downloads/Clipoteca-*.dmg`.

The hash shown must match the one on the release page (upper or lower case does not matter). For 2.7.0, it is in the
`SHA256SUMS.txt` file.

## Questions and problems

Open an [issue](https://github.com/adrianosantostreina/Clipoteca/issues), in Portuguese or English. Include your Windows or macOS
version, what you did and the message you saw.

## Image credits

The screenshots show excerpts and thumbnails of these videos from the [Blender](https://www.youtube.com/@BlenderOfficial) channel on
YouTube, published there under the [Creative Commons Attribution license](https://support.google.com/youtube/answer/2797468?hl=en):

- [Big Buck Bunny](https://www.youtube.com/watch?v=aqz-KE-bpKQ)
- [Caminandes 3: Llamigos](https://www.youtube.com/watch?v=SkVqJ1SGeL0)
- [Cosmos Laundromat](https://www.youtube.com/watch?v=Y-rmzh0PI3c)
- [Glass Half](https://www.youtube.com/watch?v=lqiN98z6Dak)
- [Hero](https://www.youtube.com/watch?v=pKmSdY56VtY)

## Services the app contacts

To fill in song data, show lyrics and find stations, the app queries free internet services, sending only what the search needs, such
as the song and artist name: [Deezer](https://www.deezer.com/), [iTunes](https://www.apple.com/itunes/), [LRCLIB](https://lrclib.net/),
[ListenBrainz](https://listenbrainz.org/), [MusicBrainz](https://musicbrainz.org/) and [Radio Browser](https://www.radio-browser.info/).
What you listen to is only recorded on ListenBrainz if you connect your account.

## Third-party software

| Software | License | How it reaches your computer |
| --- | --- | --- |
| [Electron](https://www.electronjs.org/), with Chromium and its libraries (including Chromium's `ffmpeg.dll`) | MIT and others; texts in `LICENSE.electron.txt` and `LICENSES.chromium.html`, in the application folder | inside the installer |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | source under The Unlicense; the distributed `yt-dlp.exe` is GPLv3+ | downloaded from the project's official page |
| [FFmpeg](https://ffmpeg.org/) programs (`ffmpeg.exe` and `ffprobe.exe`) | GPL | downloaded from [BtbN's builds](https://github.com/BtbN/FFmpeg-Builds); not included in the installer |
| [Inter](https://rsms.me/inter/), [Outfit](https://github.com/Outfitio/Outfit-Fonts) and [Space Grotesk](https://github.com/floriankarsten/space-grotesk) fonts | SIL Open Font License | inside the installer |

## Responsible use

Only download content you have the right to download. Respect the Terms of Service of YouTube and other sites, and copyright law.

Clipoteca is an independent project, not affiliated with, endorsed by or authorized by YouTube or Google. YouTube is a trademark
of Google LLC.

## Terms

Free to use. All rights reserved. The program is provided as is, without warranties.

© 2026 Adriano Santos
