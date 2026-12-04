# Spec: VoiceStudio TTS-Only fork

Status: agreed with the owner (grilling session, 2026-12-04). This file is the
source of truth for the strip-down. Where it conflicts with the upstream
`CLAUDE.md` / `AGENTS.md`, **this spec wins** (those files describe the upstream
project and are rewritten in step 1).

## Goal

Turn this fork (`hfzdzakii/VoiceStudio-TTS-Only`, based on upstream tag
`v0.5.8`) into a lean, **CPU-only, English-only, commercially safe TTS
service** for monetized social-media voice-over. It runs in one Docker image
on the owner's laptop and on a CPU-only VPS, used through the web UI, an
OpenAI-compatible endpoint and MCP (a T3 harness on the VPS calls MCP).

Every voice must come from a model whose license allows commercial use of the
output. Nothing may need a GPU, PyTorch, or a network call at runtime.

## Keep

| Area | Notes |
|---|---|
| TTS page | Text in, audio out. Controls: **voice** + **speed** only, plus the pronunciation dictionary. |
| Voice Mixer | Replaces Voice Design. Pick 2–3 Kokoro voices, set weights with sliders, preview, save as a named persona. |
| Personas | Saved voices = Kokoro preset id **or** a saved mix (list of `{voice, weight}`). |
| Stories | Multi-character dialogue timeline. Each character = a persona. |
| Audiobook | Long-form import and per-chapter render. |
| Projects, Exports | Saving Stories/Audiobook work; WAV/MP3 export. |
| Pronunciation dictionary | Text replacement rules applied before synthesis. |
| API | `openai_compat` (`/v1/audio/speech`), `tts_stream`, health, settings needed by the UI, auth (API key). |
| MCP | Tools: `generate_speech`, `list_voices` (Kokoro voices + saved mixes), `mix_voice` (replaces `design_voice`), `check_health`. |
| Web UI | Built from `electron/src/renderer` (served by the backend in Docker). English locale only. |

## Drop (hard-delete code, tests, docs, deps, i18n keys)

- **Engines:** OmniVoice (CC-BY-NC, plus GGUF/subprocess/MPS variants and the
  root `omnivoice/` training package), VoxCPM2, CosyVoice (all variants),
  IndexTTS, MOSS (TTS, Nano, SFX), dots.tts, Ming, Confucius4, Pocket-TTS,
  GPT-SoVITS, Kitten, Supertonic-3, sherpa-onnx, audio.cpp, MLX-Audio,
  whisper.cpp, `_asr_sidecar`, `_echo`, the sidecar installer, engine
  selection/routing, GPU/CUDA/ROCm/XPU/MPS device code, performance probes.
- **Cloning and reference audio:** upload/record reference, Lock voice,
  reference transcripts, speaker clone, community recorded voices, MCP
  `clone_voice` / `transcribe` / `describe_voice` / `design_voice` /
  `list_languages` / `list_personalities`.
- **Features:** dubbing + translation (`dub_*`, `sonitranslate`, translators,
  glossary, subtitles, video), batch queue, transcription, dictation, capture,
  ASR, diarization, calls/telephony, tools page (SFX, voice conversion/RVC,
  compare voices), workflows, integrations, marketplace, community, gallery
  (incl. voice-preview gallery), archetypes, Pro page, LLM backends/skills,
  watermark (AudioSeal), network share, Tailscale helpers.
- **Cloud/telemetry:** account, cloud sync, analytics (Supermetry),
  diagnostics/failure reports, update checker, GitHub star badge, contributor
  /sponsor cards that fetch remote data.
- **Platforms:** Electron desktop (main process, preload, installers,
  updater, native helper), `mobile/`, `native/`, `store/`, `snap/`,
  `fastlane/`, `packaging/`, `flake.*`, `dagger.json`, Tauri leftovers.
- **Root folders:** `omnivoice/`, `bin/`, `examples/`, `notebooks/`, `cli/`,
  `skills/`, `omnivoice-gallery/`, `frontend/` (empty).
- **PyTorch entirely** (`torch`, `torchaudio`, everything depending on them).
  Audio is `numpy.ndarray` float32 end to end.
