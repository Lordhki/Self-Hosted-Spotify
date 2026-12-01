# Application architecture

## Current implementation

The frontend is a responsive, static listening-room prototype with sample playlist data, selection and metadata rendering, slider styling, three themes, persistent theme preference, ambient effects and visibility-aware wallpaper playback. Real audio playback, backend endpoints, persistent music data and deployment are not implemented yet.

## Technology direction

The core backend will use Go, initially its standard library (`net/http`, `encoding/json`, `os`, `io`, `log/slog`, `testing`, `httptest`). Go was selected for native compilation, resource efficiency, straightforward HTTP and JSON support, and maintainability. Actual resource consumption remains to be measured. C++ with cpp-httplib or Drogon was considered; `cpp/` contains only an earlier environment smoke test. Python remains an optional future tool for data processing and visualization, not a core runtime requirement.

Start with a modular monolith, serving the frontend and API from the same origin. Keep HTTP handling separate from application logic as actual features emerge. The browser owns playback and transient playback state; the backend owns catalog metadata, playlists and safe media delivery. Database, media processing and deployment choices are deferred to the relevant issues.

## API contract

[OpenAPI 3.1 specification](../api-contract.yaml), versioned under `/api/v1`:

- `GET /playlists`
- `GET /playlists/{playlistId}/tracks`
- `GET /tracks/{trackId}/audio`

Audio delivery resolves track IDs internally, never accepts client-supplied filesystem paths, and supports byte-range seeking. These routes are planned, not yet implemented.

## Repository map

| Path | Responsibility |
| --- | --- |
| `web/main_menu.html` | Listening-room markup |
| `web/components/app.js` | Sample playlist and track-selection orchestration |
| `web/components/player.js` | Range-control presentation |
| `web/components/track.js` | Track rendering and duration formatting |
| `web/components/theme.js` | Theme switching and wallpaper lifecycle |
| `web/styles/` | Shared tokens, layout, components and responsive CSS |
| `web/themes/` | Theme palettes and theme-specific assets/effects |
| `web/assets/` | Shared frontend assets and media |
| `cpp/` | Historical C++ smoke test |
| `api-contract.yaml` | Planned backend interface |
| `docs/` | Developer documentation |

## Development direction

Track implementation details and priorities in [GitHub issues](https://github.com/Lordhki/Self-Hosted-Spotify/issues). The initial backend foundation is [#7](https://github.com/Lordhki/Self-Hosted-Spotify/issues/7). Follow with metadata and streaming, API-backed frontend and playback, queue and persistence, then deployment. CI and regression testing should accompany development. Experimental discovery and media management features are separate, optional proposals.
