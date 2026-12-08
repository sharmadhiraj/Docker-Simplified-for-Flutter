# Docker Simplified for Flutter

Run a Flutter web app in a small, production-ready Docker container. A multi-stage build compiles the app with Flutter
and serves the result with nginx.

## Quick start

Copy `Dockerfile`, `nginx.conf` and `.dockerignore` into the root of your Flutter project, then:

```bash
docker build -t my_flutter_web_app .
docker run -p 8080:8080 my_flutter_web_app
```

Open `http://localhost:8080`. Or with Compose (copy `docker-compose.yml` too):

```bash
docker compose up --build
```

A ready sample project lives in [`example/`](example).

## How it works

```Dockerfile
FROM ghcr.io/cirruslabs/flutter:3.44.0 AS build
WORKDIR /app
COPY pubspec.* ./
RUN flutter pub get
COPY . .
RUN flutter build web --release

FROM nginxinc/nginx-unprivileged:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/build/web /usr/share/nginx/html
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
```

- **Stage 1** builds the release web bundle. `pubspec.*` is copied first so dependencies are cached until they change.
- **Stage 2** ships only the compiled files on `nginxinc/nginx-unprivileged:alpine`, so the final image has no Flutter SDK and runs as a
  non-root user.
- `nginx.conf` falls back to `index.html` so deep links and page refreshes work, and enables gzip.
- Pin the Flutter version in the first line to match your project (`flutter --version`). Tags are listed at `ghcr.io/cirruslabs/flutter`; the newest Flutter release may not be published yet.

## Common questions

**Why not `flutter run` in the container?** It starts a development server: slow, unoptimized and not meant to be
exposed. Build once, serve static files.

**Can I use a different port?** Change `listen` in `nginx.conf`, `EXPOSE` in the Dockerfile and the `-p` mapping.

**My app uses a custom base href.** Pass it at build time: `flutter build web --release --base-href /app/`.

## Deploy

The image is a plain container listening on port 8080, so it runs anywhere:

```bash
docker tag my_flutter_web_app ghcr.io/<user>/my_flutter_web_app:latest
docker push ghcr.io/<user>/my_flutter_web_app:latest
```

- **Google Cloud Run**: deploy the pushed image, container port 8080.
- **Fly.io**: `fly launch --image ghcr.io/<user>/my_flutter_web_app:latest` with internal port 8080.
- **Any VPS**: `docker run -d -p 80:8080 --restart unless-stopped <image>`.

## CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) builds the example image and checks that the root and a deep
link both respond.

## Migrating from the old Dockerfile

The old Dockerfile used the archived `cirrusci/flutter` image and ran `flutter run` as the container command. Replace
it with the files above. The port is unchanged (8080).

## License

MIT