- **Locales** other than English (`en.json`).
- **Upstream repo machinery:** all 33 `.github/workflows`, `changelog.d/`,
  release scripts, CLA/identity checks, CodeRabbit/Greptile config, sponsor
  /funding files. `CHANGELOG.md` is reset to a short fork history.

When deleting a module, also delete its tests, router registration, settings
keys, UI routes/nav entries, i18n keys and dependency entries. No dead
imports, no feature flags left behind.

## Engine: Kokoro

- Runtime: `kokoro-onnx==0.6.1` (pulls `onnxruntime`, `espeakng-loader`,
  `phonemizer-fork`). CPU execution provider only.
- Model files (Apache-2.0), from
  `https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/`:
  - `kokoro-v1.0.onnx` — sha256 `7d5df8ecf7d4b1878015a32686053fd0eebe2bc377234608764cc0ef3636a6c5`
  - `voices-v1.0.bin` — sha256 `bca610b8308e8d99f32e6fe4197e7ec01679264efed0cac9140fe9c29f1fbf7d`
- Baked into the Docker image at build time with the sha256 verified (build
  fails on mismatch). Never downloaded at runtime.
- Exposed voices (28, English only): `af_alloy af_aoede af_bella af_heart
  af_jessica af_kore af_nicole af_nova af_river af_sarah af_sky am_adam am_echo
  am_eric am_fenrir am_liam am_michael am_onyx am_puck am_santa bf_alice
  bf_emma bf_isabella bf_lily bm_daniel bm_fable bm_george bm_lewis`.
  `a*` → `lang="en-us"`, `b*` → `lang="en-gb"`. Default voice `af_heart`.
- Each voice is a float32 style array `(510, 1, 256)`. A **mix** is the
  weighted sum of 2–3 voice arrays with weights normalized to 1; pass the
  resulting array as the `voice` argument of `Kokoro.create`. A mix has a
  single `lang`: the language of its highest-weight voice.
- Speed range 0.5–2.0 (Kokoro's `speed`). Output sample rate 24000 Hz mono.
- Reference quality bar: the owner auditioned `kokoro_af_heart` etc. rendered
  with exactly this runtime/model on CPU (RTF ≈ 0.35 on a 16-thread laptop).
- Long text keeps going through the existing sentence chunker / long-form
  pipeline; only the engine underneath changes.

## Data

- New Docker volume `voicestudio-tts-data` (fresh DB). The old
  `voicestudio-data` volume **must not be touched, mounted or deleted** — the
  owner decides on it after verifying the new version.
- No migration of old OmniVoice data. Alembic stays the schema mechanism;
  keep the existing migration chain working on a fresh DB, add new revisions
  only when the schema actually changes (e.g. storing a mix on a persona).
  Dropping unused tables is optional and must be its own revision.
- Env vars and internal module names keep the `omnivoice`/`OMNIVOICE_` prefix
  (no rename in this project).

## Deployment

- One CPU-only image, target size < 1.5 GB. Base: slim Python image; no CUDA,
  no torch. Multi-stage build for the web UI (bun/vite).
- `deploy/docker-compose.yml` rewritten: one service `voicestudio-tts`,
  container `voicestudio-tts`, image `voicestudio-tts:local` built from this
  repo, port `127.0.0.1:3900:3900`, volume `voicestudio-tts-data`,
  `OMNIVOICE_API_KEY` required (from `deploy/.env`, git-ignored),
  `OMNIVOICE_SERVER_MODE=1`. No gpu/rocm/cpu profiles.
  `deploy/docker-compose.local.yml` is deleted once the new compose exists.
- Remote access is via Tailscale or SSH tunnel (documented, not automated).
- Docs: `README.md` (what it is, licenses of Kokoro, how to run) and
  `docs/deploy-vps.md` (compose up on a CPU VPS, Tailscale/SSH tunnel, MCP
  URL `http://127.0.0.1:3900/mcp` + API key for T3). Everything else under
  `docs/` is deleted except `docs/specs/`.

## Branches

- `stable-v0.5.8` is renamed to `stable`; `stable` and `staging` are pushed
  to `origin` (the fork) and `stable` becomes the GitHub default branch
  (`gh repo edit hfzdzakii/VoiceStudio-TTS-Only --default-branch stable`).
  `main` stays an untouched mirror of upstream `debpalash/VoiceStudio`.
- Never push to `upstream`. Never force-push `stable` or `main`.
- Work happens on `staging`. Each step below is its own branch cut from the
  current `staging`, merged back into `staging` (no fast-forward,
  `--no-ff`) once its gate passes, then pushed. **Do not merge into
  `stable`** — the owner tests `staging` first, then merges it or asks for the merge.

## Steps

Each step's gate: backend `uv run pytest` (targeted while iterating, full suite
before merging), renderer `bun run test` + typecheck + lint, and a Docker image
build. Steps 1–8 build with the current `deploy/Dockerfile` (it gets slimmer
as code goes); step 9 replaces it. The app must start and `/health` must
answer after every step from step 5 on.

