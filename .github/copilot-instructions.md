<!-- Auto-generated guidance for AI coding agents. Edit as repo grows. -->
# Copilot instructions for this repository

Purpose
- Give AI agents immediate, actionable context to be productive in this repository.

Repo state (discovered)
- At the time of generation there are no source files or project manifests detected (no `README.md`, `package.json`, `pyproject.toml`, `go.mod`, or `Makefile`). Confirm with the user before making language-specific changes.

Quick agent checklist (first actions)
- Run a quick repo scan: list root files and common manifests: `ls -la`, `git status`.
- If any of `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, or `Makefile` appear, open them and extract build/test commands to use.
- If the repo is empty, ask the user what project type or starter they expect before scaffolding.

Where to look next (important files/dirs)
- `README.md` — primary source of project intent and developer workflows.
- `package.json`, `pyproject.toml`, `Makefile`, `Dockerfile`, `devcontainer.json` — contain build/test/dev commands.
- `.github/` — CI workflows; check for `.github/workflows/*.yml` for test/build automation.

Project-specific conventions (discoverable patterns)
- Follow existing manifest scripts when present (for example, prefer `npm run test` over ad-hoc `node` commands).
- If a `Makefile` exists, prefer `make` targets named `build`, `test`, `lint`, or `ci`.
- If CI exists in `.github/workflows`, mirror its commands locally when running tests.

Agent behavior rules for this repository
- Do not add or modify language-specific code unless a manifest (e.g., `package.json`, `pyproject.toml`) or the user authorizes it.
- When proposing or applying changes, create a short TODO plan and update the project's TODO list before patching files.
- Keep edits minimal and focused. Don't reorganize the repo or change unrelated files.

Patch/merge guidance
- If `.github/copilot-instructions.md` already exists, merge by preserving any user-written guidance; append new discoveries under a "Repo state" or "Recent updates" heading.

What to ask the user if uncertain
- What language, framework, or starter should I assume for this repo?
- Should I scaffold a minimal project (specify which: Node/Python/Go/Rust)?

Maintenance
- Update this file after adding a new language or major component. Keep the "Repo state" section current.

If you want me to proceed: tell me the desired project type (Node/Python/Go/Rust/other) or provide an existing manifest to inspect.
