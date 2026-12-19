# YT Jukebox — a Geode mod for Geometry Dash

Paste a YouTube link on a level's page and the mod downloads the audio and plays it as that level's song, Jukebox-style.

Targets **Geode 6.1.0 / Geometry Dash 2.2091**.

## How it works

| Part | What it does |
| --- | --- |
| `src/Hooks.cpp` | Adds the **YT** button to `LevelInfoLayer`. Hooks `MusicDownloadManager::pathForSong` (custom songs) and `GJGameLevel::getAudioFileName` (RobTop songs) to return the downloaded mp3, the same hooks Jukebox uses. Also renames the song in the widget, applies the start offset in `FMODAudioEngine`, and stops GD's delete button from deleting the mp3. |
| `src/YTSongPopup.cpp` | The popup: link box, paste, skip-intro offset, Download & Use, Remove, live status. |
| `src/Downloader.cpp` | Background download job. On PC it runs **yt-dlp** (auto-downloaded, auto-updated once if a download fails) with **ffmpeg** to make an mp3, plus **Deno**, which yt-dlp now needs for YouTube. If a cobalt instance is set in settings, it uses the cobalt API instead (the only option on mobile). |
| `src/Process.cpp` | Runs yt-dlp without a console window (`CreateProcessW` on Windows, `popen` on macOS) and streams its output for the progress display. |
| `src/Store.cpp` | Saves replacements (song key, video ID, title, file, offset) in the mod's saved data. Files live in the mod's save folder under `songs/`. |

Only the 11-character video ID taken from the link is ever passed to yt-dlp (as a rebuilt `youtube.com/watch?v=` URL), so nothing typed in the box reaches the command line.

## Building

### Easiest: GitHub Actions (no local setup)
1. Change `id` and `developers` in `mod.json` to your own name (e.g. `"id": "alex.yt-jukebox"`).
2. Push this folder to a GitHub repo. The workflow in `.github/workflows/build.yml` builds Windows, macOS, Android and iOS.
3. Download the `.geode` file from the run's artifacts and put it in `Geometry Dash/geode/mods/`.

### Locally
1. Install the Geode CLI and SDK: https://docs.geode-sdk.org/getting-started/
2. `geode sdk install-binaries` and make sure `GEODE_SDK` is set.
3. In this folder: `geode build`

## Notes
- The first download on Windows fetches about 250 MB of tools (ffmpeg is most of it). Later downloads only fetch the song.
- If yt-dlp fails, the mod runs `yt-dlp -U` and retries once. Custom tool paths can be set in the mod settings.
- If you also use Jukebox, both mods hook the same functions. Don't set a YT song and a Jukebox song on the same song ID.
- Downloading from YouTube may be against YouTube's Terms of Service. Use it for personal use.
