# Handoff: TTS-only strip-down (paused in step 1)

Date: 2026-12-04. Source of truth: [`tts-only.md`](tts-only.md) (steps 1–9,
keep/drop scope, hard limits). Owner memory notes `tts-only-strip-decisions`
and `volume-cleanup-reminder` hold the same decisions. Read the spec first.

## State

- Branches: `stable-v0.5.8` renamed to `stable`. `stable` and `staging` are
  pushed and `stable` is the GitHub default. Don't redo this.
- Step 1 is on branch `chore/fork-rules`, pushed to `origin`. Its commit is
  `7a0d50f58`, and this handoff file is committed on top of it. It is **not
  merged into `staging`**: the Linux pytest gate hasn't run (see below).
  `git show --stat 7a0d50f58` lists what step 1 deleted and rewrote.
- `deploy/docker-compose.local.yml` is the owner's untracked local override.
  Never commit it. Delete it only in step 9.
- Untouched, and must stay untouched until step 9: the container
  `voicestudio-tts-gpu` and the volume `voicestudio-data`.

## Step-1 gates

| Gate | Result |
|---|---|
| Docker build (`voicestudio-tts:staging`, current `deploy/Dockerfile`) | Passed. Later changes in the commit are docs and tests only. |
| `bun run --cwd electron typecheck` / `lint` | Passed |
| `bun run --cwd electron test` | 3,386 passed, 1 failed: `setup-gate.test.tsx` is flaky under CPU load and passes alone. |
| Pytest on Windows | Every failure caused by step 1 is fixed. About 38 failures remain; they also fail on clean `staging` (Windows paths, ffmpeg, mobile, ROCm). |
| **Pytest in a Linux container** (the real gate, for `tests/` and `backend/tests/`) | **Not run.** Docker Desktop returned HTTP 500. |

## Next actions

1. Check that Docker answers (`docker version`). If it returns HTTP 500 again,
   stop and tell the owner. Don't retry in a loop.
2. Run the Linux pytest gate. Build `voicestudio-tts:staging` if it's
   missing, then build the test image from this Dockerfile (keep it in the
   scratchpad, not the repo):
   ```dockerfile
   ARG BASE=voicestudio-tts:staging
   FROM ${BASE}
   RUN apt-get update && apt-get install -y --no-install-recommends git nodejs && rm -rf /var/lib/apt/lists/* || true
   RUN uv pip install --python "$(command -v python3)" --no-cache "pytest>=9.0.3" "pytest-asyncio>=1.3.0" "pytest-xdist>=3.6" "httpx>=0.28.1"
   WORKDIR /src
   COPY . /src
   ENV HF_HUB_OFFLINE=1 PYTHONPATH=/src/backend
   ENTRYPOINT []
   CMD ["python3","-m","pytest","tests/","-q","--tb=line","-n","14","-rfE","-p","no:cacheprovider"]
   ```
   `docker build -f <scratchpad>/Dockerfile.test -t voicestudio-tts:test .`
   then `docker run --rm voicestudio-tts:test`. Run `backend/tests/` with the
   CMD overridden. Run in the background; the full suite takes about 20
   minutes. Fix failures caused by step 1. Treat failures that also fail on
   `staging` (check in a `git worktree` of `staging`) as baseline, and judge
   later steps only on new failures.
3. Merge `chore/fork-rules` into `staging` with `--no-ff`, push, then do steps
   2–9 from the spec. Cut each step's branch from the current `staging`.

## Decisions made during the work

- **`omnivoice/` is deleted in step 6, not step 2.** The OmniVoice engine
  imports it (`backend/api/routers/{generation,openai_compat,profiles,batch}.py`,
  `backend/core/archetypes.py`, `backend/engines/omnivoice_*`), and step 5
  requires OmniVoice to work until Kokoro exists. This changes order only; the
  end state is the same. Mention it in the final report.
- **The pytest gate runs on Linux in Docker**, because Windows has many
  host-specific failures and CI runs on Linux. Mention it in the final report.
- Already removed in step 1, ahead of the spec's schedule: the translated
  READMEs (`docs/readme/`), `docs/code-signing-policy.md`, `docs/sponsors/`, and
  the README sponsor blocks. They had dead links to the deleted
  `.github/CONTRIBUTING.md` and `SPONSORS.md`.
- `README.md` still loads a Supermetry tracking pixel. Remove it in step 3 with
  the rest of analytics.

## Notes for step 2

- The web renderer (`electron/src/renderer`, built by `vite.web.config.ts` into
  `frontend/dist`) imports from `@shared/*` (`electron/src/shared`, about 174
  files) and uses types from `electron/src/preload/index.d.ts`, the
  `window.voicestudio` bridge. Move the types the renderer needs into the
  renderer. Then delete Electron main/preload/packaging, plus the desktop-only
  renderer code such as the setup gate and runtime install.
- `bin/` holds the `omnivoice-tts` GGUF binaries. Deleting them breaks only the
  `omnivoice_gguf` variant, not the default torch OmniVoice.
- `omnivoice-gallery` is a git submodule (`.gitmodules`). Remove it with
  `git rm`.

## Environment

- Windows. bun 1.4.2 is installed globally and `bun install` is done. `.venv`
  was made with `uv sync --no-default-groups --group dev --group cpu`, which
  installs CPU torch.
- Helper used to remove single top-level pytest functions: a small Python
  script (`rmtest.py FILE NAME...`) in the old session's scratchpad. Rewrite it
  if you need it.

## Hard limits (from the owner)

- Never push to `upstream`. Never force-push `stable` or `main`. Never merge
  into `stable`.
- Commits carry the configured git identity only: no AI co-author trailers and
  no "Generated with" lines.
- Sub-agents: native Agent tool, `model: "sonnet"`, `effort: "high"`, at most 2
  at once, with disjoint file sets. Shared files (`backend/main.py`,
  `pyproject.toml`, `uv.lock`, `bun.lock`, renderer routes/nav, i18n) are
  edited by one owner at a time. Review every diff. Do integration, gates and
  merges yourself.
- If the spec turns out impossible or ambiguous in a way that changes
  user-visible behaviour or licensing, ask the owner.
- Final report after step 9, in **Bahasa Indonesia**: per-step changes, the
  final image size, absolute paths of the smoke-test WAVs (`af_heart` via
  `/v1/audio/speech` and via MCP `generate_speech`), anything skipped or
  deferred, and a reminder that `voicestudio-data` can now be deleted, with
  its contents and sizes, but only with the owner's approval.

## Suggested skills

- `implement-spec`: execute the remaining steps from `docs/specs/tts-only.md`.
- `fastapi-python` (`.agents/skills/fastapi-python`): backend router and
  engine work in steps 4–8.
- `vite` (`.agents/skills/vite`): the renderer web build in steps 2 and 7.
- `code-review`: review each step branch against the spec before merging it
  into `staging`.
