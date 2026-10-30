# Evaluation and Evidence

Cognition OS uses three distinct evidence levels:

1. **Structural validation** confirms manifests, schemas, inventories, and package contents.
2. **Deterministic verification** confirms helpers, contracts, tests, coverage, lint, types, and reproducible packaging.
3. **Native-host evidence** confirms actual discovery and behavior in a named host session.

Run the complete local gate with:

```powershell
uv sync --locked --extra dev
uv run --locked --extra dev python scripts/verify.py
```

The offline context-validity auditor verifies archive checksum and bounds, frozen inputs, complete paired runs, raw events, response consistency, strict command evidence, latency and token records, approval fingerprints, and the recorded summary. It does not execute archived Python or make model/network calls. Historical unbound evidence remains `LEGACY_UNBOUND` and cannot authorize new collection.

Read:

- [Offline evaluation audit](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/OFFLINE_EVALUATION_AUDIT.md)
- [Native context-validity evaluation v2](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/NATIVE_CONTEXT_VALIDITY_EVALUATION_V2.md)
- [Test report](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/TEST_REPORT.md)
- [Performance evaluation](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/PERFORMANCE_EVALUATION.md)

