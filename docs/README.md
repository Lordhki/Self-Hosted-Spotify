# Developer documentation

## Development

- [Architecture](architecture.md): application boundaries, technology decisions and API direction.
- [GitHub issues](https://github.com/Lordhki/Self-Hosted-Spotify/issues): authoritative task backlog, priorities and development stages. Use issues or the project board for work tracking rather than a separate TODO file.
- [Issue #7](https://github.com/Lordhki/Self-Hosted-Spotify/issues/7): initial Go backend foundation.

## Frontend

- [CSS and theme architecture](../web/styles/README.md): styling ownership, theme loading and authoring.
- [Theme design record](archive/theme-design.md): completed visual design and effect tuning, with validation limitations.
- [CSS validation history](../web/styles/VALIDATION.md): historical test evidence, not a guarantee that the current checkout has passed those tests.

## Local development

The current implementation is a static prototype. Install Python 3 and Git LFS for the preview, then run from the repository root:

```sh
git lfs install
git lfs pull
python3 -m http.server 8000 --bind 127.0.0.1 --directory web
```

Open <http://localhost:8000/main_menu.html>. Git LFS is required for tracked wallpaper media. Generated replacement MP4 renders are ignored by Git unless explicitly force-added.

The Go runtime and its build/test instructions will be introduced in issue #7.
