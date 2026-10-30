# Host Integration

Each host has different discovery, packaging, and invocation behavior. Use the generated adapter for that host and verify the resulting installed artifact rather than copying development-only files.

| Host | Guide | Minimum proof |
| --- | --- | --- |
| Codex | [INSTALLATION_CODEX.md](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/INSTALLATION_CODEX.md) | Installed plugin inventory plus fresh-session explicit, implicit, and negative controls |
| Claude | [INSTALLATION_CLAUDE.md](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/INSTALLATION_CLAUDE.md) | Plugin discovery plus observed skill behavior |
| OpenCode | [INSTALLATION_OPENCODE.md](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/INSTALLATION_OPENCODE.md) | Clean project with one skill, one reference, positive prompt, and negative prompt |
| Portable hosts | [INSTALLATION_PORTABLE.md](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/INSTALLATION_PORTABLE.md) | Generated package validation plus host-native observation |

Do not interpret a valid manifest, copied skill, or successful package build as proof of semantic activation. Record the host, version, account scope, prompt, observed invocation, output, and limitations.

See also [cross-host compatibility](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/CROSS_HOST_COMPATIBILITY.md) and [native host evidence](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/NATIVE_HOST_EVIDENCE_2026-10-27.md).

