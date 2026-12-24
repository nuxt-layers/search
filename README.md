# Search

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative that develops software with AI under human direction. The project owner decides requirements, governance, acceptance and releases. All contributions meet the same standards; see [CONTRIBUTING.md](CONTRIBUTING.md).

Search helps people and applications find relevant information across approved sources without knowing which artefact owns it, and leads them to the owner's authoritative record.

This repository holds the target contract and declarations only; nothing is implemented or released.

## Capabilities

- Registration of owner-approved sources, with snapshot, change, replay and withdrawal.
- Permission-safe multilingual queries, exact lookup, suggestions, related items, filters and facets, with truthful coverage.
- Optional semantic, hybrid, geographic, external and federated retrieval.
- Suppression, rebuild, reconciliation, receipts, export and operational measures.
- Headless service and HTTP interface, with optional Nuxt screens.

It is not a source of record, a permission system, a web crawler or a reporting tool.

## Installation and integration

[CONTRACT.md](CONTRACT.md) is the only integration document: see *Install*, *Settings* and *Host passes* for composition, *Client and server functions* for queries and administration, *Source contract* for publishing content, and *Test substitutes* for developing without the implementation.

## Dependencies

PostgreSQL with its search extensions, a full-ICU runtime, trusted time, scoped caller resolution and access decisions, settings, accountable evidence, and the Error Normalisation, UUID Generator and Cryptographic libraries. Other integrations are optional.

## Documents

| Document | Holds |
|---|---|
| [CONTRACT.md](CONTRACT.md) | Public contract |
| [capability.json](capability.json) | Capability declaration |
| [infrastructure-requirements.json](infrastructure-requirements.json) | Infrastructure requirements |
| [toolchain.json](toolchain.json) | Toolchain versions |
| [AGENTS.md](AGENTS.md) | Instructions for implementers and agents |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |
| [SECURITY.md](SECURITY.md) | Reporting a vulnerability |
| [RESOURCES.md](RESOURCES.md) | External authorities |
| [CHANGELOG.md](CHANGELOG.md) | Major changes |
| [LICENSE](LICENSE) | Licence |
