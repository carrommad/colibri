# colibri — Agent Guide

Pure-C + Python mixture-of-experts LLM inference engine (1,697+ files: C engines in `c/`, Python wrapper in `colibri/`, UIs in `web/`, `ui/`, `desktop/`).

## Key Paths
- `Makefile` — top-level targets (`all`, `glm`, `deepseek-v4`, `portable`, `test`, `check`, `cuda-test`), delegates to `c/Makefile`
- `c/` — core C model engines, `Makefile*`, `tests/`, `scripts/`
- `colibri/` — Python package (`pyproject.toml` metadata)
- `web/`, `ui/`, `desktop/`, `docker/` — frontend, desktop wrapper, containers
- `.github/workflows/` — CI (`ci.yml`, `check.yml`, `release.yml`, `site.yml`)

## Skip / Do Not Read (`.rgignore`d)
- `web/public/experts.json` (3.4 MB), `docs/` (310 files), `assets/`, `README*.md` (893 lines + translations) unless asked.
- Large monoliths (`c/deepseek_v4.c` ~1 MB, `c/colibri.c` ~902 KB): grep specific symbols and read small line slices only.

## Verify
- C tests/checks (desktop/pop-os): `make check` or `make test`
- Python syntax (safe on Termux): `python3 -m py_compile colibri/*.py`

## Guardrails
- Do not run heavy C/CUDA builds or model benchmarks on Termux phone; use `ssh pop` instead.
- Keep edits narrowly scoped to the specific engine/component being modified.
