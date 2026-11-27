# Awesome M5Stack StopWatch

EspHub firmware projects for the [M5Stack StopWatch](https://shop.m5stack.com/products/m5stack-stopwatch-dev-kit-esp32-s3) (`m5stack/stopwatch`), built with ESP-IDF 5.5.4 and [EspHub SDK](https://github.com/esphub-ai/esphub-sdk).

Every project links `eh_agent` via CMake `FetchContent` at the tag pinned in `sdk.version` and publishes OTA-ready `app.bin` releases to [EspHub](https://esphub.ai) through the `/v1/projects` API.

## Projects

| Project | Description | EspHub Project ID |
|---|---|---|
| [`factory-demo`](projects/factory-demo) | M5Stack StopWatch factory V0.5 menu with eight built-in apps | `317a331e-d27a-4d2a-809a-f0f13682ff12` |
| [`stopwatch`](projects/stopwatch) | Chronograph with start/pause/resume (B) and lap/reset (A) | `7c52a281-b6e4-471a-8baf-f84d5be5453d` |
| [`buttons`](projects/buttons) | Button transition and click-count tester with color feedback | `8915fbba-dfd5-4f54-aa81-9651d7bcf9c7` |
| [`bar-graph`](projects/bar-graph) | Animated color bar graph and peak markers on the round display | `95b1288c-c4f4-4ea6-ae63-e43946cdba18` |
| [`fluidbox`](projects/fluidbox) | Tilt-and-tap fluid particle simulation using FluidBox | `58e05eca-f276-453d-8913-dd72e7c7b1a3` |
| [`audio-fft`](projects/audio-fft) | Real-time microphone FFT spectrum and dominant frequency | `cb61f2c0-a305-48a3-94d1-882130222c87` |
| [`imu`](projects/imu) | BMI270 accelerometer bubble level on a circular guide | `4daa8b6d-1d72-4c9d-8e1d-b8b361649e0a` |
| [`watch-face`](projects/watch-face) | Analog and digital watch faces driven by RX8130 RTC + SNTP | `524df0ca-9d70-4f64-8a03-7ab8f3258a3d` |
| [`alarm-clock`](projects/alarm-clock) | Persistent daily RTC alarm with audible tone dismissal | `2b97b2ff-73ed-46b3-8d82-a38e7d6a7046` |
| [`lucky-wheel`](projects/lucky-wheel) | Configurable 2–18 sector wheel spun by buttons or touch | `1dd0d764-eafb-4296-9e33-db7ef523cd05` |
| [`badge`](projects/badge) | Multi-slot badge viewer with remote updates via EspHub messages | `f2273901-fdbc-46ec-a11e-e3edfde3ca4a` |

## Layout

```text
awesome-m5stack-stopwatch/
├── common/
│   ├── app/              # Shared ESP-IDF CMake template (FetchContent esphub-sdk)
│   └── partitions/       # 16 MiB EspHub partition table matching esp32s3-16mb
├── projects/
│   ├── common/           # Shared StopWatch display & RTC helpers
│   └── <slug>/
│       ├── project.json  # EspHub project UUID, name, description, boards, optional images
│       └── main.cpp      # Application entrypoint calling eh_agent_start()
├── scripts/
│   ├── build.py          # Build one or all projects and validate app.bin headers
│   ├── plan.mjs          # Incremental CI planner and shard splitter
│   ├── publish.mjs       # Sync metadata & publish releases via /v1/projects
│   └── validate.mjs      # Validate project manifests, entrypoints, and images
└── sdk.version           # Pinned esphub-ai/esphub-sdk git tag
```

## Build locally

With ESP-IDF v5.5.4 sourced (or inside `espressif/idf:v5.5.4`):

```bash
python3 scripts/build.py --project stopwatch --version 0.1.0 --out dist
python3 scripts/build.py --all --version 0.1.0 --out dist
```

`CMakeLists.txt` automatically fetches `esphub-ai/esphub-sdk` at the tag in `sdk.version`. Set `EH_SDK_DIR=/path/to/eh_agent` to build against a local checkout.

## Publishing to EspHub

Configure the repository secret `ESPHUB_API_KEY` (your Clerk personal API key `ak_...`) in GitHub Actions. On merges to `main`, `v*` tags, or manual workflow dispatch:

1. `npm run validate` and `npm test` check all manifests and publishing logic.
2. Changed projects compile in `espressif/idf:v5.5.4` with `sccache`, verifying ESP32-S3 headers, `app_elf_sha256`, `EH_SDK_VERSION`, and the 8 MiB `app` slot limit.
3. `scripts/publish.mjs sync` updates project metadata and any preview images via `PUT /v1/projects/:id`.
4. `scripts/publish.mjs release` uploads `app.bin` to presigned R2 staging via `POST /v1/uploads` and creates an immutable release via `POST /v1/projects/:id/releases`.

To onboard a new project locally without an `id`, create `projects/<slug>/project.json` + `main.cpp` and run:

```bash
ESPHUB_API_KEY=ak_... node scripts/publish.mjs register --project <slug>
```
