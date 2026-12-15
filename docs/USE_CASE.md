# What Tidepool has to get right

Notes from the homelab conversations (2026-06-22 to 2026-12-14, about 1,400 prompts) and the desktop client hunt (Aug to Sep 2026). Phase numbers refer to `PLAN.md`, which now has the build order and most of the gaps below.

**The bar:** play my media instantly, every time, with no setup. A missing feature is fine. A basic feature that is there but broken is what got every other client uninstalled.

## Why the other clients failed

| Client                 | Why it was dropped                                                                                                                                 |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Official web / desktop | Crowded UI full of unwanted sections. Skip-outro button hidden when "Up next" is on. Visual glitch after auto-advance. Still the desktop fallback. |
| Fladder                | Freezes in fullscreen, black screens, slow starts, ignored the subtitle language setting, ignored Hyprland keybinds and window rules               |
| Tsukimi                | Liked, but it never offered skip intro/outro                                                                                                       |
| Delfin                 | Fewer features than Tsukimi                                                                                                                        |
| jellyfin-mpv-shim      | Subtitles with no video, 90 s load timeouts, UI frozen for 37 s while the next episode opened                                                      |
| Kodi                   | TV interface on a desktop, crashed on launch                                                                                                       |
| Pelagica               | Didn't show subtitles that were selected                                                                                                           |
| Findroid (phone)       | Liked. One missing server field broke every item until the server was upgraded                                                                     |
| Finamp (phone)         | Over 1 minute to rebuild the queue when the car starts, volume swings between songs, random skips                                                  |
| Jellify (phone)        | Connect button did nothing and gave no feedback                                                                                                    |
| Ultrasonic (phone)     | Source errors, buffering, missing song duration, loses its place in the playlist and repeats songs                                                 |
| JellyBook (phone)      | Ignores book series, descriptions overlap the next book in the list                                                                                |
| Readest (phone)        | Works since 2026-12-14, but books must be downloaded first                                                                                         |

Feishin (desktop music) is the one that worked on the first try.

## Must-haves

### Video

1. **Starts right away.** Waiting minutes, or 90 seconds, is a failure. Show what is happening, time out early, and offer a retry.
2. **Subtitles from the first line, in any format.** The first play of an ASS file can stall while the server extracts the track and its fonts. Request both early (on the detail page, and for the next episode), and show a "loading subtitles" state instead of nothing.
3. **Right tracks by default.** English audio and English subtitles. Anime: Japanese audio and English subtitles. Don't trust the file's default flags. Subtitles stay switchable, never burned in by default.
4. **Skip intro and skip outro, on by default.** Show the outro button even when the segment runs to the end of the file and a next episode exists.
5. **The next episode starts and the UI never locks up.** Controls, Back, and close must work while the next stream opens.
6. **Full quality on the LAN.** 4K remuxes (about 50 Mbps) play smoothly with hardware decoding. Lowering the bitrate was explicitly rejected.
7. **Adapts away from home.** The remote path carries about 8 Mbps and the server caps remote clients at 6. Follow the server's decision and never force direct play.

### Home and watch state

1. **A quiet Home:** Continue Watching / Next Up, plus library tiles. Everything else is off unless turned on.
2. **Play on a series starts the first unwatched episode**, not the newest one.
3. **Unwatched badges show the count for the whole series.**
4. **Remove from Continue Watching** is an action on the tile.
5. **The right account, always visible.** A TV app once showed one user while saving plays to another.
6. **Never mark anything watched without a clear user action or real playback.** Episodes turned up watched that never were. The cause wasn't found, and a client's offline sync is one suspect.

### Music

1. **Android Auto.** Driving is the main way music gets used. `PLAN.md` doesn't mention it.
2. **Instant resume in the car:** same playlist, same shuffle order, same position, no repeats.
3. **No source errors.** If a track fails, retry, look it up again (upgraded files can get a new ID), then skip quietly.
4. **Always show duration and progress.**
5. **Even volume between songs, no gaps.**
6. **Playlists of 4,500 songs.** Ultrasonic crashed at about 6,000, so page the queue instead of passing it all at once.
7. **Original quality, streamed.** Downloading is optional, for when the server can't be reached. It must never be required.

