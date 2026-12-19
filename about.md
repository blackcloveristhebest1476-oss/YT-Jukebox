# YT Jukebox

Use **any YouTube video's audio** as a level's song.

1. Open a level and press the red **YT** button next to the song.
2. Paste a YouTube link and press **Download & Use**.
3. Play the level. The button turns green while a YouTube song is active.

Use **Skip intro (ms)** to cut silence or an intro off the start, and **Remove** to go back to the normal song.

Like Jukebox, the replacement is tied to the song: every level that uses the same song gets the YouTube audio.

### Platforms
- **Windows:** works out of the box. The first download fetches yt-dlp, ffmpeg and Deno (about 250 MB, one time only).
- **macOS:** yt-dlp and Deno are downloaded automatically; install ffmpeg with `brew install ffmpeg`.
- **Android / iOS:** set a cobalt instance URL in the mod settings.
