# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

## Checkout design

Normative.

| Entry | Governs | Verified reference |
|---|---|---|
| Checkout conceptual design | Ownership, behaviour, message catalogue and acceptance | [capability-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/checkout/capability-record.md) |
| Checkout descriptor | Interfaces and conceptual dependencies | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/checkout/artefact.json) |

## Governing architecture

Normative.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| Architecture Standard | Ownership and boundaries | [architecture-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/architecture-standard.md) |
| Capability Standard | Capability obligations and manifest | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Composition Standard | Assembly and registration | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Engineering Standard | Engineering and verification | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Identity and Access Standard | Callers, scope and decisions | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Security Standard | Security controls | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy Standard | Personal data handling | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Presentation Standard | Screens and accessibility | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Nuxt Layer Standard | Optional Nuxt part | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| Information architecture | Common shapes and contracts | [information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/information.md) |
| Persistence architecture | Data ownership and storage | [persistence.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/persistence.md) |
| Installation architecture | First start and lifecycle | [installation-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/installation-architecture.md) |
| ADR-0001 | Capability Repositories and Thin Composition Shells | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0002 | Composition-Supplied Persistence and Capability-Owned Schemas | [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0006 | Polyglot Persistence and Data-Store Security | [ADR-0006-polyglot-persistence-and-data-store-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) |
| ADR-0009 | Headless Capability Layers | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation Style | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Content, Rich Text, Help and Internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Trivial Composition | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Development Toolchain Baseline | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Controlled Layer Specialisation and Composition | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0017 | Tenant Hierarchy and Accountable Digital Control | [ADR-0017-tenant-hierarchy-and-accountable-digital-control.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) |
| ADR-0018 | Policy Authority, Governance and Commercial Entitlements | [ADR-0018-policy-governance-and-commercial-entitlements.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| ADR-0019 | Framework-independent software architecture | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0021 | Outcome-directed machine-assisted development | [ADR-0021-outcome-directed-machine-assisted-development.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) |
| ADR-0022 | Cohesive domain architecture and shared information | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |

## Infrastructure

Normative for the resources declared in [infrastructure-requirements.json](infrastructure-requirements.json).

| Entry | Governs | Verified reference |
|---|---|---|
| Infrastructure catalogue | Environments, resources and readiness | [infrastructure.json](https://github.com/nuxt-layers/infrastructure/blob/master/infrastructure.json) |
| Infrastructure contract | Provisioning and application binding | [CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |

## Consumed public contracts

Normative for the interface consumed, once the provider is implemented and accepted.

| Entry | Provides | Verified reference |
|---|---|---|
| IAM Integration contract | Caller and access decisions | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) |
| Authorisation contract | Permission declarations | [CONTRACT.md](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) |
| Clock contract | Time | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| UUID Generator contract | Identifiers | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| Cryptographic contract | Digests and profiles | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| Error Normalisation contract | Safe errors | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Configuration contract | Settings | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| Audit contract | Accountable evidence | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Policy contract | Policy evaluation | [CONTRACT.md](https://github.com/nuxt-layers/policy/blob/master/CONTRACT.md) |
| Workflow contract | Procedure outcomes | [CONTRACT.md](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) |
| Inventory contract | Stock reservation | [CONTRACT.md](https://github.com/nuxt-layers/inventory/blob/master/CONTRACT.md) |
| Booking contract | Capacity reservation | [CONTRACT.md](https://github.com/nuxt-layers/booking/blob/master/CONTRACT.md) |
| Order contract | Commercial commitment | [CONTRACT.md](https://github.com/nuxt-layers/order/blob/master/CONTRACT.md) |
| Payment Gateway contract | Payment operations | [CONTRACT.md](https://github.com/nuxt-layers/payment-gateway/blob/master/CONTRACT.md) |
| Billing contract | Charges | [CONTRACT.md](https://github.com/nuxt-layers/billing/blob/master/CONTRACT.md) |
| Pricing contract | Quotes | [CONTRACT.md](https://github.com/nuxt-layers/pricing/blob/master/CONTRACT.md) |
| Product contract | Item facts | [CONTRACT.md](https://github.com/nuxt-layers/product/blob/master/CONTRACT.md) |
| Marketplace contract | Seller standing | [CONTRACT.md](https://github.com/nuxt-layers/marketplace/blob/master/CONTRACT.md) |
| Party contract | Representation | [CONTRACT.md](https://github.com/nuxt-layers/party/blob/master/CONTRACT.md) |
| Logistics contract | Fulfilment options | [CONTRACT.md](https://github.com/nuxt-layers/logistics/blob/master/CONTRACT.md) |
| Shopping Basket contract | Basket consumer | [CONTRACT.md](https://github.com/nuxt-layers/shopping-basket/blob/master/CONTRACT.md) |
| Subscription contract | Facet consumer | [CONTRACT.md](https://github.com/nuxt-layers/subscription/blob/master/CONTRACT.md) |
| Privacy contract | Rights and disposal | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Legal Compliance contract | Legal obligations | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Message Queue contract | Event custody | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| Scheduler contract | Task invocation | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| Temporal Gateway contract | Durable execution | [CONTRACT.md](https://github.com/nuxt-layers/temporal-gateway/blob/master/CONTRACT.md) |
| Logging contract | Diagnostics | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Observability contract | Signals | [CONTRACT.md](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) |
| Notifications contract | Notice intent | [CONTRACT.md](https://github.com/nuxt-layers/notifications/blob/master/CONTRACT.md) |
| Reporting contract | Report source consumer | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| Theme Manager contract | Theme | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| UI contract | Components | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Process contract | Process outcomes | [CONTRACT.md](https://github.com/nuxt-layers/process/blob/master/CONTRACT.md) |

## Shared repository resources

Normative.

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, contribution and security text, Git, editor and Node configuration, and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## External standards

Informative references; adopting one is not a certification claim. Legal duties depend on jurisdiction and merchant and are determined separately.

| Entry | Informs | Verified reference |
|---|---|---|
| WCAG 2.2 | Accessibility level AA | [W3C](https://www.w3.org/TR/WCAG22/) |
| RFC 9457 | HTTP problem details | [IETF](https://www.rfc-editor.org/rfc/rfc9457) |
| ISO 10008:2022 | Consumer electronic commerce transactions | [ISO](https://www.iso.org/standard/80594.html) |
| CMA209 | UK price transparency | [GOV.UK](https://www.gov.uk/government/publications/price-transparency-cma209) |
| Consumer Contracts Regulations 2013, regulation 14 | UK payment obligation and pre-contract information | [legislation.gov.uk](https://www.legislation.gov.uk/uksi/2013/3134/regulation/14) |
| PCI DSS payment-page guidance | Conditional card environments | [PCI SSC](https://blog.pcisecuritystandards.org/new-information-supplement-payment-page-security-and-preventing-e-skimming) |
