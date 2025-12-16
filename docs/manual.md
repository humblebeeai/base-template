# Template Usage

## What's Here

- Source scaffold: `src/` and `tests/` (empty, add your code and tests).
- Release tooling: `scripts/get-version.sh`, `bump-version.sh`, `changelog.sh`, `clean.sh` plus GitHub Actions (`.github/workflows/1-4.*`).
- Repo hygiene: `.pre-commit-config.yaml`, `.editorconfig`, `.gitignore`, dependabot config.

## Prerequisites

- Bash, Git, and Python 3.10+.
- Docker and Docker Hub account if you plan to build/publish images.
- `pre-commit` installed globally to run the hook set.

## Setup

```bash
git clone https://github.com/humblebeeai/base-template custom-repo-name
cd custom-repo-name
pre-commit install       # enable hooks
./scripts/clean.sh       # optional: remove temp files
```

## Versioning & Releases

- Show current version: `./scripts/get-version.sh`
- Bump version: `./scripts/bump-version.sh -b=<patch|minor|major> [-c -t -p]`
  - `-c` commit `VERSION.txt`; `-t` create tag; `-p` push commit/tag.
- Changelog from latest GitHub Release: `./scripts/changelog.sh [-c -p]`

- GitHub Actions pipeline:

 1. `1. Bump Version` (manual) runs the bump script with commit+tag+push.
 2. `2. Build and Publish` builds multi-arch Docker images and pushes tags to Docker Hub.
 3. `3. Create Release` publishes a GitHub Release.
 4. `4. Update Changelog` regenerates `CHANGELOG.md` and `docs/release-notes.md`.

## Cleaning

- Basic cleanup: `./scripts/clean.sh`
- Full cleanup (artifacts, eggs, build/dist): `./scripts/clean.sh -a`

## Docker (fill in before using)

- `Dockerfile` and `compose.yml` are placeholders; add your app build/run steps, then use the CI workflow or local `docker buildx build` to publish images.

## Development Flow

- Add code under `src/`, tests under `tests/`.
- Run `pre-commit run --all-files` before pushing.
- Use the bump script + GH workflows for versioned releases; re-run `changelog.sh` if you publish releases manually.
