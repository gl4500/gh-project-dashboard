# AGENTS.md: gh-project-dashboard

Shared instructions for any coding agent working in this repository (Claude Code, Codex or others).
`CLAUDE.md` imports this file. The operator's user-level rules also apply. If they conflict with this
file, stop and ask the operator.

## Project
A fork of a Smart Greenhouse project: Arduino Mega firmware, a Node-RED flow (`node-red/flows.json`), a SQLite schema (`Database/`) and shell setup scripts.

## Scope
- Work only inside this repository.
- Shared team project fork: keep changes to what the task asks.

## Toolchain (baseline 2026-11-28; recheck before relying on it)
| Item | Declared | Notes |
|---|---|---|
| Runtime | Arduino firmware (`.ino`); Node-RED; bash; Python (`scripts/data_analysis.py`) | No version pins |
| Dependencies | Installer-script Node-RED package lists and Arduino AVR core setup; sketch sensor-library includes; pandas imported by `scripts/data_analysis.py` | No unified manifest/lock; inspect declarations without running installers or fetching packages |
| Tests | none |  |
| Lint / SAST | none |  |
| Hooks | none |  |
| CI | none |  |
Use the declared tools, not whatever is first on PATH. Anything not listed is unverified.

## Workflow
- Branch from `main`. Stage explicit paths; never `git add -A` or `-a`.
- Tests first for behavior changes where tests exist: watch the new test fail, then make it pass.
- Commit and push only within existing task authorization; report any unpublished changes. Open a PR. The agent that did not author it reviews the exact head SHA. Merge only under applicable explicit operator authorization, after exact-head peer review and required checks; otherwise hand the PR to the operator.
- Never skip hooks without operator authorization.

## Safety
- Never run the installer scripts (`scripts/gh_installer_v5.sh`, `scripts/testing/gh_installer_v6.sh`). They need root, run a full system upgrade and pipe downloads into bash.
- Firmware upload scripts flash real hardware, and `scripts/tailscale.sh` configures a VPN. Run them only with operator authorization.
- Keep network addresses as placeholders.
- Firmware and Node-RED flows can drive physical actuators through serial/MQTT and write database/files. Do not connect, flash, import/activate live flows, send actuator commands or recreate a live database without explicit session-scoped authorization covering the target and operation. Use isolated synthetic data and mocked/disconnected transports for development; do not treat a dashboard import as passive inspection.
- Never commit `.env` files or credentials. Tool installs, settings or hook changes need the operator. Delete only by exact path.
- This repository is public. Put no local paths, machine names, credentials or private project details in tracked files.
- Exact paths and process identities are safeguards, not permission to delete data or stop processes. Act only within existing task authorization and preserve other agents' work.

## References
`README.md` (some script and folder names in it are out of date), `Docs_Diagrams/`.
