# Architecture

Cognition OS is a local library and plugin package rather than a network service. Its main layers are:

1. **Host adapters** expose portable skills and commands in the format expected by each agent host.
2. **Skills** route a task to a focused method and define activation and nonactivation behavior.
3. **Cognitive core** stores the canonical framework definitions and analytical contracts.
4. **Deterministic helpers** validate schemas, perform bounded calculations, and emit inspectable JSON.
5. **Evidence and governance** distinguish structural validation, deterministic correctness, and observed native-host behavior.

```mermaid
flowchart LR
  U[User task] --> H[Agent host]
  H --> S[Selected Cognition OS skill]
  S --> F[Canonical framework]
  S --> D[Deterministic helper]
  F --> H
  D --> H
  H --> O[Requested deliverable]
```

The host owns task execution, permissions, tools, and communication. Cognition OS supplies advisory methods and deterministic checks. It does not silently persist cases, call model APIs, or grant itself new permissions.

Further reading:

- [Architecture](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/ARCHITECTURE.md)
- [Hybrid architecture](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/HYBRID_ARCHITECTURE.md)
- [Orchestration design](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/ORCHESTRATION_DESIGN.md)
- [Data contracts](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/DATA_CONTRACTS.md)

