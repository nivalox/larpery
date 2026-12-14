# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

Larpery is an Android app for running open-source LLMs and other on-device ML models offline.
It is a fork of [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) (Apache-2.0),
built on LiteRT-LM, MediaPipe tasks and ML Kit GenAI.

- Keep the existing `Copyright ... Google LLC` file headers and the `LICENSE`. New files may use the
  same header format.
- Android only. There is no iOS or macOS code in this repo (`model_allowlists/ios_1_0_0.json` is
  carried over from upstream and not used by the Android app).

## Layout

| Path | What lives there |
| --- | --- |
| `Android/src/` | Gradle root (`./gradlew` lives here). Single module: `:app` |
| `Android/src/app/src/main/java/com/larpery/app/` | All app code (package `com.larpery.app`) |
| `Android/src/app/src/main/proto/` | Protobuf schemas (DataStore state, chat history, metrics) |
| `Android/src/app/src/main/assets/skills/` | Agent skills bundled into the APK |
| `Android/src/app/src/androidTest/` | Instrumented tests, incl. the `ddp` LLM benchmark |
| `skills/` | Agent skills published via GitHub Pages (`built-in/`, `featured/`) and `skills/README.md` |
| `model_allowlists/` | Versioned model lists, one `1_0_N.json` per app release, fetched at runtime |
| `mcp/` | MCP server docs and screenshots |
| `.github/workflows/` | CI (see below) |

Main source packages: `customtasks/` (one subpackage per feature: `agentchat`, `decisionlab`,
`scrapbook`, `smartalbum`, `tinygarden`, `videomomentfinder`, `xrlanguageteacher`, ...; start from
`examplecustomtask/` when adding one), `runtime/` (LiteRT-LM and AICore model helpers), `services/`
(ASR/TTS), `data/` (models, tasks, DataStore, deep links), `ui/` (Compose screens), `di/` (Hilt),
`mcp/`, `skills/`, `notifications/`.

## Build and test

Run from `Android/src/`. Needs JDK 21 and Android SDK platform 37; `minSdk` is 31.

```shell
./gradlew assembleDebug                 # debug APK
./gradlew assembleRelease               # what CI runs
./gradlew connectedDebugAndroidTest     # instrumented tests (needs a device)
```

HuggingFace model downloads need your own OAuth app: set `clientId`/`redirectUri` in
`common/ProjectConfig.kt` and `manifestPlaceholders["appAuthRedirectScheme"]` in
`app/build.gradle.kts` (see `DEVELOPMENT.md`). The `google-services` plugin is declared with
`apply false`, so no `google-services.json` is needed to build. Enabling it later requires a Firebase
app registered for `com.larpery.app`.

Dependency versions are all in `Android/src/gradle/libs.versions.toml`. Do not add versions inline
in `build.gradle.kts`.

## Naming and identifiers

- App name: **Larpery** (`app_name` in `res/values/strings.xml`).
- `namespace` and `applicationId`: `com.larpery.app`. Keep both in sync: `Utils.kt` and the manifest
  derive the FileProvider authority from the package name (`<package>.provider`).
- Deep-link schemes: `larpery://` and `com.larpery.app://`.
- Agent-skill JS contract: a skill script exposes `window.larpery_get_result(data, secret)`; the app
  calls it through the `Larpery` JavaScript interface (`JS_BRIDGE_NAME` in `AgentChatScreen.kt`).
  Changing either name means updating every `skills/**/index.html|js`, the bundled copies under
  `assets/skills/`, and `skills/README.md` together.

### Do not rename these "edge" references

They name Google's AI Edge technology or third-party resources, not this app:

- Maven group `com.google.ai.edge.litertlm` (the `litertlm` dependency) and anything under it.
- `libedgetpu*` native libraries in the manifest, and `developers.google.com/edge/...` doc links.
- `github.com/google-ai-edge/*` URLs (LiteRT-LM and others).
- `edgeGlowIntensity`, `edgeGradientRelativeSize`, `edge-to-edge`, `ie=edge`: ordinary UI/HTML terms.
- The three package strings in `AICoreModelHelper.kt`: they list the package names Google's AICore
  allowlists. `com.larpery.app` is almost certainly not on that list, so expect AICore-backed models
  to be unavailable until Google allowlists it.
- `dl.google.com/google-ai-edge-gallery/...` asset URLs (`DownloadAndTryButton.kt` checks this prefix).

### Still pointing at upstream (`google-ai-edge/gallery`)

These work today but are not under this fork's control; repoint them when this repo has its own
GitHub location:

- `ModelManagerViewModel.kt` fetches `model_allowlists/` from upstream's raw GitHub URL.
- `NewReleaseNotification.kt` (`REPO`) checks upstream releases.
- `data/Consts.kt` skills repository and discussions URLs, MCP docs link, and the "view source"
  links in the `*Task.kt` / `*TaskModule.kt` files.
- Universal link `https://developers.google.com/edge/gallery/open` (manifest and `GalleryDeepLink.kt`)
  is Google's domain; this app cannot claim it.

## Conventions

- Kotlin, 2-space indentation, lines wrapped around 100 columns. Match the surrounding file.
- UI is Jetpack Compose + Material 3; DI is Hilt; persistent state is Proto DataStore.
- User-facing text goes in `res/values/strings.xml` with a `description` attribute for translators;
  mark non-translatable strings `translatable="false"`.
- When changing a `.proto`, keep field numbers stable; the generated classes are in
  `com.larpery.app.proto` and `com.larpery.app.common.metrics`.
- Model allowlists: the app requests `model_allowlists/<versionName with dots as underscores>.json`
  (e.g. `1.0.25` -> `1_0_25.json`). The newest file in this repo is `1_0_24.json` while
  `versionName` is `1.0.25`, so add `1_0_25.json` when repointing the fetch URL (see below).
  To add a model, edit the file matching the current `versionName`.
- Do not hardcode the package name in strings; use `context.packageName` / `${applicationId}`.

## CI

- `build_android.yaml`: `assembleRelease` on pushes and PRs to `main` that touch `Android/**`.
- `static.yml`: publishes `skills/**` to GitHub Pages on pushes to `main`.
- `ddp_benchmark.yaml`: manual LLM benchmark on real devices; targets
  `com.larpery.app.ddp.LlmBenchmarkTest` and pulls results from
  `/sdcard/Android/data/com.larpery.app/files/ddp-bench`. Needs the `ddp` environment secrets.
- Actions are pinned to commit SHAs with the version in a trailing comment; keep that style.
