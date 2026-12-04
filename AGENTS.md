# VoiceStudio TTS-Only (fork)

This repository is `hfzdzakii/VoiceStudio-TTS-Only`, a fork of upstream
VoiceStudio (`debpalash/VoiceStudio`, tag `v0.5.8`) stripped down to a lean,
**CPU-only, English-only, commercially safe TTS service** for monetized
social-media voice-over. One Docker image serves the web UI, an
OpenAI-compatible endpoint (`/v1/audio/speech`) and MCP (`/mcp`).

The scope (what is kept, what is dropped, and the step order) is defined in
[`docs/specs/tts-only.md`](docs/specs/tts-only.md). That spec is the source of
truth; upstream rules (release channels, mobile, Electron desktop, analytics,
CLA, changelog fragments) do **not** apply here.

## Rules

- **Commercial-use models only.** Every voice must come from a model whose
  license allows commercial use of the generated audio. The only engine is
  Kokoro (`kokoro-onnx`, Apache-2.0 weights). Never add an engine or weights
  with a non-commercial (e.g. CC-BY-NC) or unclear license.
- **CPU only, no PyTorch, no runtime network calls.** Model files are baked
  into the image with a pinned sha256; nothing is downloaded at runtime.
- **English only.** One UI locale (`en.json`); Kokoro `a*`/`b*` voices.
- **No voice cloning** of any kind, no reference audio.
- Hard-delete removed features (code, tests, docs, deps, i18n keys, routes).
  No feature flags or dead imports left behind.
- Env vars and module names keep the `omnivoice`/`OMNIVOICE_` prefix.
- Schema changes go through alembic revisions in `backend/migrations/`.

## Commands

```sh
uv sync                                   # Python env
uv run pytest tests/ -q -n auto           # backend tests
uv run pytest backend/tests/ -q
bun install --frozen-lockfile             # JS deps (repo-root bun.lock)
bun run --cwd electron test               # renderer tests
bun run --cwd electron typecheck
bun run --cwd electron lint
docker build -f deploy/Dockerfile -t voicestudio-tts:staging .
```

## Branch flow

- `stable` — default branch, what the owner runs. Only the owner merges into it.
- `staging` — integration branch. Each change is its own branch cut from
  `staging`, gated (pytest, renderer tests/typecheck/lint, docker build) and
  merged back with `--no-ff`.
- `main` — untouched mirror of upstream. Never push to the `upstream` remote;
  never force-push `stable` or `main`.

Commits carry only the configured git identity (no AI co-author trailers or
"Generated with" lines).
