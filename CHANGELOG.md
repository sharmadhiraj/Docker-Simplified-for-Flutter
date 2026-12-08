# Changelog

## Unreleased

- Multi-stage Dockerfile: Flutter build stage, `nginx:alpine` serve stage, non-root.
- Added `nginx.conf` (SPA fallback, gzip), `.dockerignore`, `docker-compose.yml`.
- Added `example/` Flutter web project and a CI workflow that builds and checks the image.
- README rewritten with deploy options; added LICENSE, `llms.txt`, `CLAUDE.md`.
- Migration: the base image `cirrusci/flutter` (archived) is replaced by `ghcr.io/cirruslabs/flutter`, and the container
  now serves the built app with nginx instead of running `flutter run`. Port 8080 is unchanged.
