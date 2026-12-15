# Jellyfin client: build plan

## Context

**Tidepool** (`github.com/anthony81799/tidepool`) is a custom Jellyfin client for web, Linux desktop, Android, and Fire TV. It doubles as a hands-on project for the "2026 Learning Roadmap" (Obsidian: `Main Notes/Programming/2026 Learning Roadmap.md`). Each language gets the job its roadmap phase is about:

| Language       | Roadmap focus                                     | Job in this app                                                                                                                |
| -------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **TypeScript** | Architecture, DDD, type-level programming         | The one UI codebase (all platforms), domain model, players and readers                                                         |
| **Rust**       | Systems, FFI, Tauri (Phase 2 Project 5)           | Tauri 2 shell for desktop, Android, and Fire TV; native plugins (secure token storage, offline downloads, media-session/MPRIS) |
| **Go**         | Cloud, concurrency, gateway (Phase 1 capstone)    | "Companion" service: book reading positions, home-feed aggregation, job dispatch, Prometheus metrics, serves the web build     |
| **Python**     | Data, async, video processing (Phase 4 Project 4) | Workers: intro/outro detection fallback, watch/listen stats and recommendations, dev tooling (seed a test server with media)   |

## Architecture (decided)

- The Jellyfin server (C#, existing) remains the source of truth for the library, streams, progress, watched/played state, and favorites.
- Clients call **Jellyfin directly** for everything Jellyfin already does. They call the **Go companion only for extras**. If the companion is down, the app still works with fewer features. Proxying video through Go would add latency and a single point of failure.
- UI: **TypeScript + React (Vite)**, using the official `@jellyfin/sdk`. Ship it as a plain web app on the web. Wrap it in **Tauri 2** for Linux, Android, and Fire TV (Fire TV is an Android build with a TV launcher entry and D-pad focus navigation).
- Video: `hls.js` for transcoded streams, direct play when the device profile allows, and **JASSUB** (libass compiled to WASM, the same library jellyfin-web uses) for ASS subtitles. Trickplay (seek-preview thumbnails) comes from the server's native trickplay data. Skip intro/outro comes from the server's **Media Segments** API.
- Books: **foliate-js** (EPUB, MOBI, AZW3, FB2, CBZ) and **pdf.js**. The Go companion stores the precise reading position (EPUB CFI or PDF page). The percentage is also written back to Jellyfin so other clients see progress.
- Music: a queue/player service in TypeScript. "Play artist" pulls all of the artist's tracks, then shuffles them or orders them by album.
- Go companion: SQLite storage. Auth passthrough: it validates the caller's Jellyfin token against the server, so it never stores passwords.
- Python: managed with `uv`. Workers pull jobs from the Go companion over HTTP (or gRPC once you reach roadmap Go Project 2).
- Server support: **Jellyfin 12.x** only (it runs the real library). 10.11 and older are out of scope.

## Blockers / risks (read before starting)

1. **DRM Kindle files (KFX, DRM-protected AZW) cannot be supported.** Only DRM-free MOBI and AZW3 can be read. Plan for DRM-free files.
2. **Fire TV target: Insignia 43" F50 Series 4K Fire TV.** It runs Fire OS (Android-based), not Vega OS, so a Tauri Android APK can be sideloaded. Check the exact version under Settings → My Fire TV → About: Fire OS 7 is based on Android 9, Fire OS 8 on Android 11. That version sets the minimum Android version and the WebView features you can rely on.
3. **Android/Fire TV WebView playback.** MSE/HLS works, but direct-play codec support varies by device, so the device profile must lean on server transcoding. Fallback: a Tauri plugin that bridges to Media3/ExoPlayer. That plugin needs Kotlin, which is outside the four languages.
4. **Skip intro needs segment data.** Native-first: install the Intro Skipper plugin on the server. The Python detector is the learning track and an optional fallback.
5. Verify every endpoint against **your 12.x server's** OpenAPI spec (`/api-docs`), not against tutorials. Endpoints have moved between 10.8, 10.9, 10.10, 10.11, and 12.0.
6. **12.0 client breaks** (release notes): `/emby/` and `/mediabrowser/` prefixes removed; legacy authorization off by default (use the `Authorization` header); `GET /QuickConnect/Initiate` removed (use POST); the same `GetItems` query can return different results than on 10.11; `GetArtists`/`GetAlbumArtists` obsolete; version strings no longer start with `10.`.
7. **SDK version:** use `@jellyfin/sdk` 1.0.x, which its README maps to Jellyfin 12.x.

## Build order (decided 2026-12-14)

Phase numbers stay as they are, but the work happens in this order. The reasons are in `USE_CASE.md`.

1. Two short experiments, because either can change the architecture: Tauri on the Linux desktop playing a 4K HEVC remux and an ASS episode, and a minimal Android Auto app that lists and plays one playlist.
2. Phase 2 video basics, plus the simple Home (Continue Watching / Next Up and library tiles).
3. Phase 7 basic desktop build.
4. Phase 3 music, with Phase 8 Android and Android Auto.
5. Phase 5 books, with series.
6. Phase 9 Fire TV.
7. Everything else. No feature is dropped: SyncPlay, lyrics, sleep timer, playback speed, subtitle styling and search, audiobooks, comics, stats, the Python intro detector, and offline downloads all stay in scope.

Phase 4 (Go companion) starts when a step first needs it, which is likely reading positions or series data in step 5.

## Phased plan (each phase ends with something that runs)

### Phase 0: Workspace and tooling

- Run `git init` and create a monorepo: `apps/web` (TS), `apps/tauri` (Rust shell), `services/companion` (Go), `workers/` (Python), `packages/core` (shared TS domain + API layer), `docs/`.
- Pin toolchains with `mise`: Node LTS + pnpm, Rust stable + Android targets, Go, Python + uv.
- VSCodium: create a multi-root `.code-workspace` with one root per language. Install these extensions from Open VSX: rust-analyzer, Go, Python + Ruff, Oxc (oxlint), Prettier, Tauri, Even Better TOML, EditorConfig.
- Add one task runner (`just`) with `dev`, `test`, and `lint` targets per package. Add pre-commit hooks for formatting.
- Run a **dev Jellyfin server in Podman** with a small sample library: a TV episode with ASS subtitles, a movie, an album with lyrics, an EPUB, a PDF, an AZW3, a CBZ and a CBR, and an audiobook with chapters. Enable trickplay. Install the Intro Skipper and OpenSubtitles plugins. Create a second, parental-restricted user.
- Done when: `just dev` starts the empty web app and the Jellyfin container comes up.

### Phase 1: TS core (web)

- Server discovery or manual URL entry, login with **Quick Connect** or username/password, and token persistence.
- **Multiple servers and users:** a saved-server list, a user picker, and fast switching that keeps a separate session per server and user.
- Domain layer in `packages/core`: Item, Series/Season/Episode, Movie, Album/Artist/Track, Book, Comic, Audiobook/Chapter, and UserData. Map SDK types into your own types so the UI never touches raw DTOs. This is the DDD practice.
- Library browse, item detail pages, posters and backdrops.
- **Search across all media types**, with results grouped by type.
- **Parental controls:** the server enforces them. The client must never cache or show items across users, and must handle "not allowed" responses cleanly.
- Done when: you can log in to two servers as two users, browse every library, search, and see artwork, and the restricted user can't see restricted items.

### Phase 2: Video playback

- Device profile, then the playback-info request, then a direct-play or HLS decision.
- Seeking, audio/subtitle track selection, ASS rendering through JASSUB, trickplay hover thumbnails.
- **Quality/bitrate selection** (auto plus manual caps), which re-requests playback info. **Playback speed.**
- **Subtitle styling** for non-ASS subtitles (size, color, background, position), saved per user. ASS subtitles keep their own styling.
- **External subtitle search and download** through the server's remote-subtitle API (needs the OpenSubtitles plugin).
- Progress reporting (start, periodic updates, stop) so resume works. Skip intro/outro buttons driven by media segments.
- **Default tracks:** English audio and subtitles; for anime, Japanese audio with English subtitles. Don't rely on the file's default flags.
- **Subtitles from the first line:** request the subtitle track and fonts early, and show a loading state. Image-based subtitles (PGS) need a renderer besides JASSUB.
- **Simple Home:** Continue Watching / Next Up plus library tiles. Play on a series starts the first unwatched episode.
- **Auto-play the next episode** with an "Up next" countdown. **Skip credits** jumps straight to the next episode.
- Done when: an episode with ASS subtitles plays, resumes where you stopped, offers skip intro, and skipping credits starts the next episode.

### Phase 3: Music

- Persistent queue, gapless playback where possible, playlists (view and edit), play-all and shuffle for an artist, album view.
- **Queue resume:** same playlist, shuffle order, and position after a restart, with no repeats. Must handle playlists of 4,500 songs.
- **Volume leveling** between songs.
- **Queue editing:** reorder, remove, play next, add to end, and clear.
- **Lyrics:** synced lyrics that highlight the current line, with a fallback to plain text.
- **Sleep timer:** a set number of minutes or end of track, applied to music, audiobooks and video alike.
- Media Session API for OS media keys.
- Done when: you can play an artist end to end, edit the queue, follow synced lyrics, and the queue survives a page reload.

### Phase 4: Go companion (roadmap Go Phase 1)

- HTTP service with token-passthrough middleware, SQLite, and a reading-position API.
- An aggregated "home" endpoint that fans out to Jellyfin with goroutines: continue watching, next up, recently added, and continue reading.
- `/metrics` in Prometheus format, structured logs, and rate limiting (gateway-capstone concepts).
- A job queue that Python workers pull from (the Distributed Task Queue concepts).
- Done when: the web app's home screen loads from the companion and falls back to direct Jellyfin calls when the companion is down.

### Phase 5: Books, comics, audiobooks

- foliate-js reader for EPUB, MOBI, and AZW3; pdf.js for PDF; cover art.
- **Series:** browse books by series in reading order. A book can belong to more than one series. The trusted series data is in LazyLibrarian, so the companion may have to supply it.
- Reader settings: font, size, theme, and paged vs. scroll mode.
- **Comics:** CBZ through foliate-js. CBR is a RAR archive and needs a separate decoder (a libarchive WASM build on web, or a Rust crate in Tauri). Check the current options before choosing. Add a comic view mode: fit width or height, two-page spreads, right-to-left for manga.
- **Audiobooks:** reuse the Phase 3 audio engine, adding a chapter list, chapter skip, ±30 s jumps, speed control, and resume through the normal Jellyfin progress reporting.
- Positions saved to the companion and percentage mirrored to Jellyfin.
- Done when: you can open each book and comic format and it reopens at the exact spot, and an audiobook resumes mid-chapter.

### Phase 6: Cross-cutting user state

- Mark watched/read/played, favorite, and unmark on every item type, from both list and detail views.
- **Home rows:** Continue Watching, Next Up, Recently Added (per library), Continue Reading, Continue Listening, and Favorites. Continue Watching / Next Up ships in Phase 2; the other rows are optional and off by default.
- Done when: state set on web shows up in the official Jellyfin app, and the home rows update right after it changes.

### Phase 7: Tauri desktop (roadmap Rust Phase 2)

- Wrap the web app in Tauri 2. Write Rust plugins for OS keyring token storage, MPRIS media controls, and an offline download manager (concurrent downloads, resume, checksums).
- **Offline downloads** for video (at a chosen transcode quality), music (albums and playlists), books, comics and audiobooks. Show storage used and allow deleting downloads.
- **Offline progress sync:** while offline, write progress, played and favorite changes to a local outbox. Replay it on reconnect, with the newest timestamp winning on conflicts. The web build gets a lighter offline mode later, or none.
- **When the server can't be reached,** the app opens to the downloaded items instead of an error. Streaming is always the default, and downloading is never required to play or read something.
- If the WebView can't play 4K HEVC smoothly, use libmpv behind a Rust plugin.
- Package as an RPM.
- Done when: the desktop build plays video and music, downloaded items play with the network off, and progress made offline appears on the server after reconnecting.

### Phase 8: Android

- Tauri Android build, a touch-friendly responsive layout, a background-audio notification, and downloads (with the same offline behavior as Phase 7).
- **Android Auto:** browse playlists, play, and resume the last queue when the car starts. Probably needs a native Kotlin media service (not verified).
- Done when: a signed APK installs on your phone and music keeps playing with the screen locked.

### Phase 9: Fire TV

- Target device: Insignia 43" F50 (Fire OS). Enable Developer Options and ADB debugging on the TV, then sideload over ADB on your LAN.
- Leanback launcher entry, a 10-foot UI, D-pad spatial focus navigation (a focus-management layer in TS), and remote play/pause/seek keys.
- Quick Connect as the default TV login.
- Device profile tuned to what the TV actually reports. The panel is 4K, but test HEVC, HDR, and the audio codecs before allowing direct play.
- Done when: the remote alone can browse, play, seek, and skip intro.

### Phase 10: Python workers (roadmap Python Phase 4)

- Intro/outro detector using audio fingerprinting across the episodes of a season. Results are posted as segments to the companion and used only when the server has no segments for that item.
- A stats/recommendations worker that produces a "Wrapped"-style summary.
- A dev seeding script for the test server.
- Done when: an episode without server segments still shows skip intro.

### Phase 11: SyncPlay (watch together)

- Join or create SyncPlay groups through the Jellyfin API. Listen to the server's WebSocket for group commands, and keep play, pause, and seek in sync with drift correction.
- Must work with the official Jellyfin clients in the same group.
- Done when: the web app and the official Android or web client stay in sync through pause, seek, and buffering.

### Phase 12: Hardening

- Tests: unit tests per language, plus Playwright end-to-end tests against the Podman Jellyfin.
- CI with Forgejo or GitHub Actions.
- Error and offline states, accessibility pass, release builds.

## Feature scope (all in)

| Feature                                                             | Phase   |
| ------------------------------------------------------------------- | ------- |
| Video playback, ASS subtitles, trickplay, seeking, skip intro/outro | 2       |
| Audio/subtitle track and quality selection, playback speed          | 2       |
| Subtitle styling, external subtitle search                          | 2       |
| Auto-play next episode, skip credits to next                        | 2       |
| Music: streaming, playlists, play-all for an artist                 | 3       |
| Queue editing, lyrics, sleep timer                                  | 3       |
| Books (EPUB, PDF, MOBI, AZW3), cover art                            | 5       |
| Comics (CBZ, CBR)                                                   | 5       |
| Audiobooks with chapters                                            | 5       |
| Resume everywhere                                                   | 2, 3, 5 |
| Mark watched/read/favorite, home rows                               | 6       |
| Search, Quick Connect, multiple users/servers, parental controls    | 1       |
| OS media controls (Media Session, MPRIS, Android notification)      | 3, 7, 8 |
| Offline downloads plus offline progress sync                        | 7, 8    |
| SyncPlay                                                            | 11      |
| Android Auto                                                        | 8       |
| Volume leveling, queue resume                                       | 3       |
| Book series                                                         | 5       |

## Progress

- Current phase: **2: Video playback** (Phase 1 done 2026-11-16). Next: device profile, then the playback-info request, then the direct-play or HLS decision. Basic item detail (getItem, ItemDetail, opened from the grid, scroll restored on Back) is committed. Children on detail pages (committed; checked in the browser 2026-11-15 as `amason`: series → season → episode and Back ×3, album tracks numbered 4/8/9, movie shows no children error, grid scroll restored, child pages open at the top, no console errors): core `getItemChildren` (non-recursive `parentId`, sorted by ParentIndexNumber/IndexNumber/SortName; only called for series/season/album because a leaf `parentId` returns the root CollectionFolders); `ItemDetail` lists numbered children; `Libraries` keeps an `openItemIds` stack so Back returns to the parent, scrolls to the top on open, and restores the grid scroll position. oxlint rules added (array-callback-return, no-unused-expressions for JSX, object-shorthand, no-nested-ternary, import/no-duplicates, unicorn/consistent-function-scoping, strict-boolean-expressions with nullable boolean/string/object allowed); pre-commit runs lint and both type-checks. `apps/tauri` can wait for Phase 7.
- Visual redesign (2026-11-18, done by Claude at the user's request; modern UI is a standing goal). Dark-only neutral graphite palette (user picked it from four options on 2026-11-18) with coral actions and teal focus, self-hosted Instrument Sans Variable with 75% condensed titles, a left rail (top bar under 760px) with library icons, a Home with search and library tiles, poster grids shaped by kind (2:3, square, 16:9) with skeleton loading, and detail pages with a full-bleed backdrop that fades into the page, the poster set over its bottom edge, season posters for series, and numbered episode/track rows with runtimes. The login screen has a large wordmark, saved-account rows, and a Quick Connect code panel. Checked in the browser at desktop and 400px widths: Home, Shows → series → season, Music → album, search "e", Switch account and log back in, no console errors. Later screens (player, queue, reader) should reuse these tokens and classes in `index.css` and `App.css`.
- Phase 1: **TS core (web)** (started 2026-11-08, done 2026-11-16)
  - Done (2026-11-08): `@jellyfin/sdk` 1.0.2 and axios added to `packages/core`. `login(url, username, password)` maps `AuthenticationResult` to a domain `Session` (`serverUrl`, `serverId`, `userId`, `userName`, `accessToken`) and throws if a field is missing. It type-checks. A wrong password returns HTTP 401 on 12.4, although the spec only lists 200 and 503.
  - Done (2026-11-08): `login` takes an options object with `deviceId` and `deviceName` supplied by the app. Token test on 12.4 with one shared device ID (via `curl`, same login request as the SDK): logging in again as the same user revoked that user's earlier token (401), and another user's token on that device ID stayed valid (200). One device ID per install works for user switching, and the session store must replace a user's token on re-login. Not tested: whether re-login ends another user's live playback session on the same device ID (the source suggests it might), so recheck in Phase 2.
  - Done (2026-11-08): `login` returns a `LoginResult` discriminated union (`invalid-credentials`, `unreachable`, `server-error`, `invalid-response`) so the UI never sees Axios errors. `apps/web` has a `LoginForm` and `getDeviceId()` (one UUID per browser, in `localStorage`). Checked in the browser: correct login for both users, wrong password, and an unreachable server each show the right result.
  - Done (2026-11-09): `apps/web/src/session.ts` saves one `Session` in `localStorage` (`tidepool.session`) with an `isSession` guard. `App` shows the login form or the logged-in view with Log Out, and the Vite boilerplate is gone. Checked in the browser: login survives a reload, logout clears it and keeps `tidepool.deviceId`, and corrupted or wrong-shape stored values fall back to the login form.
  - Done (2026-11-09): `checkSession` in core calls `GET /Users/Me` and returns `valid`, `revoked` (401 only), or `unknown`. `App` checks whenever the session changes and logs out only on `revoked`. Checked in the browser: a valid token stays logged in, a token revoked by logging in again on the same device ID returns to the login form and clears storage, and an unreachable server stays logged in.
  - Done (2026-11-10): Quick Connect login. Core has `startQuickConnect`, `checkQuickConnect` (`pending`/`approved`/`expired`; only a 404 counts as expired, other errors keep polling) and `completeQuickConnect` (returns `LoginResult`). `LoginForm` shows the code and polls every 3 s with a self-rescheduling `setTimeout` and effect cleanup. Checked in the browser on 12.4: approving the code as `restricted` logs in and survives a reload; restarting the server mid-poll keeps polling while it's down, then shows "This code has expired" (pending requests live in memory, so a restart is a quick way to test expiry); a new attempt clears the message. On 12.4, `AuthenticateWithQuickConnect` returns 404 before approval (not in the spec), and Initiate needs the `Authorization` header (400 without it).
  - Done (2026-11-11): multiple saved sessions. `apps/web/src/session.ts` stores `{ active, sessions }` in `tidepool.sessions`, keyed by `serverId/userId`, using pure `upsertSession` and `removeSession`; the old `tidepool.session` key is deleted on load. `App` has Switch account, Log Out (removes only that account), and a picker of saved accounts above `LoginForm`. Checked in the browser against two servers (`:8096` and a second empty 12.4 container on `:8097`): three accounts saved, switching works without a password, they survive a reload, logging in again replaces the entry (new token, no duplicate), logging out keeps the others, invalid JSON and wrong-shape values fall back to an empty list, and a token revoked from outside is removed when that account is picked.
  - Done (2026-11-12): domain layer in `packages/core/src/items.ts`. `Item` is a shared base plus a union on `kind` (movie, series, season, episode, artist, album, track, audiobook, comic, book), along with `UserData`, `toUserData` and `toItem` (returns `null` for unmapped types or a missing Id/Name/ServerId). On 12.4, CBZ/CBR are `Type: "Book"` with no container, so the comic/book format comes from `Path`'s extension (query needs `fields=Path`; the restricted user gets it too). Chapters need `fields=Chapters`. Checked against all dev-server items. `isKind` was dropped because TS infers narrowing in `filter`. Later: the server reports nonsense runtimes for books and 0 for some artists/series.
  - Done (2026-11-14): library browse. Core `api.ts` (`Session`, `createApi`) and `library.ts` (`Library`, `getLibraries`, `getLibraryItems`, `imageUrl`). `apps/web/src/Libraries.tsx` shows library buttons, then a CSS-grid poster grid with Back; `App` mounts it with `key={sessionKey(active)}`. Checked in the browser on 12.4: `amason` sees all 5 libraries (Anime 1, Books 6, Movies 1, Music 1, Shows 1), all posters load, and the AZW3/PDF show the name only. `restricted` sees empty Anime and Shows (the server also returns 0 series) and the rest the same. Switching accounts with a grid open doesn't carry the grid over.
  - Done (2026-11-15): search. `packages/core/src/search.ts` has `searchItems` (GetItems with `searchTerm`, trimmed, `includeItemTypes` from the shared `MAPPED_ITEM_TYPES` in `items.ts`, `fields=Path`, `limit: 100`) and `groupByKind` (cast-free reduce into optional per-kind buckets via a generic `add` with `NoInfer`). `apps/web/src/Search.tsx` owns the term, debounces 300 ms with `clearTimeout` plus an `ignore` flag, and renders a `<search>` landmark with one `<section>` per kind in a fixed `KIND_ORDER` (labels checked with `satisfies Record<ItemKind, string>`), plus "Search failed" (`role="alert"`) and "No results". `Libraries` no longer early-returns `ItemDetail`: the list stays mounted under `hidden`, and `Search` sits in its own wrapper hidden while a library is open, so the term and results survive item detail and library Back without a refetch. Checked in the browser as `amason`: "e" gives 9 groups (Shows 2, Seasons 2, Episodes 6, Artists 2, Albums 1, Tracks 3, Books 3, Audiobooks 1, Comics 2), opening a result and pressing Back keeps the term and groups, and so does opening and leaving Movies. On 12.4 search matches names only (episodes don't match their series name), the server applies parental filtering, and `limit` is a total across types. Not tested: `restricted` search results, scroll restore on a page long enough to scroll.
  - Done (2026-11-15): follow-up cleanup. `startQuickConnect` maps Initiate's 401 to a new `quick-connect-disabled` reason (probed on 12.4: 401 with `QuickConnectAvailable` off, 200 back on). `LoginForm` has labels and a `Record<LoginFailure["reason"], string>` of messages shown with `role="alert"`. Core `logout` calls `POST /Sessions/Logout` (ReportSessionEnded, 204) and ignores network errors; Log Out calls it before removing the local session. Checked: after Log Out the server logs "Logging out access token" and `/Users/Me` with that token returns 401. `Libraries` shows "Loading" until libraries or items arrive. `PosterTile.tsx` replaces the tile markup duplicated in `Search` and `Libraries`. Base button, input and login form styles live in `index.css`. Checked in the browser: wrong password and unreachable server messages, the loading state, and poster tiles in a library grid.
  - Done (2026-11-16): backdrops. Core `items.ts` adds `ImageRef` (`itemId`, `tag`) and `Item.backdrop`, mapped by `toBackdrop`: the item's own `BackdropImageTags[0]` with its `Id`, else `ParentBackdropImageTags[0]` with `ParentBackdropItemId` (on 12.4 GetItems returns all three without `fields`, and items with no backdrop send `[]`, not `null`). `library.ts` exports `ImageType` (`"Primary" | "Backdrop"`), and `imageUrl` takes it as a last parameter that defaults to `"Primary"`. `ItemDetail` shows a full-width 16:9 `.item-backdrop` above the poster; `.item-poster` uses `align-self: center` because `#root` is a flex column and was stretching the poster to full width. Checked against dev-server DTOs: the movie, both series and Kelsea Ballerini have their own backdrop, seasons and episodes inherit the series backdrop, and albums, tracks, books and audiobooks have none (12.4 doesn't pass an artist's backdrop down to albums). Checked in the browser as `amason`: Stargate Origins shows its backdrop at 1124×632 with no horizontal scroll, Episode 4 loads the series backdrop, and there are no console errors. Backdrop URLs load without a token. Only the first backdrop is used; showing several would need `/Images/Backdrop/{index}`, because the SDK's `getItemBackdropImageUrls` only varies `tag`.
  - Done (2026-11-16): server address completion. Core `api.ts` has `createJellyfin` (shared by `createApi`), and `auth.ts` has `findServer` → `ServerResult` (`{ ok: true; url }` or `LoginFailure`), using `discovery.getRecommendedServerCandidates` and `findBestServer`; no server found is `unreachable`. That call never rejects: request errors become BAD scores, and invalid input logs a `console.warn` and yields no candidates. `LoginForm` resolves the address before `login` and `startQuickConnect`, stores the resolved URL for Quick Connect polling, and clears old messages on submit. The resolved address ends in `/` (shown in the header; the SDK strips it from request URLs, and accounts are keyed by `serverId/userId`, so re-login replaces the old entry). Checked in Node: `http://127.0.0.1:8096`, `127.0.0.1:8096` and `127.0.0.1` resolve to `http://127.0.0.1:8096/`; `127.0.0.1:9999`, garbage and empty are `unreachable`. Checked in the browser: password login with `127.0.0.1` and `127.0.0.1:8097`, Quick Connect with `127.0.0.1` approved as `restricted` (polls go to `:8096`), and `127.0.0.1:9999` shows "Couldn't reach the server". Each failed `https://` candidate logs a network error in the console. Not checked: `https://jellyfin.home` in the browser (Node rejects its certificate; curl reaches it).
  - Done (2026-11-16): Phase 1 "Done when" check in the browser. Two servers and three accounts (`amason` and `restricted` on `:8096`, `admin` on `:8097`). `amason` sees Anime 1, Shows 1, Movies 1, Music 1 and Books 6, with every poster loading, and search "e" gives 9 groups. `restricted` sees empty Anime and Shows, the same Movies, Music and Books, and search "e" gives 6 groups with no shows, seasons or episodes. As `restricted`, every blocked parent fails `getItem` with 404 before children are requested, so the GetItems 401 is unreachable in the current UI and needs no mapping.
  - SDK imports: API helpers aren't reachable from the package entry point, so import them by path (`@jellyfin/sdk/lib/utils/api/authentication-api`). Editor auto-import doesn't find them until one is imported.
- Phase 0: **Workspace and tooling** (server setup complete 2026-11-08)
  - Done: git repo; toolchains pinned (`mise.toml`, `rust-toolchain.toml` with Android targets, pnpm via `packageManager`); dev Jellyfin running in Podman (`docs/podman-run.txt`), setup wizard complete.
  - Done (2026-11-01): pnpm workspace; `apps/web` (Vite react-ts, TS 7) builds; `packages/core` linked via `workspace:*` and imported by web; oxlint at the root with React rules scoped to `apps/web/**`.
  - Done (2026-11-01): `packages/core` standalone type-check (`pnpm -F @tidepool/core typecheck`); project named Tidepool, remote `github.com/anthony81799/tidepool` (public, GPL-3.0, default branch `main`); `services/companion` Go module (`github.com/anthony81799/tidepool/services/companion`, Go 1.27.3) builds and vets clean, with the binary ignored at `/services/companion/companion`; `workers/` uv package (`src/` layout, `uv run workers` works, `__pycache__/` ignored).
  - Done (2026-11-02): root `justfile` with `jellyfin`, `dev`, `lint`, `test` (tools run per package via `pnpm -F`, `go -C`, `uv run --directory`); workers dev deps ruff + pytest and a smoke test. `just dev` brings up Jellyfin and Vite, which meets Phase 0's done condition.
  - Done (2026-11-07): oxlint pinned to exactly `1.92.0`; oxfmt `0.77.0` (beta, exact pin, defaults, `.oxfmtrc.json`) formats TS/JSON/CSS/YAML/TOML/Markdown, and the repo is formatted. `just fmt-check` runs `gofmt -l` in a shebang recipe so gofmt errors fail it, plus `just --fmt --check`, `pnpm fmt --check`, and `ruff format --check` (moved out of `lint`).
  - Done (2026-11-07): `.githooks/pre-commit` runs `just fmt-check` on staged content only (`stash push --keep-index --include-untracked`; an EXIT trap runs `reset --hard` + `stash pop --index` only if the hook created a stash). `just setup` sets `core.hooksPath`. Tested: a badly formatted staged file is blocked, and the index, working tree, untracked files, and existing stashes survive in all staging layouts. Format-on-save in the editor can fix files before the hook sees them, so test with edits made outside the editor.
  - Done (2026-11-07): `tidepool.code-workspace` with five roots (`.`, `apps/web`, `packages/core`, `services/companion`, `workers`), format on save, and per-language formatters that match `just fmt-check`: Oxc (local oxfmt) for TS/JS/JSON/CSS/YAML/TOML/Markdown, gofmt via `golang.go`, Ruff, and rust-analyzer. Prettier and EditorConfig were dropped from the plan. Biome is disabled for the workspace (`biome.enabled: false`) because it conflicts with oxc and warns about the overlapping roots.
  - Done (2026-11-08): dev server moved to Jellyfin 12.4. Sample library in the git-ignored `dev/media`, copied from the real server: 16 items across Shows, Anime, Movies, Music, and Books, plus a CBZ built from the CBR's pages. Intro Skipper and Open Subtitles installed; `restricted` user capped at max rating 13 sees 10 of 16 items. Trickplay is enabled on the video libraries and stored outside the media folder, because `/media` is mounted read-only. Checked through the API and logs, not yet by playing anything in the web UI.
  - Skip-intro test media: The Irregular at Magic High School S03E11–13 has Intro and Outro segments. Stargate Origins S01E04–06 only has Outro segments.
- Dev server: **Jellyfin 12.4.0** (image tag `12.4`). OpenAPI spec at `/api-docs/openapi.json`, Swagger UI at `/api-docs/swagger/index.html`.
- Plugins for 12.x (checked 2026-11-08): Intro Skipper 12.0.6.0 (ABI 12.2) from `https://intro-skipper.org/manifest.json`, and OpenSubtitles 25 (ABI 12.0).
  - Use `http://127.0.0.1:8096`: `localhost` resolves to `::1` and the connection is reset (cause unconfirmed).
- Server discovery: UDP broadcast on port 7359 isn't possible from a browser, so LAN discovery moves to Tauri (Phase 7). The web build completes a partly typed address with the SDK's `jellyfin.discovery` (`findServer` in core).
- Insignia F50 runs Fire OS 8.1.8.5 (Android 11 base, checked 2026-11-15). WebView version not yet read (`adb shell dumpsys webviewupdate`).
- Open checks: Fire TV WebView version, CBR decoder choice, Open Subtitles account credentials on the dev server
