# Iowave (Self-Hosted Spotify)

A self-hosted music listening room with customizable themes, living wallpapers and a lightweight planned Go backend.

## Project status

The responsive frontend prototype and its three themes (Starlight, Quiet and Magic Forest) are designed. The next phase is functional application development: backend, real music playback and library management. The current preview uses sample playlist data and does not yet play audio.

## Preview

Clone the repository with Git LFS installed. From the repository root, run:

```sh
git lfs install
git lfs pull
python3 -m http.server 8000 --bind 127.0.0.1 --directory web
```

Open <http://localhost:8000/main_menu.html>. This is a static preview; the Go backend is planned in [issue #7](https://github.com/Lordhki/Self-Hosted-Spotify/issues/7).

## Development

- [Developer documentation](docs/README.md)
- [Application architecture](docs/architecture.md)
- [API contract](api-contract.yaml)
- [Development backlog](https://github.com/Lordhki/Self-Hosted-Spotify/issues)

## License

See [LICENSE](LICENSE).