1. **`chore/fork-rules`** — branch rename/push/default (see Branches); delete
   upstream workflows and add one `.github/workflows/ci.yml` (pytest, renderer
   tests/typecheck, docker build) on push/PR to `staging` and `stable`;
   rewrite `CLAUDE.md` and `AGENTS.md` for this fork (short: purpose,
   keep/drop scope pointer to this spec, commands, branch flow, licensing
   rule "commercial-use models only", no upstream release/mobile/analytics
   rules); delete `changelog.d/`, CLA/identity scripts, review-bot configs,
   funding/sponsor files; reset `CHANGELOG.md`.
2. **`strip/platforms`** — Electron main/preload/desktop packaging, native
   helper, mobile, store, snap, fastlane, packaging, flake, dagger, root
   folders listed above. Keep the renderer buildable as a web app served by
   the backend.
3. **`strip/cloud-telemetry`** — account, cloud sync, analytics,
   diagnostics, update checks, star badge, remote contributor data,
   first-run consent prompt.
4. **`strip/non-tts-features`** — everything under "Features" in Drop.
5. **`feat/kokoro`** — add the Kokoro engine (backend module + model path
   config + voice list + mix support), persona support for preset voice and
   mix, Voice Mixer UI page (replaces `/design`), MCP tools `list_voices` /
   `mix_voice`, and make Kokoro the default engine. OmniVoice still exists at
   this point so the app never has zero engines. For local dev/tests the model
   files are fetched by a script that verifies the sha256.
6. **`strip/engines`** — remove every other engine, the engine registry /
   picker / installer / routing, all cloning/reference/lock code, GPU device
   code, and the matching MCP tools.
7. **`strip/ui`** — remove controls without effect (emotion, expression
   tags, quality, steps, guidance, seed, language picker), non-English
   locales and the language switcher, nav entries for removed pages.
8. **`strip/torch`** — replace every remaining `torch`/`torchaudio` use with
   numpy/soundfile/ffmpeg; remove torch from `pyproject.toml` / `uv.lock`;
   a test asserts `import torch` is never needed (e.g. importing the app
   with torch blocked in `sys.modules`).
9. **`build/cpu-image`** — new CPU-only `deploy/Dockerfile` with baked,
   sha256-verified Kokoro model; new compose (see Deployment); docs
   (`README.md`, `docs/deploy-vps.md`). Bring the stack up locally on the new
   volume, generate the audition paragraph below with `af_heart` via
   `/v1/audio/speech` and via MCP `generate_speech`, and save the WAVs for the
   owner to listen to. Then stop and report.

Audition paragraph (for the step-9 smoke test):

> The quick brown fox jumps over the lazy dog, landing softly on the
> dew-covered grass at the edge of the quiet meadow. Barely fazed by the
> sudden burst of orange fur soaring above his head, the old hound merely
> cracks open one heavy eyelid, lets out a deep, rumbling sigh, and tucks his
> snout deeper between his paws.

## Local Docker during the work

The owner's current container `voicestudio-tts-gpu` (compose project
`voicestudio-tts`, image `voicestudio-tts:local`, volume `voicestudio-data`)
must keep running until step 9. Gate builds use a separate tag (e.g.
`voicestudio-tts:staging`) and must not recreate or remove that container.
In step 9 the new stack uses the new volume. Stop the old container only to
free port 3900, and only after the new image builds, then report what was
stopped. Never delete the old volume.

## Out of scope

Renaming `omnivoice` identifiers, new engines, GPU support, non-English
languages, voice cloning of any kind, multi-user accounts.
