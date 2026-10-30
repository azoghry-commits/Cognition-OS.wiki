# Security and Trust

Cognition OS is designed for local, inspectable execution. Runtime helpers avoid model API calls, network requests, dynamic evaluation, and arbitrary function selection. Inputs are schema-validated and filesystem operations are constrained to authorized project scope.

Key boundaries:

- Case storage is opt-in and project-scoped.
- Stored JSON is plain text and is not an encrypted secret store.
- A valid package or schema does not prove safe or correct native-host behavior.
- Archived evidence is verified relative to a trusted checksum; that checksum is not signer authentication.
- Historical evaluation results cannot grant new collection approval unless their exact fixtures and labels have bound approval fingerprints.
- Host credentials and bearer tokens must remain outside the repository and should be rotated if exposed.

Report security-sensitive findings privately to the maintainer before publishing exploit details. For implementation boundaries, see the [security model](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/SECURITY_MODEL.md) and [memory architecture](https://github.com/azoghry-commits/Cognition-OS/blob/main/docs/MEMORY_ARCHITECTURE.md).

