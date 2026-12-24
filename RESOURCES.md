# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned. Reviewed 2026-12-24.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| Search conceptual design | Ownership, behaviour, interfaces and acceptance | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/search/services-record.md) |
| Search descriptor | Interface identifiers and relationships | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/services/search/artefact.json) |
| Architecture Standard | Applicable requirements | [architecture-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/architecture-standard.md) |
| Capability Standard | Applicable requirements | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Composition Standard | Applicable requirements | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Engineering Standard | Applicable requirements | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Identity and Access Standard | Applicable requirements | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Nuxt Layer Standard | Applicable requirements | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| Presentation Standard | Applicable requirements | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Privacy Standard | Applicable requirements | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Security Standard | Applicable requirements | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| TypeScript Package Standard | Applicable requirements | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| ADR-0001 | Repositories and composition | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0002 | Persistence and owned schemas | [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0005 | Identity and Access Management Suite | [ADR-0005-iam-suite.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0005-iam-suite.md) |
| ADR-0006 | Data-store security | [ADR-0006-polyglot-persistence-and-data-store-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) |
| ADR-0008 | Delivery and dependencies | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless capabilities | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Help and internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Specialisation and composition | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0019 | Framework independence | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0022 | Shared information and discovery ownership | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |

## Provider contracts reviewed

Informative record of the public contracts this contract was reconciled against. Software dependencies follow ADR-0008.

| Entry | Used for | Verified reference |
|---|---|---|
| clock | Time | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| configuration | Settings | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| error-normalisation | Error catalogue | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| uuid-generator | Identifiers | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| cryptographic | Digests and sealed cursors | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| iam-integration | Scoped caller and access | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) |
| authorisation | Decision and permission types | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| audit | Evidence | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| logging | Diagnostics | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| message-queue | Event handoff and replay | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| scheduler | Task triggering | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| workflow | Approval outcomes | [CONTRACT.md](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) |
| caching | Result cache | [CONTRACT.md](https://github.com/nuxt-layers/caching/blob/master/CONTRACT.md) |
| integrations | External providers | [CONTRACT.md](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md) |
| help | Projections and search port | [CONTRACT.md](https://github.com/nuxt-layers/help/blob/master/CONTRACT.md) |
| reporting | Index request port | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| publisher | Source cooperation | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) |
| privacy | Copy and rights cooperation | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| legal-compliance | Catalogue projections | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| theme-manager | Semantic theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| ui | Components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |

## Related conceptual designs

Informative: they explain provider intent where no complete public contract is published. They do not add to this contract.

| Entry | Used for | Verified reference |
|---|---|---|
| Federation design | Remote exchange and withdrawal | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/federation/services-record.md) |
| Integrations design | External operations | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/integrations/services-record.md) |
| Workflow design | Approval outcomes | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/workflow/capability-record.md) |

## Infrastructure

Normative for resource selection.

| Entry | Governs | Verified reference |
|---|---|---|
| Infrastructure contract | Resources, application search facilities, time assurance and gates | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |
| Infrastructure catalogue | Database, extension and time resources | [infrastructure.json](https://github.com/nuxt-layers/infrastructure/blob/master/infrastructure.json) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
| Development Tools catalogue | Toolchain versions recorded in `toolchain.json` | [toolchain-catalogue.json](https://github.com/nuxt-layers-test/development-tools/blob/master/toolchain-catalogue.json) |

## Standards

Normative where the contract or design names the format or target; entries marked informative are not. Links were taken from established publisher locations and were not retrieved during this review, so verify them before relying on them for acceptance.

| Entry | Used for | Verified reference |
|---|---|---|
| BCP 47 | Language tags | [BCP 47](https://www.rfc-editor.org/info/bcp47) |
| Unicode UAX #29 | Text segmentation | [Unicode UAX #29](https://www.unicode.org/reports/tr29/) |
| Unicode UTS #10 | Collation | [Unicode UTS #10](https://www.unicode.org/reports/tr10/) |
| JSON Schema 2020-12 | Exported schemas | [JSON Schema 2020-12](https://json-schema.org/draft/2020-12) |
| RFC 3339 | Instants | [RFC 3339](https://www.rfc-editor.org/info/rfc3339) |
| RFC 9110 | HTTP semantics | [RFC 9110](https://www.rfc-editor.org/info/rfc9110) |
| RFC 9457 | Problem details | [RFC 9457](https://www.rfc-editor.org/info/rfc9457) |
| RFC 9562 | Identifiers | [RFC 9562](https://www.rfc-editor.org/info/rfc9562) |
| WCAG 2.2 | Screens at level AA | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) |
| OWASP ASVS 5.0 | Security assurance | [OWASP ASVS 5.0](https://owasp.org/www-project-application-security-verification-standard/) |
| ISO/IEC 25010:2023 | Informative: quality model | [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html) |
