# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

Checkout is the domain capability, service subtype, that takes a qualified purchase proposal to an attributable confirmation, a durable submission and verified results. It owns sessions, preparations, confirmations, attempts and their recovery. It does not own the basket, product, price, tax, reservation, order, charge, invoice, ledger, payment, fulfilment, entitlement, personal profile or generic process and approval state. The approved design (entry *Checkout conceptual design* in [RESOURCES.md](RESOURCES.md)) and [CONTRACT.md](CONTRACT.md) are the records from which code is built.

### Contract obligations

- Change [CONTRACT.md](CONTRACT.md) with any public change, and keep [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json) in agreement with it.
- Keep `SubscriptionCheckoutFacetV1` and the UUID Generator binding compatible.
- Do not assume a provider export beyond its published contract; keep the tables under *Provider and consumer reconciliation* current.
- Never call a domain that consumes Checkout; take its data and source events and publish outcomes.

### Implementation rules

- Keep the core framework-independent; Nuxt HTTP and presentation are optional parts using the same service.
- Exact decimal arithmetic only; compute no price, tax, exchange or delivery rule.
- Persist an operation intent before dispatch and reuse its key; never retry unknown money movement with a new key.
- Commit transition, receipt, history, evidence intent and outbox atomically; report uncertain outcomes as `unknown`.
- Store no card data or provider credentials, and keep personal data to the minimum evidence.
- Test substitutes stay under `testing` and refuse operational configuration.

### Conventions and verification

Versions are in [toolchain.json](toolchain.json). Use `server/`, `shared/`, `app/`, `help/` and `i18n/`; no `src/`. British English. Verification is defined under *Acceptance and verification* in [CONTRACT.md](CONTRACT.md).
