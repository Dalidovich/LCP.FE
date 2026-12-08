# LCP.FE — Frontend for Local Cinema Player

## Overview

Angular 21 standalone application that serves as the web UI for LCP.BE. Browses, edits metadata, and plays local video files streamed from the .NET backend.

## Architecture

```
src/
├── main.ts                          # Bootstrap (standalone)
├── index.html
├── styles.scss                      # CSS custom property theming (dark/light)
└── app/
    ├── app.config.ts                # App config (router, HttpClient)
    ├── app.routes.ts                # Route definitions
    ├── app.ts / .html / .scss       # Root component (password gate, app logo)
    ├── models/
    │   ├── video.ts                 # VideoDto, VideoType, UpdateVideoRequest, PagedResult
    │   ├── collection.ts            # CollectionDto
    │   ├── settings.ts              # SettingsDto
    │   ├── watch-record.ts          # WatchRecord, WatchSegment
    │   ├── compilation.ts           # Compilation, CompilationMoment
    │   └── production-info.ts       # ProductionInfoDto
    ├── services/
    │   ├── video.service.ts         # Video CRUD + stream/preview/thumbnail URLs
    │   ├── tag.service.ts           # Tag CRUD
    │   ├── collection.service.ts    # Collection CRUD
    │   ├── settings.service.ts      # Settings + login / logout / session
    │   ├── auth.service.ts          # `unlocked` signal shared by root component and interceptor
    │   ├── most-watched.service.ts  # Watch record submission (keepalive fetch)
    │   ├── compilation.service.ts   # Build compilation + stream URL
    │   └── production-info.service.ts # Studio CRUD
    ├── interceptors/
    │   └── credentials.interceptor.ts # withCredentials on /api + 401 handling
    ├── components/
    │   ├── video-list/              # / — paginated video grid (page in query params)
    │   ├── video-detail/            # /videos/:id — metadata editor
    │   ├── video-player/            # /videos/:id/play — HTML5 video player (anime 2x speed, most watched log)
    │   ├── compilation-player/      # /compilation — plays the spliced most watched moments
    │   ├── collection-browser/      # /collections, /collections/:id — browse collections
    │   ├── tag-manager/             # /tags — manage master tag list
    │   ├── settings/                # /settings — theme, anime speed-up, warm cache, most watched
    │   ├── production-info-manager/ # /studios — manage studio list
    │   ├── add-video/               # /add-video — upload new video files
    │   └── paginator/               # Reusable pagination component
    └── helpers/
        └── watch-tracker.ts        # WatchTracker — watched segments of one viewing
```

## Routes

| Path | Component | Description |
|---|---|---|
| `/` | — | Redirects to `/videos` |
| `/videos` | `VideoListComponent` | Paginated grid of videos |
| `/videos/:id` | `VideoDetailComponent` | Edit metadata (names, collection, episode, type, tags) |
| `/videos/:id/play` | `VideoPlayerComponent` | Stream video with HTML5 `<video>` |
| `/tags` | `TagManagerComponent` | Add/remove master tags |
| `/collections` | `CollectionBrowserComponent` | Browse collections with thumbnails |
| `/collections/:id` | `CollectionBrowserComponent` | Videos in a collection |
| `/compilation` | `CompilationPlayerComponent` | Compilation video + moment list |
| `/settings` | `SettingsComponent` | Theme, anime speed-up, warm cache, most watched |
| `/studios` | `ProductionInfoManagerComponent` | Manage studio list |
| `/add-video` | `AddVideoComponent` | Upload new video files |

## Backend API

API requests are proxied through the Angular dev server (`proxy.conf.json`) to LCP.BE at `http://localhost:5107`. See `LCP.BE/AGENTS.md` for full API reference.

### Endpoints consumed (from Swagger at `/swagger/v1/swagger.json`)

| Method | Route | Used by |
|---|---|---|
| GET | `/api/videos?search=` | — |
| GET | `/api/videos/paged?page=&pageSize=&tags=&search=` | VideoList |
| GET | `/api/videos/{id}` | VideoDetail, VideoPlayer |
| PATCH | `/api/videos/{id}` | VideoDetail |
| GET | `/api/videos/{id}/similar?page=&pageSize=` | VideoPlayer |
| GET | `/api/videos/{id}/stream` | VideoPlayer (as `<source>` URL) |
| GET | `/api/videos/{id}/preview?resolution=0\|1` | VideoList, VideoDetail, CollectionBrowser |
| GET | `/api/videos/{id}/thumbnail?t=&noCache=` | VideoList, VideoDetail, CollectionBrowser |
| POST | `/api/videos/{id}/regenerate-slices` | VideoDetail |
| GET | `/api/tags` | VideoDetail, TagManager |
| POST | `/api/tags` | TagManager |
| DELETE | `/api/tags/{tag}` | TagManager |
| GET | `/api/collections?page=&pageSize=` | CollectionBrowser |
| GET | `/api/collections/{collectionId}/videos?page=&pageSize=` | CollectionBrowser (videos in collection) |
| GET | `/api/Settings` | App (theme bootstrap) |
| PUT | `/api/Settings` | Settings |
| POST | `/api/Settings/check-password` | Password gate (login) |
| POST | `/api/Settings/logout` | — |
| GET | `/api/Settings/session` | App (gate bootstrap) |
| POST | `/api/most-watched` | VideoPlayer (via `MostWatchedService`, keepalive `fetch`) |
| POST | `/api/compilation?rebuild=` | CompilationPlayer |
| GET | `/api/compilation/{id}/stream` | CompilationPlayer (as `<video>` src) |
| POST | `/api/videos/new` | AddVideo |
| GET | `/api/videos/random` | App (`Random` button; clicks ignored while a request is pending) |
| GET | `/api/production-info` | ProductionInfoManager |
| POST | `/api/production-info` | ProductionInfoManager |
| DELETE | `/api/production-info/{studio}` | ProductionInfoManager |