### Books

1. **One app, all books, no download required.** EPUB, AZW3, MOBI, and PDF open in place. When a book exists in several formats, prefer the ebook over the PDF.
2. **Series are the main view**, in reading order. A book can belong to more than one series.
3. **Readable lists:** always clear which book a title and description belong to.

### Everywhere

- Works with default settings. No plugin, script, or config file needed for a basic feature.
- Errors say what failed. No dead buttons, no silent failures.
- A missing or unexpected server field breaks one item at most, never the whole screen.
- A server can have several addresses (LAN and public). Switch between them without logging in again.
- On the desktop: a normal window that follows Hyprland's rules and keybinds, shipped as an **RPM**. Flatpaks and AppImages were both rejected.
- Free, with no account sign-ups.

## Gaps found on 2026-12-14

| Gap                         | Now                                                    | Needed                                                                                                                 |
| --------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| Android Auto                | Not in the plan                                        | Add to Phase 8. Probably needs a native Kotlin media service, because the car screen can't show a WebView (check this) |
| Linux video engine          | Phase 7 assumes the Tauri WebView can play everything  | Unproven for 4K HEVC remuxes. Fallback: libmpv behind a Rust plugin (FFI practice)                                     |
| Image-based subtitles (PGS) | Only ASS and text are planned                          | "Any style" includes PGS. JASSUB doesn't cover it                                                                      |
| Book series                 | `Book` in `items.ts` has only a `format`               | Series name and position. The trusted series data is in LazyLibrarian, so the Go companion may have to supply it       |
| Home rows                   | Phase 6, six rows                                      | Move Continue Watching / Next Up into Phase 2 and leave the rest off by default                                        |
| Packaging                   | Phase 7 says Flatpak or AppImage                       | RPM                                                                                                                    |
| Volume leveling             | Not in the plan                                        | Add to Phase 3                                                                                                         |
| Likes and playlists         | Assumes Jellyfin has them                              | Liked songs were starred in Navidrome only. They need to be favorites in Jellyfin too                                  |
| Large libraries             | `getLibraryItems` loads a whole library in one request | The real book library has well over 1,000 items. Test against that size                                                |

## Build order (agreed 2026-12-14)

1. **Two short experiments first**, because either can change the architecture:
   - Tauri on the desktop playing a 4K HEVC remux and an ASS episode.
   - A minimal Android Auto app that lists and plays one playlist.
2. **Phase 2, cut to the video must-haves**, plus the quiet Home.
3. **A basic desktop build (from Phase 7).** This replaces the client used every day.
4. **Phase 3 music with Phase 8 Android and Android Auto.** Longest-running frustration: August to December.
5. **Phase 5 books on the phone**, with series.
6. **Phase 9 Fire TV.**

**Later, but still in scope:** SyncPlay, lyrics, sleep timer, playback speed, subtitle styling and search, stats and recommendations, the Python intro detector, audiobooks, and comics. They come after the basics work. Nothing is dropped.

**Offline downloads** are wanted as an option for when the server can't be reached. What got apps rejected was downloading being the only way to play or read something.

## What the app can't fix

Bad downloads, wrong metadata, wrong or missing subtitle files, wrong intro timestamps, server downtime, and slow home upload. The app should say which of these is happening, so a server problem doesn't look like an app bug.

## Done when

Two weeks of daily use without opening another client:

- [ ] Every episode starts within 3 seconds on the LAN (proposed number)
- [ ] The first subtitle line is never missed
- [ ] Intro and outro buttons appear whenever the server has segments
- [ ] 10 episodes auto-advance in a row without a freeze
- [ ] The car resumes the right song in the right queue within 5 seconds (proposed number)
- [ ] A book opens from its series page at the last position
- [ ] No settings changed to make any of this work

## Not checked yet

The dev server was down when this was written, so nothing here was tested against its API. Verify before building: Android Auto's requirements, WebView codec support on Linux, a PGS renderer, Jellyfin's volume-leveling data, and whether Jellyfin exposes series for books.
