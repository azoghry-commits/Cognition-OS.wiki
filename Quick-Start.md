# Quick Start

## Requirements

- Git
- Python 3.11 or newer
- [uv](https://docs.astral.sh/uv/)

## Fresh clone verification

```powershell
git clone https://github.com/azoghry-commits/Cognition-OS.git
Set-Location Cognition-OS
uv sync --locked --extra dev
uv run --locked --extra dev python scripts/verify.py
```

The verifier runs dependency audit, Ruff, mypy, the test suite with the coverage gate, package validation, and release archive construction.

## Choose a host

- [Codex installation](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/INSTALLATION_CODEX.md)
- [Claude installation](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/INSTALLATION_CLAUDE.md)
- [OpenCode installation](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/INSTALLATION_OPENCODE.md)
- [Portable installation](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/INSTALLATION_PORTABLE.md)
- [All supported hosts](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/INSTALLATION.md)

After installation, start a fresh host session and test an explicit prompt, an implicit prompt, and a negative control. Installed files prove discovery and packaging; observed host behavior proves activation.

## First useful prompt

> Investigate this recurring service failure using the attached logs. Identify what the evidence supports, make the justified fix, and verify it.

The host should use Cognition OS only where it resolves a material analytical gap, then continue the requested work.

