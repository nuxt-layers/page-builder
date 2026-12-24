# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Page Builder design

Normative.

| Entry | Governs | Verified reference |
|---|---|---|
| Approved Page Builder design | Scope, responsibilities and behaviour | [presentation-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/page-builder/presentation-record.md) |
| Artefact descriptor | Classification and relationships | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/page-builder/artefact.json) |
| Architecture, identity, security, privacy, presentation, engineering and composition standards | Platform requirements | [standards](https://github.com/nuxt-layers/architecture/tree/master/docs/standards) |

## Provider contracts

Normative for the interfaces consumed. A target contract is not an accepted implementation.

| Entry | Verified reference |
|---|---|
| Template Engine | [CONTRACT.md](https://github.com/nuxt-layers/template-engine/blob/master/CONTRACT.md) |
| Publisher | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) |
| Error Normalisation | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| UUID Generator | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| Rich Text | [CONTRACT.md](https://github.com/nuxt-layers/rich-text/blob/master/CONTRACT.md) |
| Theme Manager | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| UI | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Content Editor | [CONTRACT.md](https://github.com/nuxt-layers/content-editor/blob/master/CONTRACT.md) |
| Metadata | [CONTRACT.md](https://github.com/nuxt-layers/metadata/blob/master/CONTRACT.md) |
| Media | [CONTRACT.md](https://github.com/nuxt-layers/media/blob/master/CONTRACT.md) |
| Clock | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| Authorisation | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| Configuration | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Audit | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Logging | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Observability | [CONTRACT.md](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) |
| Caching | [CONTRACT.md](https://github.com/nuxt-layers/caching/blob/master/CONTRACT.md) |
| Reporting | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| Help | [CONTRACT.md](https://github.com/nuxt-layers/help/blob/master/CONTRACT.md) |
| Search | [CONTRACT.md](https://github.com/nuxt-layers/search/blob/master/CONTRACT.md) |
| Localisation | [CONTRACT.md](https://github.com/nuxt-layers/localisation/blob/master/CONTRACT.md) |
| Privacy | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Legal Compliance | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |

## External standards

Normative where CONTRACT.md relies on them.

| Entry | Used for | Verified reference |
|---|---|---|
| WCAG 2.2 | Accessibility of authoring and output | [W3C Recommendation](https://www.w3.org/TR/WCAG22/) |
| ATAG 2.0 | Accessibility of the editor and its support for accessible content | [W3C Recommendation](https://www.w3.org/TR/ATAG20/) |
| BCP 47 | Locale tags | [RFC 5646](https://www.rfc-editor.org/rfc/rfc5646) |
| JSON | Definition and exchange encoding | [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) |

Informative.

| Entry | Used for | Verified reference |
|---|---|---|
| Nuxt layers | Layer composition | [Nuxt documentation](https://nuxt.com/docs/4.x/getting-started/layers) |