**Backend schemas** (from Swagger):
- `SettingsDto` has 8 fields: `theme`, `animeSpeedUp`, `warmCache`, `randomSort`, `debug`, `statisticsMode`, `mostWatched`, `videoTypeFilter`
- `WatchRecordRequest`: `{ videoId: string, segments: { start: number, duration: number }[] }`
- `VideoDto` additionally has `previewSlices` (`PreviewSlice[]` with `start`+`duration`)
- `PreviewResolution` enum: `0` (default), `1`
- `PasswordRequest`: `{ password: string }`
- `PagedResult<T>`: `items`, `page`, `pageSize`, `totalCount`, `totalPages` (readOnly)

## Data Model

See `LCP.Domain/Entities/` in the backend repo for the full `VideoMetadata` schema. The frontend mirrors it in `src/app/models/video.ts`.

## Key Conventions

- **Standalone components only** — no NgModules
- **No tests** — project does not use any test runner; `skipTests: true` in `angular.json`
- **No unit test scripts** — `package.json` has no `test` script (only `ng`, `start`, `build`, `watch`)
- **API proxy** — `/api/*` proxied to LCP.BE via `proxy.conf.json`
- **No comments in code** — keep source files clean
- **Router‑based navigation** — no modals or overlays for edit/play
- **Signal-based state** — all component state uses Angular signals, no NgRx or BehaviorSubjects
- **Back navigation** — back buttons use `Location.back()` (not absolute `routerLink`) to preserve history
- **Page as query param** — video list page number is stored in `?page=` query param (browser-history friendly)
- **Password gate** — server-enforced. The password is never stored client-side; login sets an HttpOnly cookie and `GET /api/Settings/session` decides the initial gate state on load. `unlocked` in `AuthService` is a UI convenience only
- **Credentials interceptor** — `credentialsInterceptor` (registered via `withInterceptors`) sets `withCredentials` on every `/api` request and resets `unlocked` on any `401`
- **Most watched log** — `VideoPlayerComponent` feeds `timeupdate` (with `el.seeking`) and `seeking` into a `WatchTracker` created right before `el.load()`. Only playback extends a segment. A `timeupdate` fired while `el.seeking` is true, or the first one after a `seeking` event, only marks where playback resumes: Chrome's native timeline pauses on press and fires `timeupdate` with the new position before `seeking`, and a drag seeks on every mouse move, so counting those as progress drags the segment along with the thumb. When playback resumes, the segment continues if the resume point is within 1 s of its end and the total skipped distance stays under 1 s; otherwise it closes and a new one starts. Pause does not split. The record is sent once per viewing: on `loadVideo` for the previous video, `clearVideo`, `ngOnDestroy` and `pagehide` (which also starts a fresh tracker in case the page comes back from bfcache). It is sent only when `mostWatched` was on at the latest settings fetch, which happens on every video load. Sending uses `fetch` with `keepalive`, not `HttpClient`, so the request survives page unload; same-origin cookies go along by default. Raw fractional seconds go to the backend, which owns the 5 s threshold and the rounding
- **Per-video subscriptions** — `VideoPlayerComponent.videoChange$` fires on every route `id` change and on destroy. Requests tied to the current video (similar, collection, settings, post-load timers) use `takeUntil(videoChange$)`, so a stale response can never overwrite the next video's state. User-initiated writes (PATCH) stay on `destroy$`
- **Compilation** — `Compilation` header link (next to `Random`, same `.random-btn` style) opens `/compilation`. On init it POSTs `/api/compilation` (reuses the stored build when unchanged); `Rebuild` sends `rebuild=true`. The POST is synchronous and may take minutes; `404` → "not enough watch data". The current moment is derived from `currentTime` vs `offset` + `duration / speed`; `start`/`duration` stay source timecodes, `speed > 1` renders a `2x` badge (anime with `animeSpeedUp` on); clicking a moment seeks to its `offset`. The component does no watch tracking and never touches `LastTimeWatched`, so compilation playback cannot feed back into `mostWatched.json`
- **CSS custom property theming** — `data-theme="dark|light"` toggles CSS variables on `:root`
- **SCSS styles** — component-scoped stylesheets (`.btn`, `.back`, `.container` duplicated per component)
- **Prettier** — `.prettierrc` config present at root (`printWidth: 100`, `singleQuote: true`)

## Build & Run

```bash
npm install
npm start          # ng serve --host 0.0.0.0 --proxy-config proxy.conf.json → http://localhost:4200
```

Requires `LCP.BE` running on port 5107.

## Package Dependencies

- `@angular/*` 21.2.x
- `rxjs` ~7.8.0
- `typescript` ~5.9.2
- `prettier` ^3.8.1 (dev)

## Project References

```
LCP.FE  ← HTTP →  LCP.BE  (.NET 9, port 5107)
```
