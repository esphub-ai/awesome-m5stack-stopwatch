# Awesome M5Stack StopWatch

EspHub firmware projects for the [M5Stack StopWatch](https://shop.m5stack.com/products/m5stack-stopwatch-dev-kit-esp32-s3) (`m5stack/stopwatch`), built with ESP-IDF 5.5.4 and [EspHub SDK](https://github.com/esphub-ai/esphub-sdk).

Every project links `eh_agent` via CMake `FetchContent` at the tag pinned in `sdk.version` and publishes OTA-ready `app.bin` releases to [EspHub](https://esphub.ai) through the `/v1/projects` API.

## Projects

| Project | Description | EspHub Project ID |
|---|---|---|
| [`factory-demo`](projects/factory-demo) | M5Stack StopWatch official factory V0.5 menu with eight built-in apps (StopWatch, Watch Face, Alarm Clock, IMU, Audio FFT, Lucky Wheel, Badge, Setup) | `317a331e-d27a-4d2a-809a-f0f13682ff12` |
| [`buttons`](projects/buttons) | Button transition and click-count tester with color feedback | `8915fbba-dfd5-4f54-aa81-9651d7bcf9c7` |
| [`bar-graph`](projects/bar-graph) | Animated color bar graph and peak markers on the round display | `95b1288c-c4f4-4ea6-ae63-e43946cdba18` |

## Layout

```text
awesome-m5stack-stopwatch/
├── common/
│   ├── app/              # Shared ESP-IDF CMake template (FetchContent esphub-sdk)
│   └── partitions/       # 16 MiB EspHub partition table matching esp32s3-16mb
├── projects/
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
python3 scripts/build.py --project factory-demo --version 0.1.0 --out dist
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
