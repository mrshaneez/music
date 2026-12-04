# Groove — Music Player

A music player that runs in the browser as a single HTML file. It has no dependencies and no build step.

## Features
- **Search:** find songs, music videos or lyric videos on YouTube and play them right away or add them to your library. This uses the official YouTube Data API with your own free API key (about 100 searches a day); the app shows the setup steps.
- **Lyrics:** a Lyrics button opens the playing song's lyrics on Genius or Musixmatch, or finds a lyric video.
- **Top Hits:** one tap (or automatically on first open) fills your library with the most popular **English, Hindi and Dhivehi** songs: Spotify's Top 50 – Global, Today's Top Hits and Top 50 – India, plus a YouTube playlist of Dhivehi songs. These playlists update themselves, so new hits show up on their own. You can add your own playlist for any language, and removed playlists stay removed.
- **Studio (beat maker):** make your own beats with drums, bass and melody on a step grid. You can set the tempo, swing, key and scale, choose sounds, start from a style (Hip-hop, House, Lo-fi, Pop, Trap) or press *Surprise me*, then save the beat as a song in your library. Songs you make can be reopened in the Studio with the pencil button.
- **YouTube, Spotify, SoundCloud, TikTok & Vimeo:** paste a song, video, album or playlist link (YouTube playlists too) and it joins your library. It plays in that site's official embedded player and works with play/pause, next, shuffle and repeat. Spotify plays full songs when you're logged in to Spotify in the same browser, and a short preview otherwise.
- **Add from a link:** paste a direct link to an audio or video file and Groove downloads it into your library. If the site doesn't allow downloads, the file is added for online play instead.
- **Audio and video:** plays MP3, M4A, WAV, OGG, FLAC, MP4, WebM, MOV and more. Videos play in the player, with a fullscreen button.
- **Saved library:** everything you add is kept in your browser, so it's still there next time.
- **Save to device:** a download button on each item saves the file to your computer or phone.
- Add files with the **+ Add files** button or by dragging them onto the page
- Play/pause, next/previous, seek, volume and mute
- Shuffle, and repeat (off / all / one)
- A circular visualizer driven by the Web Audio API
- Search and remove songs in the playlist
- Three demo tracks that the browser generates itself, so you can try it right away
- Lock-screen and media-key controls through the Media Session API

## Keyboard shortcuts
| Key | Action |
|-----|--------|
| Space | Play / pause |
| ← / → | Previous / next |
| ↑ / ↓ | Volume |
| S | Shuffle |
| R | Repeat |
| M | Mute |
| F | Fullscreen (video) |

**In the Studio:** Space plays or stops the beat, 1 / 2 / 3 switch between Drums, Bass and Melody, and Esc closes it.

## Run it
Open `index.html` in any modern browser, or turn on **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).

Your songs and videos stay on your device and are never uploaded.

### About links
- **Direct file links** (`https://example.com/song.mp3`) are downloaded into your library.
- **YouTube, Spotify, SoundCloud, TikTok and Vimeo links** play through the sites' official players. They stream rather than download, since those sites don't allow downloads, so they need internet. Some YouTube videos can't play outside YouTube because their owner turned that off.
- **Short share links** (`vm.tiktok.com`, `spotify.link`, `on.soundcloud.com`) need to be opened first. Then copy the full link.
- Apple Music, JioSaavn, Deezer and similar services don't let other apps play their music, so their links can't be added.
