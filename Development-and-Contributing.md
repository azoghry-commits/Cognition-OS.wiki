# Development and Contributing

Use a focused branch and pair every behavior change with the test that proves it. Keep formatting, refactors, documentation, and feature behavior in reviewable commits where practical.

```powershell
uv sync --locked --extra dev
uv run --locked --extra dev pytest -q tests/test_relevant_module.py
uv run --locked --extra dev python scripts/verify.py
```

Before opening a pull request:

- Confirm a fresh clone can install and run the documented verifier.
- Update user-facing and architectural documentation when behavior changes.
- Keep generated artifacts synchronized with their source and generator.
- State what was verified locally and what still requires a live host or provider.
- Avoid secrets, local credentials, generated caches, and unrelated worktree changes.

Planning and contribution references:

- [Contributing guide](https://github.com/azoghry-commits/Cognition-OS/blob/main/CONTRIBUTING.md)
- [Development guide](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/DEVELOPMENT.md)
- [Development roadmap](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/DEVELOPMENT_ROADMAP.md)
- [Release checklist](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/RELEASE_CHECKLIST.md)

