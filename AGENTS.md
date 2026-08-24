# Project Instructions

## Purpose

This repository contains concise, human-reviewable workstation setup guides that a local coding agent can execute directly.

## Working rules

- Read `README.md` and the requested guide completely before making machine-level changes.
- Detect the operating system, shell, executable paths, and relevant existing configuration; do not assume macOS, Linux, Windows, Zsh, Bash, Fish, or PowerShell.
- Prefer official installers and documentation.
- Preserve existing configuration. Make the smallest local edit needed and avoid duplicate `PATH` entries.
- Do not convert a guide into an installer or bootstrap program unless the user explicitly asks.
- Verify the result both in a fresh user shell and from the agent's own command environment.
- Keep commands explicit and readable. Explain any platform-specific deviation in the handoff.

## Python

- Use `uv` for Python installation and package management.
- Use the shared environment only as the default Python for one-off work.
- In a Python project, prefer `uv sync`, `uv add`, and `uv run`; do not install project dependencies into the shared environment.
