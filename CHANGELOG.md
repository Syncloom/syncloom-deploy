# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [semantic versioning](https://semver.org/). Syncloom is a public preview until 1.0.

## [0.8.0] - 2027-01-02

### Changed
- The images contain server 0.8.0 and web 0.8.0: the command-line client can sign in with a security key through the browser.

## [0.7.0] - 2027-01-01

### Changed
- The images contain server 0.7.0 and web 0.7.0: large downloads are streamed, so they work in Safari.

## [0.6.2] - 2027-01-01

### Changed
- The images contain server 0.6.2 and web 0.6.2: the web app downloads 16 parts of a file at once.

## [0.6.1] - 2027-01-01

### Changed
- The images contain server 0.6.1 and web 0.6.1: running downloads of a public link are shown to its owner, downloads in the web app show progress, and large downloads work in Safari and Firefox.

## [0.6.0] - 2026-12-31

### Changed
- The images contain server 0.6.0 and web 0.6.0: shares carry the owner\x27s username, and moving an item out of a shared folder reaches the people it was shared with.

## [0.5.0] - 2026-12-31

### Changed
- The images contain server 0.5.0 and web 0.5.0: a ready-made invitation message, and `.app` folders shown as one app that downloads as a zip.

## [0.4.2] - 2026-12-31

### Fixed
- The images contain server 0.4.2 and web 0.4.2: a much faster Trash page, and nothing new can be uploaded into a trashed folder. There is no 0.4.1 image; 0.4.1 was for the Mac app and Linux only.

## [0.4.0] - 2026-12-31

### Changed
- The images contain server 0.4.0 and web 0.4.0: passkeys, resumable uploads, unique file names, download progress and faster downloads, tap to open on phones. There is no 0.3 image; 0.3 was a Mac-only release.

## [0.2.0] - 2026-12-15

### Changed
- The images contain server 0.2.0 and web 0.2.0: post-quantum hybrid sharing (X25519 + ML-KEM-768), the installed versions shown in the web app (sidebar and Settings > About), and a fix for the wrong "expires just now" label on public links.
- The web image takes its version from the `SYNCLOOM_VERSION` build argument (falls back to the web app's own version).
- GitHub Actions in the release workflows updated (checkout, upload/download-artifact, docker/login-action).

## [0.1.3] - 2026-11-02

### Changed
- The `syncloom-web` image contains web 0.1.1: the Share dialog no longer breaks on long links, and downloads keep their name and extension in Safari and Firefox.

## [0.1.2] - 2026-11-02

### Changed
- Encrypted file chunks now live in the folder `./files` next to `docker-compose.yml` (`SYNCLOOM_FILES_DIR` changes it) instead of the Docker volume `blobs`. The folder is Git-ignored. A one-shot `files-init` service hands it to the server user. **Upgrading:** copy the old volume into the folder first, e.g. `docker run --rm -v syncloom_blobs:/from -v "$PWD/files":/to alpine cp -a /from/. /to/`, then `chown -R 10001 files`.

### Added
- `SYNCLOOM_HTTP_PORT` and `SYNCLOOM_HTTPS_PORT` choose the published ports (defaults 80 and 443), for hosts where those are taken. `SYNCLOOM_HTTPS_PORT` must match the port in `SYNCLOOM_DOMAIN` `SYNCLOOM_HTTP_BIND` restricts the HTTP port to one address..

## [0.1.1] - 2026-11-02

### Changed
- `docker compose up -d` now pulls the published images `svenwal/syncloom-server` and `svenwal/syncloom-web` from Docker Hub; a lone clone of this repository is enough. `SYNCLOOM_VERSION` selects the tag.
- Building from source moved to `docker-compose.build.yml` (add it as a second `-f`).

## [0.1.0] - 2026-11-02

First public preview.

### Added
- Docker Compose stack: Caddy (automatic TLS), server, web app, Postgres and a blob volume. Optional S3 storage.
- Test overlay for plain HTTP, smoke test and cross-client test scripts.
- GitHub Actions for Docker Hub images, triggered by `v*` tags.

### Known limits
- Compose builds the images from the sibling repositories instead of pulling published ones.
- A lone clone of this repository cannot build the images; clone the sibling repositories next to it.
