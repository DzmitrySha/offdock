# AGENTS.md — offdock

CLI (`offdock`) for offline Docker cache, build, and deploy on a developer machine or air-gapped host.

## Scope

- Not a deployable app service; targets a project via `--project` / `-p` and reads `.offline-docker.json` from that repo.
- Config for apps lives in the **target** project, not in this repository.

## Stack

Python CLI `offdock`; optional YAML via `pyyaml`, optional TUI via `textual`.

## Project hooks (target repo contract)

- `hooks.after_cache` — scripts after `cache` / before offline build.
- `validate.critical_vendor` — critical vendor paths in cache status.

## Agent rules

1. Russian in user-facing chat when the user writes in Russian.
2. Do not break CLI API without a major release; entrypoint is `offdock` only.
3. After code changes, verify against a real `-p <project>` when possible.
4. Keep version in sync: `pyproject.toml` and `src/offline_docker/__init__.py`.
5. Do not swallow missing hook scripts or missing critical vendor paths.