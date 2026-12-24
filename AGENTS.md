# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

`@nuxt-layers/search` is a platform technical service: it indexes minimised discovery projections published by source owners and answers permission-safe queries over them. It is a framework-independent TypeScript service with an optional Nuxt layer.

- **Owns:** source registration, projection contracts and Search-owned adapters, derived indexes, ingestion, reconciliation, relevance, query execution, local suppression, maintenance, receipts, its events and operational measures.
- **Never owns or decides:** source information, publication, access or field policy, detail and actions; identity, roles or grants; settings values; rights requests; vocabularies, translations or places.
- **Contract first:** [CONTRACT.md](CONTRACT.md) is the only public surface. A change to public behaviour, or to what is implemented, updates it, the declarations and [CHANGELOG.md](CHANGELOG.md) in the same pull request. If it conflicts with the approved design (entry *Search conceptual design* in [RESOURCES.md](RESOURCES.md)), resolve the conflict before building.

### Rules that implementation must keep

- Restrict to authorised sources, items and fields before matching, scoring, counting, faceting or suggesting; never post-filter an unrestricted top-N. Apply the same to every new retrieval or export path.
- Fail closed for unknown access, rights, expiry, time, settings and required evidence. No in-memory, permissive or substitute provider in operational configuration.
- Withdrawal and suppression take precedence over all other work, including rebuild and restore.
- No query text, excerpts, credentials or personal details in logs, events, measures or evidence.
- Consume other artefacts only through the published interfaces named in the contract. Where the contract records a missing or unfit provider interface, keep the affected feature unavailable; do not invent one.
- No install scripts. No cross-artefact private imports or schema access.

### Verification

Prepare the test specification and contract tests before behaviour; maintain the storage register and `examples/minimal-host`. Use the toolchain in `toolchain.json`; do not edit its values by hand once toolchain synchronisation applies.
