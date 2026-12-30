# Checkout public contract

| Item | Definition |
|---|---|
| Artefact | Checkout — Domain capability, service subtype; stateful framework-independent TypeScript core with optional Nuxt HTTP and presentation contribution |
| Package | `@nuxt-layers/checkout` |
| Contract | **1.0.0-target** (compatibility identifier `1`) |
| Status | Target contract only. No implementation, package release, runtime export or verification exists. It is not an accepted operational dependency. |

Checkout takes a qualified purchase proposal to an attributable customer confirmation, a durable submission and verified results. Its users are buyers, guests, organisational representatives, operators and consuming applications.

**Checkout owns** purchase sessions, preparations, immutable confirmations and submission attempts, seller groups and lines of those records, operation intents and correlation, per-group disposition, recovery history, compensation requests and residual exceptions.

**Checkout does not own** the basket, product, price, discount, tax, exchange rate, seller or listing eligibility, reservation, accepted order, charge, invoice, ledger, payment, fulfilment, entitlement, personal profile, or generic process and approval state. It is not a merchant of record, payment intermediary, legal interpreter, escrow or payout service.

A completed checkout is not captured payment or revenue, an authorised payment is not a captured one, and a submitted purchase is not an accepted order. Terms: **must**, **refuses** and **returns** are mandatory. *Selected* means the host or profile enabled the mode that needs a provider; a selected provider is mandatory for that mode.

## 1. Install

After implementation acceptance, declare `"@nuxt-layers/checkout": "github:nuxt-layers/checkout#master"` and record the resolved commit in the host lockfile. Target output is compiled ESM with TypeScript declarations, without install scripts.

| Export | Holds | Runs in |
|---|---|---|
| `@nuxt-layers/checkout` | `composeCheckout`, `CheckoutRuntime`, `CheckoutService`, `CheckoutWorker`, every type below | Server |
| `@nuxt-layers/checkout/contracts` | Types, JSON Schemas, permission, setting, error, event, log and audit declarations, `checkoutErrorCatalogue`, decimal helpers | Server and browser; no Node, Nuxt or Vue imports |
| `@nuxt-layers/checkout/adapters` | Adapters from published provider contracts to Checkout's ports, and `subscriptionCheckoutFacet` | Server |
| `@nuxt-layers/checkout/migrations` | `migrateCheckout` | Server, migration credential |
| `@nuxt-layers/checkout/testing` | `createCheckoutSubstitute` and the conformance suite | Test only |
| `@nuxt-layers/checkout/nuxt` | Optional Nuxt layer: HTTP routes, pages, components, `useCheckout` | Nuxt |
| `@nuxt-layers/checkout/presentation` | Optional Vue components and their prop and event types | Browser |
| `@nuxt-layers/checkout/capability` | `capability.json` | Any |

No other path is public. Never import private files or read the `checkout` database schema. Nuxt, Vue, UI and Theme Manager are optional peers used only by presentation.

### Compose once

```ts
import { composeCheckout, type CheckoutBindings } from '@nuxt-layers/checkout'

export async function startCheckout(bindings: CheckoutBindings) {
  const checkout = await composeCheckout(bindings, { http: false })
  const ready = await checkout.initialise()
  if (ready.state === 'unavailable') throw new Error(ready.reasons.join(','))
  return checkout
}
```

```ts
function composeCheckout(bindings: CheckoutBindings, options?: CheckoutOptions): Promise<CheckoutRuntime>

interface CheckoutOptions {
  http?: boolean                  // default false
  customerPresentation?: boolean  // default false; requires http and composed UI and Theme Manager
  operatorPresentation?: boolean  // default false; independent of customerPresentation
  schema?: string                 // default 'checkout'
}
interface CheckoutRuntime {
  service: CheckoutService
  worker: CheckoutWorker
  contextFor(caller: Caller, input?: ContextInput): Promise<Context>
  initialise(): Promise<Readiness>       // checks migrations, role, providers, settings and time; reconciles durable intents
  tasks: readonly { name: 'work'|'expiry'|'reconcile'|'retention'|'outbox'; everySeconds: number; run(): Promise<void> }[]  // from checkout.sweep-seconds; safe to overlap
  contributions: CheckoutContributions   // settings, permissions, events, report source, help, messages, error catalogue
  shutdown(deadlineMs?: number): Promise<void>   // stops intake, persists checkpoints, fences claims; default 10000
}
interface ContextInput { actingGroupId?: string; purpose?: string; correlationId?: string; deadline?: Instant; holderProof?: string }
interface Readiness { state: 'ready'|'degraded'|'unavailable'|'unknown'; reasons: string[]; features: Record<string,'ready'|'disabled'|'unavailable'> }
```

Call `composeCheckout` once per installation. It rejects with `CheckoutCompositionError { port: string; reason: 'missing'|'invalid-shape'|'incompatible' }` when a required binding is absent or malformed. There is no fallback store or provider, and no substitute is accepted outside `testing`.

With Nuxt, add `extends: ['@nuxt-layers/checkout/nuxt']`, compose with `{ http: true }`, then call `provideCheckoutRuntime(runtime)` once. Import, composition, bindings and registration together must stay within 50 lines of capability-specific host code. The host supplies bindings, route mounting and branding only.

Before start-up an operator runs `migrateCheckout({ pool: migrationPool, schema: 'checkout', runtimeRole })`. It applies owner migrations and grants transactionally and is safe to repeat. The runtime pool must not use the migration role.

## 2. Settings

Declared to Configuration with owner `checkout`, definition version 1, visibility `server` and sensitivity `organisational`; export `checkoutSettingDeclarations`. Configuration owns storage, resolution and change history; Checkout validates and enforces. There is no client override. The most restrictive legal, security, policy or source constraint prevails over any value.

| Key | Type and default | Bounds; scope | Effect |
|---|---|---|---|
| `checkout.enabled` | boolean, `false` | platform, tenant | Admits new purchases only when true and ready |
| `checkout.profiles` | `Profile[]`, none; **required** | ≤ 32 per scope; platform, tenant, group | Purchase profiles; no live default |
| `checkout.session-idle-minutes` | integer, 30 | 5–120; tenant, group | Idle expiry; an earlier source expiry prevails |
| `checkout.guest-proof-minutes` | integer, 30 | 5–120; tenant | Guest proof life; rotated on claim and recovery |
| `checkout.unsubmitted-retention-days` | integer, 7 | 1–30; tenant | Retention of unsubmitted records after release; lawful holds prevail |
| `checkout.submitted-retention-rule` | verified instruction reference, none; **required** | tenant | Live submission is refused without it |
| `checkout.max-lines` | integer, 100 | 1–200; platform, tenant | Lines per session |
| `checkout.max-seller-groups` | integer, 10 | 1–20; platform, tenant | Seller groups per session |
| `checkout.max-active-sessions-per-holder` | integer, 5 | 1–20; platform, tenant | Open sessions per holder |
| `checkout.max-active-attempts-per-tenant` | integer, 500 | 1–5000; platform, tenant | Unresolved attempts per tenant |
| `checkout.commands-per-holder-minute` | integer, 30 | 5–120; platform, tenant | Throttle; proof-abuse limits are separate and stricter |
| `checkout.owner-timeout-seconds` | integer, 10 | 1–30; platform | Call deadline. A timeout is not an outcome |
| `checkout.work-batch-size` | integer, 25 | 1–100; platform | Claims per tick, shared fairly across tenants |
| `checkout.worker-concurrency` | integer, 8 | 1–32; platform | Concurrent claims per installation |
| `checkout.claim-lease-seconds` | integer, 60 | 30–300, above owner timeout plus persistence margin; platform | Fenced claim life |
| `checkout.retry-initial-seconds` | integer, 5 | 1–30; platform | Jittered backoff start |
| `checkout.retry-maximum-seconds` | integer, 300 | 30–900, not below initial; platform | Backoff ceiling |
| `checkout.recovery-escalation-minutes` | integer, 15 | 1–60; platform, tenant | Unresolved work is escalated to operators |
| `checkout.sweep-seconds` | integer, 60 | 15–300; platform | Due-work sweep; missed work stays due |
| `checkout.customer-presentation` | boolean, `false` | platform, tenant | Enables customer screens |
| `checkout.operator-presentation` | boolean, `false` | platform, tenant | Enables operator screens |
| `checkout.allowed-return-targets` | route identifiers, `[]` | ≤ 64; platform, tenant | Permitted return destinations; arbitrary URLs refused |
| `checkout.locale-fallback` | BCP 47 tag, `en-GB` | supported tags; platform, tenant | Fallback for messages |

Automatic dispatch retries stop at 10 per operation; further dispatch needs an authorised operator. Safe read-back continues. A missing required value, an invalid value or an unreadable revision disables the affected mode. Changes apply to new work: each session pins its profile revision, and current mandatory conditions are revalidated before any irreversible act. Settings hold no secrets.

```ts
interface Profile {
  id: string; revision: string; enabled: boolean
  channels: readonly string[]
  proposalTypes: readonly string[]
  sourceAuthorities: readonly string[]          // owners or workloads allowed to supply the proposal
  commitmentOwner: string                       // registered commitment owner or outcome event source
  buyers: readonly ('guest'|'account'|'representative'|'service')[]
  paymentModes: readonly PaymentMode[]
  fulfilmentModes: readonly ('none'|'digital'|'delivery'|'collection'|'appointment')[]
  sellerGrouping: 'single'|'seller-separated'
  requiredChecks: readonly CheckKind[]
  completion: readonly CompletionRequirement[]  // every entry must hold for each required group
  compensation: readonly ('release'|'cancel'|'void'|'refund')[]
  deferredCaptureAllowed: boolean
  steps: readonly StepKind[]                    // ≤ 32 per group, in permitted order
  policyDefinition?: Ref
  deadlineSeconds?: number
}
type PaymentMode = 'immediate'|'authorise-capture-later'|'approved-credit'|'free'
type CheckKind = 'eligibility'|'representation'|'quote'|'availability'|'policy'|'legal'|'procedure'
type StepKind = 'reserve'|'commit'|'collection-authority'|'authorise'|'capture'|'acceptance'
type CompletionRequirement = 'commitment-accepted'|'reservation-confirmed'|'payment-authorised'|'payment-captured'|'credit-approved'|'source-result'
```

Profiles are validated data, never scripts.

## 3. Host passes

`CheckoutBindings` is one object. Checkout owns these port shapes: they state what Checkout consumes, not what another artefact exports. `@nuxt-layers/checkout/adapters` maps published providers as set out in §10, so the host writes no domain adapter, store or relay for a provider listed there as satisfiable.

| Binding | Required | Provider | Without it |
|---|---|---|---|
| `installationId` | Yes | Host | Composition refused |
| `database` | Yes | Application PostgreSQL 18 | Every operation refuses `checkout.dependency-unavailable` |
| `iam` (`resolveCaller`, `decide`) | Yes | IAM Integration | Protected operations refuse |
| `clock` | Yes | Clock, with time-assurance evidence | Time-sensitive and irreversible work refuses `checkout.time-unavailable` |
| `uuid` | Yes | UUID Generator | New records refuse |
| `cryptography` | Yes | Cryptographic | Guest proofs, digests and cursors refuse |
| `configuration` | Yes | Configuration | Commands refuse |
| `audit` | Yes | Audit | Gated acts refuse `checkout.audit-unavailable` |
| `policy` | Yes | Policy | Acts needing current policy evidence refuse `checkout.policy-unavailable` |
| `proposals` | For reference-based start | Qualified proposal source that does not consume Checkout | `start` accepts only qualified proposals from trusted sources |
| `quotes` | For proposals that carry no quote | Pricing or a qualified quote authority | Proposals without their own qualified quotes are refused |
| `commitments` | For profiles that commit through a port | Order or an equivalent commitment owner | Those profiles unavailable |
| `collection` | For paid profiles | Order, Billing or agreement owner | Collection refused |
| `payments` | For payment routes | Payment Gateway | Paid-by-gateway routes unavailable; free and approved credit still work |
| `reservations` | For capacity profiles | Inventory, Booking or other capacity owner | Those profiles unavailable |
| `eligibility` | Where a profile requires it | Product, Marketplace, Party, Verification, source domain | Affected mode unavailable |
| `procedures` | Where policy requires a procedure | Workflow | Those acts refuse `checkout.procedure-required` |
| `constraints` | Where rules apply | Legal Compliance, Privacy | Affected processing, disclosure or disposal refuses |
| `fulfilment` | For delivery or collection options | Logistics or service owner | Those options unavailable |
| `events` | No | Message Queue | Events stay in the outbox; consumers read current state |
| `scheduler` | No | Scheduler | The host runs `tasks`; with neither, no unattended processing is promised |
| `execution` | No | Temporal Gateway | Native durable execution |
| `diagnostics` | No | Logging | Bounded local buffer; readiness degraded |
| `signals` | No | Observability | No signals emitted |
| `notices` | No | Notifications | No notices; status remains readable |

Checkout also depends directly on the framework-independent `@nuxt-layers/error-normalisation` library. It never calls Shopping Basket, Shop, Reporting, Subscription, Enrolment, Membership, Course, Events or any other domain that consumes Checkout; such domains supply data and receive outcomes (§10).

### Port types

```ts
interface PortCall { scope: Scope; actor: Ref; purpose: string; correlationId: string; deadline: Instant; signal?: AbortSignal }
type PortResult<T> =
  | { status: 'ok'; value: T }
  | { status: 'refused'|'unavailable'|'unknown'; code?: string; reference?: Ref }
type Port<T> = Promise<PortResult<T>>

interface OwnerOutcome {                 // every command sent to a source owner returns this
  status: 'succeeded'|'rejected'|'pending'|'action-required'|'unknown'
  operationKey: string; reference?: Ref; revision?: string
  observedAt: Instant; validUntil?: Instant; code?: string; action?: ActionDescriptor
}
interface OwnerCommand {                 // carried by every command sent to a source owner
  operationKey: string                   // stable per attempt, step and seller group; reused on every retry
  source: Ref; action: string; authority: Ref
  amount?: Money; lines: readonly { lineId: string; item: Ref; quantity: Decimal; unit: string }[]
  evidence?: readonly Ref[]
}

interface CryptographyPort {
  randomProof(c: PortCall): Port<string>                             // at least 256 bits from a secure source
  digest(c: PortCall, canonical: Uint8Array, purpose: string): Port<string>
  verify(c: PortCall, canonical: Uint8Array, digest: string, purpose: string): Port<boolean>
}
interface PolicyPort { evaluate(c: PortCall, i: { definition: Ref; facts: PolicyFacts; operation: Ref }): Port<PolicyEvaluation> }
interface PolicyEvaluation {
  outcome: 'permitted'|'denied'|'conditional'|'not-applicable'|'unknown'
  revisions: readonly Ref[]; evaluatedAt: Instant; validUntil?: Instant
  limits?: Record<string, Decimal>; requiredProcedures: readonly Ref[]; reasons: readonly string[]
}
interface PolicyFacts {
  scope: Scope; actorKind: CallerKind; representation?: Ref; seller: Ref; profile: Ref
  route?: string; total?: Money; sourceRevisions: readonly Ref[]; legalQualifications: readonly Ref[]
  operation: 'prepare'|'confirm'|'submit'|'cancel'|'compensate'; at: Instant
}
interface ProposalPort { getProposal(c: PortCall, i: { proposal: Ref }): Port<QualifiedProposal> }
interface QuotePort {
  quote(c: PortCall, i: { proposal: QualifiedProposal; currency?: string; promotionCodes?: readonly string[]; delivery?: Ref }): Port<readonly Quote[]>
  verify(c: PortCall, i: { quote: Ref; operationKey: string }): Port<Quote>
  release(c: PortCall, i: { quote: Ref; operationKey: string }): Port<OwnerOutcome>
}
interface ReservationPort {              // one per capacity owner
  owner: string
  reserve(c: PortCall, i: OwnerCommand & { expiresAt: Instant }): Port<OwnerOutcome>
  confirm?(c: PortCall, i: OwnerCommand & { reservation: Ref }): Port<OwnerOutcome>
  release(c: PortCall, i: OwnerCommand & { reservation: Ref; reason: string }): Port<OwnerOutcome>
  read(c: PortCall, i: { operationKey: string; reservation?: Ref }): Port<OwnerOutcome>
}
interface CommitmentPort {               // one per commitment owner
  owner: string
  submit(c: PortCall, i: OwnerCommand & { confirmation: ConfirmationEvidence }): Port<OwnerOutcome>
  requestCancel(c: PortCall, i: OwnerCommand & { commitment: Ref; reason: string }): Port<OwnerOutcome>
  read(c: PortCall, i: { operationKey: string; commitment?: Ref }): Port<OwnerOutcome>
}
interface CollectionPort {
  grant(c: PortCall, i: OwnerCommand & { commitment: Ref; payer: Ref; merchant: Ref }): Port<CollectionGrant>
  read(c: PortCall, i: { grant: Ref }): Port<CollectionGrant>
}
interface CollectionGrant {
  grant: Ref; operation: string; maximum: Money; merchant: Ref; payer: Ref
  routes: readonly string[]; validUntil: Instant; restrictions: readonly string[]; revoked: boolean
}
interface PaymentPort {
  routes(c: PortCall, i: { merchant: Ref; payer?: Ref; amount: Money; modes: readonly PaymentMode[]; source?: Ref }): Port<readonly Route[]>
  initiate(c: PortCall, i: OwnerCommand & { grant: CollectionGrant; route: string; method?: Ref; procedure?: Ref }): Port<OwnerOutcome>
  capture(c: PortCall, i: OwnerCommand & { payment: Ref }): Port<OwnerOutcome>
  void(c: PortCall, i: OwnerCommand & { payment: Ref; reason?: string }): Port<OwnerOutcome>
  refund(c: PortCall, i: OwnerCommand & { payment: Ref; reason: string }): Port<OwnerOutcome>
  beginAction(c: PortCall, i: { payment: Ref; returnTarget: string }): Port<ActionDescriptor>
  completeReturn(c: PortCall, i: { payment: Ref; returnReference: string; providerReturn?: ProviderReturn }): Port<OwnerOutcome>
  read(c: PortCall, i: { operationKey: string; payment?: Ref }): Port<OwnerOutcome>
  information?: {                        // optional, per provider route; never moves or holds money
    begin(c: PortCall, i: { route: string; merchant: Ref; fields: readonly string[]; correlation: string; returnTarget: string; source?: Ref }): Port<ActionDescriptor>
    read(c: PortCall, i: { correlation: string; resultReference: string; providerReturn?: ProviderReturn }): Port<ProviderFacts>
  }
}
interface ProviderReturn { correlation: string; data: Readonly<Record<string, string>> }   // untrusted values from the provider redirect
interface Route { id: string; kind: 'gateway'|'credit'|'free'; mode: PaymentMode; label: string; express: boolean; information: boolean; method?: Ref; maskedMethod?: string }
interface ProviderFacts {
  source: Ref; observedAt: Instant; validUntil: Instant; permittedUse: readonly string[]
  fields: readonly { name: string; value: string; verification: 'verified'|'unverified'; intendedRecipient?: string }[]
}
interface EligibilityPort {
  check(c: PortCall, i: { kind: 'item'|'seller'|'representation'|'claim'; subject: Ref; proposal: Ref }): Port<{ eligible: boolean; evidence: Ref; validUntil: Instant; reasons: readonly string[] }>
}
interface ProcedurePort {
  getOutcome(c: PortCall, i: { procedure: Ref; operation: Ref; inputDigest: string; requirement: Ref }):
    Port<{ outcome: 'fulfilled'|'not-fulfilled'|'pending'|'unknown'; evidence?: Ref; policyRevision: string; validUntil?: Instant }>
}
interface ConstraintPort {
  qualify(c: PortCall, i: { merchant: Ref; activity: string; jurisdiction?: string; purpose: string }):
    Port<{ disclosures: readonly Disclosure[]; acknowledgements: readonly Acknowledgement[]; retentionRule?: Ref; holds: readonly Ref[]; provenance: readonly Ref[] }>
}
interface FulfilmentPort {
  options(c: PortCall, i: { lines: readonly { item: Ref; quantity: Decimal; unit: string }[]; destination?: Ref; context: 'delivery'|'collection'|'appointment' }):
    Port<readonly { option: Ref; label: string; feeQuote?: Ref; restrictions: readonly string[]; validUntil: Instant }[]>
}
```

```ts
interface CheckoutBindings<E = unknown> {
  installationId: string
  database: { pool: import('pg').Pool; runtimeRole: string }
  iam: IamPort<E>; clock: ClockPort; uuid: UuidPort; cryptography: CryptographyPort
  configuration: ConfigurationPort; audit: AuditPort; policy: PolicyPort
  proposals?: ProposalPort; quotes?: QuotePort; commitments?: readonly CommitmentPort[]
  collection?: CollectionPort; payments?: PaymentPort; reservations?: readonly ReservationPort[]
  eligibility?: EligibilityPort; procedures?: ProcedurePort; constraints?: ConstraintPort; fulfilment?: FulfilmentPort
  events?: EventsPort; scheduler?: SchedulerPort; execution?: ExecutionPort
  diagnostics?: DiagnosticsPort; signals?: SignalsPort; notices?: NoticesPort
}
interface IamPort<E> {
  resolveCaller(event: E): Promise<Caller | null>       // null only when positively unauthenticated
  decide(caller: Caller, action: string, resource: { scope: Scope; owner: 'checkout'; type: string; id?: string }):
    Promise<{ allowed: true; reference: Ref; validUntil: Instant } | { allowed: false; reason: string }>
}
interface ClockPort { now(): Instant; assurance(): Promise<{ qualified: boolean; evidence?: Ref }> }
interface UuidPort { generateUuid: typeof import('@nuxt-layers/uuid-generator').generateUuid }
interface ConfigurationPort { resolve(c: PortCall, i: { keys: readonly string[] }): Port<{ revision: string; values: Readonly<Record<string, unknown>> }> }
interface AuditPort {
  submit(c: PortCall, i: { sourceEventId: string; type: string; version: 1; action: string; target: Ref; outcome: string; occurredAt: Instant; observedAt: Instant; attributes: Readonly<Record<string, string>> }): Port<{ receipt: Ref }>
  reconcile(c: PortCall, i: { sourceEventId: string }): Port<{ receipt: Ref }>
}
interface EventsPort { publish(c: PortCall, event: CheckoutEvent): Port<{ receipt: Ref }> }   // ok only after durable custody
interface SchedulerPort { register(tasks: CheckoutRuntime['tasks']): Promise<void> }
interface ExecutionPort {                              // one active execution authority per attempt
  start(c: PortCall, i: { attemptId: string; fence: number }): Port<OwnerOutcome>
  read(c: PortCall, i: { attemptId: string }): Port<OwnerOutcome>
}
interface DiagnosticsPort { submit(record: { event: `checkout.${string}`; level: 'info'|'warn'|'error'; attributes: Readonly<Record<string, string | number>> }): void }
interface SignalsPort { record(name: string, value: number, attributes: Readonly<Record<string, string>>): void }
interface NoticesPort { submit(c: PortCall, i: { purpose: string; recipient: Ref; template: string; parameters: Readonly<Record<string, string>> }): Port<{ receipt: Ref }> }
interface CheckoutContributions {
  settings: readonly unknown[]        // Configuration setting declarations
  permissions: readonly unknown[]     // Authorisation permission declarations
  errorCatalogue: import('@nuxt-layers/error-normalisation').Catalogue
  events: readonly { type: string; schemaVersion: 1 }[]
  auditEvents: readonly string[]; logEvents: readonly string[]
  reportSource: Pick<CheckoutService, 'readReportSource'>
  help: readonly { contextId: string; locale: string; visibility: 'public'|'operator'|'integration'; version: string }[]
  messages: Readonly<Record<string, Readonly<Record<string, string>>>>   // locale → key → text
}
```

`diagnostics`, `signals` and `notices` receive only allow-listed fields; none may carry personal details, payment data or secrets.

## 4. Client and server functions

### Common types

```ts
type Instant = string   // UTC, RFC 3339
type Decimal = string   // exact decimal; never a binary float
type Scope = { installationId: string; authorityDomain: 'installation'|'application' } & (
  | { scopeKind: 'installation-system'; tenantId?: never; ownerGroupId?: never }
  | { scopeKind: 'tenant'; tenantId: string; ownerGroupId?: never }
  | { scopeKind: 'group'|'personal-tenant'; tenantId: string; ownerGroupId: string }
  | { scopeKind: 'personal-installation'; tenantId?: never; ownerGroupId: string })
interface Ref { owner: string; type: string; id: string; scope: Scope; revision?: string }
interface Money { amount: Decimal; currency: string }        // ISO 4217 code and its scale
type CallerKind = 'guest'|'person'|'representative'|'service'
interface Caller {
  scope: Scope; kind: CallerKind; subjectId: string|null; principal: Ref
  service?: Ref; delegation?: Ref; purpose: string
  assurance: { level: string; phishingResistant: boolean; authenticatedAt?: Instant; phishingResistantAt?: Instant; expiresAt?: Instant }
}
interface Context { scope: Scope; actor: Ref; authority: Ref; purpose: string; correlationId: string; deadline: Instant }
interface Command { key: string; expectedRevision?: number }  // key: 1–128 printable ASCII; revision required wherever a record exists
interface PageRequest { limit?: number; cursor?: string }     // default 25, maximum 100
interface Page<T> { items: readonly T[]; cursor?: string; asOf: Instant; coverage: 'complete'|'partial'|'unknown' }
```

A `Context` comes only from `contextFor` with a caller produced by `resolveCaller` or a verified workload. Client-supplied actor, scope, price or owner results are never trusted.

### Results

```ts
type QueryResult<T> =
  | { status: 'ok'; value: T; revision: string; observedAt: Instant }
  | { status: 'refused'|'unknown'|'unavailable'; error: CheckoutError }
type CommandResult<T> =
  | { status: 'committed'; value: T; receipt: Ref; revision: string; replayed: boolean }
  | { status: 'pending'|'unknown'; operation: Ref; error?: CheckoutError }
  | { status: 'rejected'; error: CheckoutError }
type Q<T> = Promise<QueryResult<T>>
type M<T> = Promise<CommandResult<T>>
interface CheckoutError {
  code: `checkout.${string}`; category: string; retry: 'yes'|'no'|'conditional'|'unknown'
  messageKey: string; field?: string; correlation: string
  outcome?: 'rejected'|'failed'|'cancelled'|'timed_out'|'uncertain'|'unknown'|'not_committed'|'committed'
}
```

`committed` confirms only Checkout's own transition, never a later effect at a source owner. `pending` means durably accepted with the outcome outstanding. `unknown` means reconcile by the same key or the returned reference before any new action.

### Records

```ts
type SessionState = 'open'|'prepared'|'awaiting-confirmation'|'confirmed'|'submitted'|'abandoned'|'expired'
type AttemptState = 'submitted'|'processing'|'customer-action-required'|'approval-pending'
  |'completed'|'partially-completed'|'rejected'|'cancelled'|'recovery-required'
type OperationState = 'intended'|'dispatched'|'pending'|'action-required'|'unknown'|'succeeded'|'rejected'|'withdrawn'

interface QualifiedProposal {
  proposal: Ref                       // owner, identity and revision of the source
  type: string; profile: string; channel: string
  basket?: Ref
  lines: readonly ProposalLine[]
  quotes?: readonly Quote[]           // only where the source is the qualified quote authority
  buyer?: Ref; recipient?: Ref
  evidence: readonly Ref[]            // offer, eligibility or admission evidence from the source
  basketIntent?: BasketIntent         // present where the source is a Shopping Basket preparation
  validUntil: Instant; digest: string
}
interface BasketIntent { preparationId: string; correlationId: string; lines: readonly { sourceLine: string; lineId: string; lineVersion: number }[] }
interface ProposalLine { sourceLine: string; item: Ref; variant?: Ref; quantity: Decimal; unit: string; seller: Ref; description: string; options?: Record<string,string> }
interface Selections {
  lines?: readonly { lineId: string; quantity?: Decimal; options?: Record<string,string> }[]
  contact?: Record<string,string>; contactRef?: Ref
  fulfilment?: readonly { groupId: string; option: Ref; destination?: Ref }[]
  promotionCodes?: readonly string[]; route?: string; method?: Ref
}
interface Quote {
  quote: Ref; seller: Ref; currency: string
  lines: readonly { sourceLine: string; quantity: Decimal; unit: string; unitPrice: Money; discount: Money; tax: Money; total: Money }[]
  subtotal: Money; discount: Money; tax: Money; mandatoryFees: Money; total: Money
  terms: readonly Ref[]; hold?: Ref; validUntil: Instant; restrictions: readonly string[]
}
interface Disclosure { id: string; kind: 'seller-identity'|'term'|'cancellation'|'delivery'|'recurring'|'partial-completion'|'other'; reference: Ref; text: string; locale: string; revision: string }
interface Acknowledgement { id: string; required: boolean; kind: 'terms'|'payment-obligation'|'recurring-mandate'|'source'; reference: Ref }
interface FieldDescriptor { name: string; purpose: string; required: boolean; source: 'customer'|'saved'|'provider'|'owner'; editable: boolean; validUntil?: Instant }
interface Blocker { code: `checkout.${string}`; field?: string; groupId?: string }
interface ActionDescriptor { actionId: string; kind: 'redirect'|'widget'|'challenge'|'approval'; handoff: string; expiresAt: Instant; method?: 'GET'|'POST'; fields?: Readonly<Record<string,string>> }

interface GroupView {
  groupId: string; seller: Ref; merchant?: Ref; currency: string
  subtotal: Money; discount: Money; tax: Money; mandatoryFees: Money; total: Money
  quote?: Ref; fulfilment?: Ref; paymentMode: PaymentMode
  lines: readonly LineView[]
}
interface LineView {
  lineId: string; sourceLine: string; item: Ref; variant?: Ref; description: string
  quantity: Decimal; unit: string; total: Money; reservation?: Ref
}
interface PreparationView {
  preparationId: string; sessionRevision: number; digest: string
  groups: readonly GroupView[]; disclosures: readonly Disclosure[]; acknowledgements: readonly Acknowledgement[]
  routes: readonly Route[]; fields: readonly FieldDescriptor[]; blockers: readonly Blocker[]
  express: { eligible: boolean; blockers: readonly Blocker[] }
  partialCompletionPossible: boolean; observedAt: Instant; validUntil: Instant
}
interface SessionView {
  sessionId: string; revision: number; state: SessionState; channel: string
  profile: { id: string; revision: string }; proposal: Ref
  preparation?: PreparationView; confirmation?: ConfirmationEvidence; attemptId?: string
  permittedActions: readonly string[]; createdAt: Instant; updatedAt: Instant; expiresAt: Instant
}
interface ConfirmationEvidence {
  confirmationId: string; sessionId: string; preparationId: string; preparedRevision: number; digest: string
  buyer: Ref; representation?: Ref; termsVersions: readonly Ref[]; acknowledgements: readonly string[]
  locale: string; route: string; paymentObligation: 'obligation-to-pay'|'agreed-credit'|'free'
  groups: readonly GroupView[]; confirmedAt: Instant
}
interface OutcomeGroupView extends GroupView {
  disposition: 'pending'|'action-required'|'completed'|'rejected'|'cancelled'|'unknown'
  commitment?: Ref; collection?: Ref; payment?: Ref
  paymentStatus: 'not-applicable'|'deferred'|'authorised'|'captured'|'voided'|'refunded'|'declined'|'unknown'
  operations: readonly { operationId: string; step: StepKind|'cancel'|'compensate'; owner: string; state: OperationState; reference?: Ref; observedAt?: Instant; code?: string }[]
  observedAt?: Instant
}
interface AttemptView {
  attemptId: string; revision: number; sessionId: string; confirmationId: string; state: AttemptState
  groups: readonly OutcomeGroupView[]; actions: readonly ActionDescriptor[]
  cancellationRequested?: Instant; residualException?: { reason: string; evidence: Ref; recordedAt: Instant }
  permittedActions: readonly string[]; stale: boolean
  acceptedAt: Instant; updatedAt: Instant; completedAt?: Instant
}
interface HistoryEntry {
  entryId: string; revision: number; action: string; actor: Ref; assurance?: string; reason?: string
  sources: readonly Ref[]; from?: string; to?: string; occurredAt: Instant; observedAt: Instant
  correlationId: string; corrects?: string; receipt?: Ref
}
```

Identifiers are UUID Generator text values. Revisions are positive, monotonic integers. Every record is scoped by installation, tenant and group. Confirmations are immutable; history is append-only and corrections link the earlier entry.

### Lifecycle

| From | To | Trigger |
|---|---|---|
| — | `open` | `start`, or `retryGroups` for a new session |
| `open` | `prepared` | `prepare` records a preparation that still has blockers or missing facts |
| `open`, `prepared` | `awaiting-confirmation` | `prepare` records a complete, confirmable preparation |
| `awaiting-confirmation` | `confirmed` | `confirm` of the exact revision and digest |
| `awaiting-confirmation`, `confirmed` | `submitted` | `submit` (atomic confirm and submit from `awaiting-confirmation`) |
| `prepared`, `awaiting-confirmation`, `confirmed` | `open` | A material edit or source change; preparation and confirmation are invalidated |
| `expired` | `open` | `prepare`, where the source still permits: all facts are refreshed and fresh confirmation is required |
| Any unsubmitted | `abandoned` | `abandon`; final |
| `open`, `prepared`, `awaiting-confirmation`, `confirmed` | `expired` | The earliest deadline |

A submitted session is immutable and links to exactly one attempt. Expiry or closing a browser never abandons submitted work. Expiry is inclusive at the earliest quote, hold or policy deadline and is decided by Clock, not browser time.

Attempts move from `submitted` to `processing`, `customer-action-required` or `approval-pending`, then to `completed`, `partially-completed`, `rejected` or `cancelled`. `recovery-required` is unresolved, not failed. A final state contradicted by qualified source evidence reopens `recovery-required` on the same attempt, with earlier evidence kept.

`completed` requires every required group to meet its profile's completion requirements. `partially-completed` requires at least one completed group and known non-complete results for all others. An unknown mandatory outcome keeps the attempt pending or `recovery-required`, with confirmed groups shown separately. `rejected` and `cancelled` require known results and either resolved obligations or a recorded residual exception. After submission, cancellation is a request.

Seller groups have separate terms, commitments, payment operations, taxes and outcomes. Version 1 uses seller-separated collection only; a consolidated multi-seller payment is refused.

### Operations

`CheckoutService` is the whole public service. Every method takes `(c: Context, input)`; commands include `command: Command`. Queries return `Q<T>` and commands `M<T>`.

```ts
interface CheckoutService {
  start(c: Context, i: { proposal: { ref: Ref } | { qualified: QualifiedProposal }; profile: string; channel: string; returnTarget?: string; command: Command }): M<{ session: SessionView; holderProof?: { token: string; expiresAt: Instant } }>
  getSession(c: Context, i: { sessionId: string }): Q<SessionView>
  listSessions(c: Context, i: PageRequest & { state?: SessionState; channel?: string; source?: string; from?: Instant; to?: Instant; sort?: 'created'|'updated' }): Q<Page<SessionView>>
  claimSession(c: Context, i: { sessionId: string; holderProof: string; command: Command }): M<SessionView>
  updateSession(c: Context, i: { sessionId: string; selections?: Selections; providerInformation?: { begin: { route: string; fields: readonly string[] } } | { complete: { correlation: string; resultReference: string; providerReturn?: ProviderReturn } }; command: Command }): M<{ session: SessionView; handoff?: ActionDescriptor }>
  prepare(c: Context, i: { sessionId: string; command: Command }): M<SessionView>
  abandon(c: Context, i: { sessionId: string; reason: string; command: Command }): M<SessionView>
  confirm(c: Context, i: { sessionId: string; preparationId: string; digest: string; route: string; acknowledgements: readonly string[]; locale: string; command: Command }): M<ConfirmationEvidence>
  submit(c: Context, i: { sessionId: string; command: Command; procedureEvidence?: readonly Ref[] } & ({ confirmationId: string } | { preparationId: string; digest: string; route: string; acknowledgements: readonly string[]; locale: string })): M<AttemptView>
  getAttempt(c: Context, i: { attemptId: string }): Q<AttemptView>
  listAttempts(c: Context, i: PageRequest & { state?: AttemptState; seller?: string; channel?: string; source?: string; from?: Instant; to?: Instant; minimumAgeSeconds?: number; sort?: 'created'|'updated'|'recovery-age' }): Q<Page<AttemptView>>
  getHistory(c: Context, i: PageRequest & { attemptId: string; from?: Instant; to?: Instant }): Q<Page<HistoryEntry>>
  resumeAction(c: Context, i: { attemptId: string; actionId: string; returnReference?: string; providerReturn?: ProviderReturn; command: Command }): M<{ action?: ActionDescriptor; attempt: AttemptView }>
  reconcile(c: Context, i: { attemptId: string; operationId?: string; reason: string; command: Command }): M<{ attemptId: string; queued: readonly string[] }>
  requestCancel(c: Context, i: { attemptId: string; groupIds?: readonly string[]; reason: string; command: Command }): M<AttemptView>
  requestCompensation(c: Context, i: { attemptId: string; groupId: string; operationId: string; action: 'release'|'cancel'|'void'|'refund'; authority: Ref; reason: string; command: Command }): M<AttemptView>
  resolveResidual(c: Context, i: { attemptId: string; evidence: Ref; authority: Ref; reason: string; command: Command }): M<AttemptView>
  retryGroups(c: Context, i: { attemptId: string; groupIds: readonly string[]; command: Command }): M<SessionView>
  getSummary(c: Context, i: { from: Instant; to: Instant; channel?: string; seller?: string }): Q<Summary>
  getProfiles(c: Context, i: { channel: string; proposalType: string }): Q<readonly ProfileView[]>
  getSettings(c: Context, i: Record<string, never>): Q<SettingsView>
  getHealth(c: Context, i: Record<string, never>): Q<Readiness & { oldestDueSeconds?: number }>
  exportFacts(c: Context, i: { format: 'json'|'csv'; fields: readonly ExportField[]; from: Instant; to: Instant; command: Command }): M<ExportView>
  getExport(c: Context, i: { exportId: string; cursor?: string }): Q<ExportView>
  applyRightsDisposition(c: Context, i: { instruction: Ref; action: 'export'|'correct'|'restrict'|'erase'|'hold'|'release-hold'; subject: Ref; correction?: Record<string,string>; command: Command }): M<{ completed: number; partial: number; blocked: number; receipts: readonly Ref[] }>
  readReportSource(c: Context, i: PageRequest & { from: Instant; to: Instant; dimensions: readonly ('channel'|'profile'|'seller'|'status'|'currency')[] }): Q<Page<ReportFact>>
}
interface Summary { asOf: Instant; coverage: 'complete'|'partial'|'unknown'; counts: Record<'active'|'action-required'|'approval-pending'|'recovery-required'|'completed'|'expired', { count: number; denominator: number }>; oldestUnresolvedSeconds?: number }
interface ProfileView { id: string; revision: string; paymentModes: readonly PaymentMode[]; fulfilmentModes: readonly string[]; fields: readonly FieldDescriptor[]; routes: readonly Route[]; blockers: readonly Blocker[] }
interface SettingsView { revision: string; status: 'ready'|'incomplete'|'invalid'; values: Readonly<Record<string, unknown>> }
interface ExportView { exportId: string; state: 'pending'|'ready'|'failed'; asOf: Instant; scope: Scope; coverage: 'complete'|'partial'|'unknown'; redacted: readonly string[]; content?: string; cursor?: string }
interface ReportFact { kind: 'session'|'attempt'|'seller-group'; id: string; revision: number; dimensions: Record<string,string>; state: string; startedAt?: Instant; preparedAt?: Instant; submittedAt?: Instant; completedAt?: Instant; corrects?: number; asOf: Instant }
```

#### Digests and field names

Every `digest` is the lowercase hexadecimal SHA-256 (`sha256-v1`) of the RFC 8785 canonical JSON of its record without the `digest` field. The source computes a proposal digest; Checkout computes preparation and confirmation digests. A mismatch rejects `checkout.invalid-input` for a proposal and `checkout.terms-changed` for a preparation.

`FieldDescriptor.name`, the keys of `Selections.contact` and provider field names use one vocabulary: `delivery-recipient`, `delivery-address`, `billing-address`, `email`, `phone`, `country`, `address-line`, `postcode`, `city`, `region` and `contact`. A source may require further names prefixed with its owner identifier and a dot.

#### Operation keys and hand-offs

Every `operationKey` Checkout creates is 1–128 characters of `[A-Za-z0-9._:-]`. The `correlation` of a provider-information hand-off is the `actionId` of the returned `ActionDescriptor`. `handoff` is the provider-approved address; `method` and `fields` accompany it where the provider needs a form post. Hand-off values and `providerReturn` never enter events, logs or exports.

#### Source results

| Result from a port or policy | Checkout behaviour |
|---|---|
| Port `refused` or owner `rejected` | `checkout.source-rejected`, or the more specific code in the error table |
| Port `unavailable` before dispatch | `checkout.dependency-unavailable`; no effect |
| Port `unknown`, or no answer after dispatch | `checkout.outcome-unknown`; read back by the same operation key |
| Policy `denied` | `checkout.route-ineligible` for a route, otherwise `checkout.source-ineligible` |
| Policy `conditional` | Apply `limits` (`checkout.limit-exceeded`) and `requiredProcedures` (`checkout.procedure-required`) |
| Policy `unknown` | `checkout.policy-unavailable` |
| Policy `not-applicable` | Proceed under direct authority |

#### Exports

`fields` selects from the list below; an unknown field rejects `checkout.invalid-input`. One row is produced per line, repeating its attempt and seller-group values. A field the caller may not see is named in `redacted` and left empty. Unknown values are written as `unknown`, never as zero or blank.

```ts
type ExportField =
  | 'sessionId'|'attemptId'|'confirmationId'|'attemptState'|'acceptedAt'|'completedAt'|'channel'|'profileId'|'profileRevision'
  | 'groupId'|'seller'|'disposition'|'paymentStatus'|'currency'|'subtotal'|'discount'|'tax'|'mandatoryFees'|'groupTotal'
  | 'commitmentReference'|'paymentReference'
  | 'lineId'|'sourceLine'|'item'|'variant'|'description'|'quantity'|'unit'|'lineTotal'
```

`content` is UTF-8. CSV has one header row of the selected field names in the requested order. JSON is an array of objects with those names. References are written as `owner:type:id`.

Rules that every operation follows:

- A repeated key with the same canonical input returns the original result with `replayed: true`, after rechecking current access. The same key with different input rejects `checkout.idempotency-conflict`.
- `start` returns `holderProof` once. A replay does not return it; a caller that lost it starts again with a new key.
- Each confirmation produces at most one attempt. A second `submit` returns the original attempt, even with another key.
- `start` accepts `qualified` only from an authenticated service caller listed in the profile's `sourceAuthorities`, never from a browser. A `ref` is resolved and verified through `proposals`.
- Supplied amounts are used as given. Checkout checks arithmetic consistency and rejects `checkout.price-inconsistent`; it computes no price, tax, exchange or delivery rule. Currencies are never added together.
- The atomic form of `submit` confirms and accepts the submission in one local transaction, only for the exact displayed revision and digest with every required acknowledgement. Express purchase uses it and nothing else; it is not a second path.
- Missing mandatory facts, stale revisions, expired quotes or holds and unqualified evidence block the affected act.
- Claiming requires both the current guest proof and account authority in the same scope, and revokes the proof.
- `retryGroups` accepts only groups with a known failed result and creates a new session needing fresh confirmation.
- No operation marks a payment or order as paid or accepted by hand, and no bulk irreversible operation exists.
- Payload limit 256 KiB, text fields 1,024 characters, export pages 1,000 rows. CSV export neutralises formulae. There is no import of live purchase records.

### Worker operations

Trusted workload callers only; no HTTP route and no browser access.

```ts
interface CheckoutWorker {
  consumeSourceEvent(c: Context, i: { event: SourceEvent }): M<{ applied: boolean; reconcileRequired: boolean }>
  claimDueWork(c: Context, i: { batch: number }): M<readonly Claim[]>
  advanceAttempt(c: Context, i: { claim: Claim }): M<AttemptView>
  expireSessions(c: Context, i: { batch: number }): M<{ expired: number; nextDueAt?: Instant }>
  reconcileDue(c: Context, i: { batch: number }): M<{ read: number; unresolved: number; nextDueAt?: Instant }>
  disposeEligible(c: Context, i: { batch: number }): M<{ disposed: number; blocked: number }>
  publishOutbox(c: Context, i: { batch: number }): M<{ delivered: number; failed: number }>
  releaseClaim(c: Context, i: { claim: Claim }): M<{ released: boolean }>
}
interface Claim { claimId: string; attemptId: string; fence: number; leaseUntil: Instant }
interface SourceEvent {
  eventId: string; source: Ref; schemaVersion: number; aggregateRevision: number; occurredAt: Instant
  kind: 'proposal-changed'|'quote-changed'|'hold-changed'|'eligibility-changed'|'commitment-result'|'payment-result'|'admission-result'|'procedure-result'|'constraint-changed'
  operationKey?: string; correlationId: string; result?: OwnerOutcome; evidence: readonly Ref[]
}
```

A source event is accepted only after its origin, scope, schema and version are verified. Duplicates and stale events are ignored; a revision gap forces a read-back. An event grants no new authority to act. A browser return or callback is never proof of an outcome.

### HTTP

Paths are relative to `/api/checkout` and present only when composed with `http: true`.

| Operation | Method and path | Success |
|---|---|---|
| `start` | `POST /sessions` | 201 |
| `getSession` | `GET /sessions/:sessionId` | 200 |
| `listSessions` | `GET /sessions` | 200 |
| `claimSession` | `POST /sessions/:sessionId/claim` | 200 |
| `updateSession` | `PATCH /sessions/:sessionId` | 200 |
| `prepare` | `POST /sessions/:sessionId/prepare` | 200 |
| `abandon` | `POST /sessions/:sessionId/abandon` | 200 or 202 |
| `confirm` | `POST /sessions/:sessionId/confirm` | 201 |
| `submit` | `POST /sessions/:sessionId/submit` | 202 |
| `getAttempt` | `GET /attempts/:attemptId` | 200 |
| `listAttempts` | `GET /attempts` | 200 |
| `getHistory` | `GET /attempts/:attemptId/history` | 200 |
| `resumeAction` | `POST /attempts/:attemptId/actions/:actionId/resume` | 200 or 202 |
| `reconcile` | `POST /attempts/:attemptId/reconcile` | 202 |
| `requestCancel` | `POST /attempts/:attemptId/cancel` | 202 |
| `requestCompensation` | `POST /attempts/:attemptId/compensations` | 202 |
| `resolveResidual` | `POST /attempts/:attemptId/residual-resolution` | 200 |
| `retryGroups` | `POST /attempts/:attemptId/retry-groups` | 201 |
| `getSummary` | `GET /summary` | 200 |
| `getProfiles` | `GET /profiles` | 200 |
| `getSettings` | `GET /settings` | 200 |
| `getHealth` | `GET /health` | 200 |
| `exportFacts` | `POST /exports` | 201 or 202 |
| `getExport` | `GET /exports/:exportId` | 200 |
| `applyRightsDisposition` | `POST /rights/dispositions` | 200 or 202 |
| `readReportSource` | `GET /report-source` | 200 |

Path values are not repeated in the body. The request body is the remaining operation input; `GET` inputs are query parameters, with arrays as repeated parameters. A `holderProof` input is taken from the cookie or header, never the body. `command.key` travels in `Idempotency-Key` and `command.expectedRevision` in `If-Match` as a quoted integer. A successful body is the `QueryResult` or `CommandResult`. A guest proof travels in a `Secure`, `HttpOnly`, same-site cookie, or for a non-browser client in `Checkout-Holder`; never in a URL or log. State-changing cookie requests require CSRF protection.

Failures use RFC 9457 `application/problem+json` with `code`, `correlation`, `retry` and, where known, `outcome`: 400 malformed, 401 missing or invalid proof, 403 denied or 404 where existence must not be disclosed, 409 conflict, 410 expired where safe, 412 stale revision, 422 invalid business input, 429 limit, 503 unavailable before commitment. A 202 never proves that a source operation succeeded.

### Errors

Exported as `checkoutErrorCatalogue`, an Error Normalisation schema 1 catalogue with source `checkout`. The code and message key are `checkout.<suffix>`. Unknown owner codes map to `checkout.dependency-failure` or `checkout.outcome-unknown`. No raw exception or personal value is exposed, and a category never authorises retrying money movement.

| Suffixes | Category | Retry | Caller response |
|---|---|---|---|
| `invalid-input`, `invalid-selection`, `limit-exceeded` | `invalid` | no | Correct the request |
| `authentication-required`, `holder-invalid` | `unauthenticated` | no | Establish current proof |
| `access-denied`, `scope-invalid` | `forbidden` | no | Establish scope and authority |
| `assurance-required`, `representation-invalid` | `forbidden` | no | Step up or establish representation |
| `not-found` | `not_found` | no | Treat as absent |
| `session-expired`, `session-closed` | `conflict` | conditional | Refresh or start again |
| `stale-revision`, `idempotency-conflict`, `invalid-state` | `conflict` | conditional | Read the current record |
| `unsupported-profile`, `route-ineligible`, `source-ineligible` | `invalid` | no | Choose an available mode, route or offer |
| `quote-expired`, `terms-changed`, `price-inconsistent`, `hold-unavailable`, `disclosure-incomplete` | `conflict` | conditional | Prepare and confirm again |
| `authority-missing`, `procedure-required`, `procedure-invalid` | `forbidden` | no | Obtain the required evidence |
| `policy-unavailable` | `unavailable` | conditional | Restore policy authority |
| `payment-declined`, `customer-action-required` | `conflict` | conditional | Follow the qualified next action |
| `source-rejected`, `compensation-rejected`, `residual-unresolved` | `conflict` | conditional | Reconcile the outstanding obligation |
| `dependency-unavailable`, `dependency-incompatible`, `dependency-failure`, `time-unavailable`, `audit-unavailable` | `unavailable` | conditional | Recover the provider |
| `throttled`, `capacity-unavailable` | `throttled` | conditional | Back off and reuse the key |
| `outcome-unknown`, `recovery-required` | `unavailable` | unknown | Read the original; never retry money with a new key |
| `internal-error` | `internal` | unknown | Use the correlation reference |

### Events

Versioned events, written to the outbox in the same transaction as the change and delivered at least once: `checkout.session-started`, `checkout.prepared`, `checkout.confirmed`, `checkout.submitted`, `checkout.action-required`, `checkout.disposition-changed`, `checkout.recovery-required`, `checkout.cancellation-requested`, `checkout.compensation-requested`, `checkout.closed`, `checkout.session-expired`, `checkout.corrected`, `checkout.disposed`.

```ts
interface CheckoutEvent {
  eventId: string; type: `checkout.${string}`; schemaVersion: 1; scope: Scope
  aggregate: { type: 'session'|'attempt'; id: string; revision: number }
  disposition?: string; proposal?: Ref; basket?: Ref
  groups?: readonly { groupId: string; seller: Ref; disposition: string; lines: readonly { lineId: string; sourceLine: string }[]; references: readonly Ref[] }[]
  occurredAt: Instant; observedAt: Instant; correlationId: string; causationId?: string; completeness: 'complete'|'partial'
}
```

Consumers deduplicate by `eventId`, detect gaps by revision and read `getAttempt` before acting on an outcome. Events carry no personal details or payment data, and replay never repeats a purchase.

### Evidence and diagnostics

Log events, prefixed `checkout.`: `command-rejected` (warn), `dependency-unavailable` (warn), `source-inconsistent` (error), `operation-unknown` (warn), `reconciliation-failed` (error), `duplicate-suppressed` (info), `work-throttled` (warn), `audit-unavailable` (error), `outbox-delayed` (warn), `storage-failure` (error), `ready` and `stopped` (info), `unexpected-failure` (error). Fields: operation, trusted scope, safe code, correlation, attempt and owner references, time, duration and certainty.

Audit events, prefixed `checkout.`: `confirmation-recorded`, `submission-accepted`, `holder-claimed`, `access-denied`, `procedure-verified`, `disposition-recorded`, `cancellation-requested`, `compensation-requested`, `privileged-reconciliation`, `residual-exception`, `settings-effective-changed`, `evidence-accessed`, `exported`, `rights-disposition`. Each carries a stable source event identity and revision, actor, assurance, action, resource, scope, policy and source revisions, time, outcome, sensitivity, retention class and correlation. Where policy requires custody before an irreversible act, Checkout waits for the receipt or refuses. A later diagnostic or custody failure never rolls back a committed effect.

Signals: latency, throughput, outbox and queue lag, unresolved count and age, error, unknown and duplicate rates, capacity and evidence coverage.

### UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`. This is a required dependency for owned identifiers. The published target is sufficient for implementation and isolated substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

### Subscription consumption facet v1

Interfaces: `purchase-confirmation`, `checkout-result`. A bounded server-side projection for Subscription. `subscriptionCheckoutFacet(runtime)` from `@nuxt-layers/checkout/adapters` provides it; its method signatures differ from `CheckoutService` and remain unchanged. It adds no runtime dependency on Subscription, HTTP route or permission. It returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing or representation authority.

```ts
export namespace SubscriptionCheckoutFacetV1 {
export type Instant = string
export type Decimal = string
export type Scope = {installationId:string;authorityDomain:'installation'|'application'} & (
 {scopeKind:'installation-system';tenantId?:never;ownerGroupId?:never} |
 {scopeKind:'tenant';tenantId:string;ownerGroupId?:never} |
 {scopeKind:'group'|'personal-tenant';tenantId:string;ownerGroupId:string} |
 {scopeKind:'personal-installation';tenantId?:never;ownerGroupId:string})
export interface Ref {owner:string;type:string;id:string;scope:Scope;revision?:string}
export interface Context {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:string;deadline:Instant}
export type Result<T> = {status:'verified';value:T;revision:string;observedAt:Instant;validUntil:Instant} | {status:'refused'|'unknown'|'unavailable';code:string}
export type CommandResult<T> = {status:'committed';value:T;receipt:Ref;revision:string} | {status:'pending'|'unknown';operation:Ref;code:string} | {status:'rejected';code:string}
export interface Confirmation { session:Ref; confirmation:Ref; buyer:Ref; seller:Ref; termsDigest:string; confirmedAt:Instant; lines:readonly {lineId:string;item:Ref;quote:Ref;quantity:Decimal;unit:string}[] }
export interface Session { session:Ref; confirmation:Confirmation|null; attempt:Ref|null; state:'unconfirmed'|'confirmed'|'expired'|'unknown' }
export interface Attempt { attempt:Ref; session:Ref; confirmation:Ref; lines:readonly {lineId:string;state:'accepted'|'rejected'|'pending'|'unknown';order:Ref|null;receipt:Ref|null}[] }
export interface Service { getSession(ctx:Context,input:{session:Ref}):Promise<Result<Session>>; getAttempt(ctx:Context,input:{attempt:Ref}):Promise<Result<Attempt>> }
}
```

Times are UTC instants; decimal values are exact decimal strings with explicit currency or unit. Verify input authority, scope, reference type, current revision, permitted purpose and deadline at execution, not caller assertion. A verified result is only valid for its exact subject, authority, purpose, action, revision and validity interval; expiration, changed authority or conflicting evidence requires requalification. A verified negative is not unavailable. Use owner error codes normalised without revealing inaccessible existence; refused means no authorised effect, unavailable means no verified result, unknown means insufficient evidence. A command commitment confirms only the named owner operation, not any later external effect. Identical authorised key and canonical input return the original durable result; conflicting reuse is refused; pending/unknown must be reconciled by original identity before any new dispatch. Cancellation or timeout does not imply rollback. The owner applies its conceptual limits and permission vocabulary; no cross-tenant access, privileged browser caller or private data bypass.

Requires `checkout.session:read` or `checkout.attempt:read` respectively. Read-only evidence; never start a checkout or repeat a purchase during Subscription enrolment. Match exact confirmation digest and accepted line; an accepted attempt is not automatically an accepted order, payment or provision. Pending or unknown results are reconciled through Checkout's own original attempt.

The adapter projects native records as follows. `termsDigest` is the confirmation digest. A facet confirmation covers one seller; for a session with several seller groups, `getSession` returns state `unknown` with `confirmation: null`. A line's `quote` is its group's quote, or the proposal reference where a zero-price proposal has none. `order` is the group's commitment when Order owns it, otherwise `null`; `receipt` is Checkout's evidence receipt for the line's recorded result, otherwise `null`. `validUntil` of a verified result is the context deadline.

| Native | Facet |
|---|---|
| Session `open`, `prepared`, `awaiting-confirmation`, `abandoned` | `unconfirmed`, `confirmation: null` |
| Session `confirmed`, `submitted` | `confirmed` |
| Session `expired` | `expired`, `confirmation: null` |
| Group `completed` | Line `accepted` |
| Group `rejected` or `cancelled` | Line `rejected` |
| Group `pending` or `action-required` | Line `pending` |
| Group `unknown` | Line `unknown` |

## 5. Permissions

Exported as `checkoutPermissionDeclarations` for Authorisation, in its `resource:action` form. Each corresponds one-to-one to a design permission `checkout.<resource>.<action>`. Checkout grants no permission and defines no role.

| Permission | Operations | Guest holder | Note |
|---|---|---|---|
| `checkout.session:create` | `start`, `getProfiles` | Yes | Permitted offer and channel only |
| `checkout.session:read` | `getSession` | Own session | |
| `checkout.session:edit` | `updateSession`, `prepare` | Own session | |
| `checkout.session:cancel` | `abandon` | Own session | |
| `checkout.session:claim` | `claimSession` | No | Signed-in account plus guest proof |
| `checkout.session:list` | `listSessions` | No | |
| `checkout.purchase:confirm` | `confirm` | Own session | |
| `checkout.purchase:submit` | `submit`, `retryGroups` | Own session or attempt | |
| `checkout.attempt:read` | `getAttempt` | Own attempt | |
| `checkout.attempt:action` | `resumeAction` | Own attempt | |
| `checkout.attempt:cancel` | `requestCancel` | Own attempt | |
| `checkout.attempt:list` | `listAttempts`, `getSummary` | No | Seller operators see only their seller groups |
| `checkout.attempt:reconcile` | `reconcile` | No | |
| `checkout.attempt:compensate` | `requestCompensation` | No | Elevated |
| `checkout.attempt:resolve` | `resolveResidual` | No | Elevated |
| `checkout.evidence:read` | `getHistory` | No | |
| `checkout.settings:read` | `getSettings` | No | |
| `checkout.settings:manage` | Changes through Configuration | No | Elevated |
| `checkout.operations:read` | `getHealth` | No | |
| `checkout.export:read` | `exportFacts`, `getExport` | No | Sensitive export is elevated |
| `checkout.report:read` | `readReportSource` | No | |
| `checkout.privacy:manage` | `applyRightsDisposition` | No | Verified instruction required |
| `checkout.worker:execute` | Worker operations | No | Workload only, fenced scope |

Elevated acts need phishing-resistant authentication within five minutes, or an approved stronger workload authority. Every server path, including workers and exports, checks current standing and a decision for the exact scope, action and resource `{ owner: 'checkout', type: 'session'|'attempt'|'export', id }`. A missing, stale or revoked decision refuses. Infrastructure access grants no purchase access. Tenant or group hierarchy grants nothing implicitly. A service caller needs delegated purchase authority and attributable confirmation, not a token alone.

## 6. Screens

Optional. All routes are host-remappable. Screens use the same service operations, permissions and revision checks as any caller.

| Route | Audience | Content and actions |
|---|---|---|
| `/checkout/:session` | Customer | Seller-grouped items, totals per currency, contact and fulfilment only as required, expiry, errors, edit and return |
| `/checkout/:session/payment` | Customer | Eligible routes; skipped when not required; no raw card data |
| Review (same or separate page) | Customer | Seller identity, material terms, complete amount, explicit payment obligation, correction and confirmation |
| Processing and action | Customer | Pending status, safe provider hand-off, resume or leave safely |
| `/checkout/:session/result` | Customer | Per-seller accepted, rejected, pending and unknown outcomes, payment status, source links, recovery |
| `/checkout/admin` | Operator | Scoped counts with as-of and denominators, exception queue |
| `/checkout/admin/attempts` | Operator | Filtered, paginated attempts with stale and unknown indicators |
| `/checkout/admin/attempts/:id` | Operator | Confirmation revision, grouped outcomes, operation timeline, authorised reconcile, cancel and compensate with reason |
| Settings summary | Operator | Read-only profiles, effective settings and dependency availability |

The operator entry is **Capabilities → Checkout** in the host's own navigation. No global customer menu, shop or basket is required.

| Component | Props | Emits |
|---|---|---|
| `CheckoutExpressPurchase` | `sessionId: string`, `returnTarget?: string` | `submitted({ attemptId })`, `standard({ sessionId })`, `failed(CheckoutError)` |
| `CheckoutJourney` | `sessionId: string`, `returnTarget?: string` | `confirmed({ confirmationId })`, `submitted({ attemptId })`, `abandoned({ sessionId })`, `failed(CheckoutError)` |
| `CheckoutResult` | `attemptId: string` | `navigate({ reference: Ref })`, `retry({ sessionId })` |
| `CheckoutOperatorDashboard` | none | `open({ attemptId? })` |
| `CheckoutAttemptList` | `filter?: { state?: AttemptState; seller?: string; channel?: string; source?: string }` | `open({ attemptId })` |
| `CheckoutAttemptDetail` | `attemptId: string` | `closed()` |

`useCheckout()` returns the HTTP-backed `CheckoutService` methods without the `Context` argument.

Interaction guarantees:

- Show seller, items, quantity, full payable amount and currency, delivery or collection and material obligations beside the commitment control. A "Buy now" that opens review is navigation, not commitment.
- One deliberate action commits when all facts and acknowledgements are already shown and no challenge is required. Nothing submits on page load, selection or provider return.
- The commitment label states the obligation: order with obligation to pay, free confirmation or agreed credit terms.
- Ask only for missing information; guest purchase is offered wherever the profile permits; no compulsory account, preselected extra, marketing consent or forced address service.
- A changed total or term requires fresh confirmation. Unknown and pending outcomes are never shown as success.
- Meet WCAG 2.2 level AA, including keyboard use, visible focus, error summaries, announced status, 320 CSS pixel reflow, 200% zoom, right-to-left text, reduced motion, and light, dark and high-contrast themes; preferred targets are 44 by 44 CSS pixels.
- Use shared UI components and Theme Manager tokens; no fixed brand palette.

### Help and messages

The package contributes `help/` and `i18n/` with an `en-GB` catalogue. Help context identifiers, prefixed `checkout.`: `start`, `review`, `delivery`, `price`, `confirmation`, `payment`, `challenge`, `result`, `guest-recovery`, `cancellation`, `partial-outcome`, `operator-queue`, `reconcile`, `compensation`, `residual-resolution`, `settings`, `privacy`, `integration`, `express`, `provider-details`.

Message keys are `checkout.<group>.<suffix>` with groups `screen`, `field`, `action`, `state`, `notice` and `help`, plus error keys equal to the error codes. Parameters are allow-listed and typed: `{amount}` is formatted money, `{termsReference}` an authorised display label, `{time}` a formatted qualified instant, `{field}` and `{status}` translated labels, `{method}` a localised payment-method label, `{number}` and `{count}` non-negative integers. No untrusted text is interpolated. Every key resolves in `en-GB`; other locales give equivalent wording or use the fallback. Authoritative terms keep their own text, revision and locale; when the required language is unavailable, confirmation is refused.

#### Initial catalogue

**Screens** (`checkout.screen.<suffix>`)

| Suffix | en-GB text |
|---|---|
| `start` | Start checkout |
| `review` | Review your purchase |
| `delivery` | Delivery and collection |
| `payment` | Payment |
| `confirmation` | Confirm purchase |
| `processing` | Processing your purchase |
| `result` | Purchase result |
| `recovery` | Resume checkout |
| `admin` | Checkout overview |
| `attempts` | Purchase attempts |
| `detail` | Attempt details |
| `settings` | Checkout settings |
| `history` | Activity history |
| `exports` | Exports |

**Fields** (`checkout.field.<suffix>`)

| Suffix | en-GB text |
|---|---|
| `seller` | Seller |
| `merchant` | Merchant |
| `buyer` | Buyer |
| `payer` | Payer |
| `recipient` | Recipient |
| `item` | Item |
| `variant` | Option |
| `quantity` | Quantity |
| `unit` | Unit |
| `contact` | Contact details |
| `delivery-address` | Delivery address |
| `delivery-option` | Delivery option |
| `collection-option` | Collection option |
| `subtotal` | Subtotal |
| `discount` | Discount |
| `tax` | Tax |
| `mandatory-fees` | Mandatory fees |
| `total` | Total payable |
| `currency` | Currency |
| `terms` | Terms and conditions |
| `expiry` | Valid until |
| `payment-method` | Payment method |
| `payment-mode` | Payment arrangement |
| `recurring-obligation` | Recurring payment obligation |
| `cancellation-conditions` | Cancellation conditions |
| `acknowledgement` | Acknowledgement |
| `scope` | Scope |
| `tenant` | Tenant |
| `group` | Group |
| `channel` | Channel |
| `profile` | Purchase profile |
| `state` | Status |
| `source` | Source reference |
| `revision` | Revision |
| `created` | Created |
| `updated` | Updated |
| `period` | Period |
| `age` | Age |
| `observed` | Last verified |
| `coverage` | Coverage |
| `denominator` | Denominator |
| `correlation` | Correlation reference |
| `operation` | Operation |
| `reason` | Reason |
| `outstanding` | Outstanding obligations |
| `receipt` | Receipt |
| `dependency` | Dependency |
| `limit` | Limit |
| `format` | Format |
| `fields` | Fields |
| `sort` | Sort |
| `search` | Search |
| `delivery-recipient` | Delivery recipient |
| `billing-address` | Billing address |
| `email` | Email address |
| `phone` | Telephone number |
| `country` | Country or territory |
| `address-line` | Address line |
| `postcode` | Postcode or postal code |
| `city` | Town or city |
| `region` | Region |
| `payment-reference` | Payment method |

**Actions** (`checkout.action.<suffix>`)

| Suffix | en-GB text |
|---|---|
| `start` | Start checkout |
| `resume` | Resume checkout |
| `claim` | Link checkout to my account |
| `edit` | Edit details |
| `prepare` | Refresh purchase details |
| `back` | Back |
| `continue` | Continue |
| `abandon` | Leave checkout |
| `confirm` | Confirm purchase |
| `submit-paid` | Order with obligation to pay |
| `submit-free` | Confirm free purchase |
| `submit-credit` | Confirm purchase on agreed credit terms |
| `select-payment` | Choose payment method |
| `resume-action` | Continue payment or required action |
| `cancel-request` | Request cancellation |
| `reconcile` | Check source status |
| `compensate` | Request compensation |
| `resolve` | Record residual resolution |
| `retry-groups` | Retry unsuccessful purchases |
| `refresh` | Refresh status |
| `view-source` | View source record |
| `history` | View history |
| `settings` | View settings |
| `export` | Export permitted facts |
| `download` | Download export |
| `apply-rights` | Apply authorised rights instruction |
| `filter` | Apply filters |
| `clear` | Clear filters |
| `next` | Next page |
| `previous` | Previous page |
| `close` | Close |
| `confirm-action` | Confirm request |
| `buy-now` | Buy now |
| `express-checkout` | Express checkout |
| `standard-checkout` | Continue with standard checkout |
| `pay-with-method` | Pay with {method} |
| `change-delivery` | Change delivery details |
| `change-payment` | Change payment method |
| `continue-guest` | Continue as a guest |
| `enter-address-manually` | Enter address manually |
| `use-delivery-address` | Use delivery address |
| `choose-saved-details` | Use saved details |
| `change-contact` | Change contact details |

**States** (`checkout.state.<suffix>`)

| Suffix | en-GB text |
|---|---|
| `open` | Open |
| `prepared` | Prepared |
| `awaiting-confirmation` | Awaiting confirmation |
| `confirmed` | Confirmed |
| `submitted` | Submitted |
| `abandoned` | Abandoned |
| `expired` | Expired |
| `processing` | Processing |
| `customer-action-required` | Action required |
| `approval-pending` | Awaiting approval |
| `recovery-required` | Recovery required |
| `completed` | Completed |
| `partially-completed` | Partially completed |
| `rejected` | Rejected |
| `cancelled` | Cancelled |
| `intended` | Not yet dispatched |
| `dispatched` | Dispatched |
| `pending` | Pending |
| `unknown` | Outcome not yet verified |
| `succeeded` | Succeeded |
| `requested` | Requested |
| `withdrawn` | Withdrawn |
| `authorised` | Payment authorised |
| `deferred` | Payment deferred |
| `captured` | Payment captured |
| `settled` | Payment settled |
| `refunded` | Payment refunded |
| `voided` | Authorisation voided |
| `declined` | Payment declined |
| `credit` | Approved credit |
| `free` | No payment required |
| `not-applicable` | Not applicable |
| `missing` | Not available |
| `stale` | May be out of date |
| `ready` | Ready |
| `degraded` | Degraded |
| `unavailable` | Unavailable |
| `loading` | Loading |
| `empty` | No matching records |
| `denied` | Access denied |

**Notices** (`checkout.notice.<suffix>`)

| Suffix | en-GB text |
|---|---|
| `review` | Check the details before confirming. |
| `obligation` | By placing this order you agree to pay {amount}. |
| `recurring` | This purchase includes recurring obligations: {termsReference}. |
| `partial` | Purchases from different sellers may complete separately. |
| `expiry` | Your current offer expires at {time}. |
| `changed` | Purchase details have changed. Review and confirm again. |
| `challenge` | Complete the required action with the payment provider. |
| `return` | We are checking the outcome with the responsible provider. |
| `pending` | Your request has been received. Its outcome is not yet confirmed. |
| `unknown` | Do not make another payment while we verify this purchase. |
| `cancel` | Cancellation is a request until the responsible owner confirms it. |
| `compensation` | This request may have financial consequences. Review the details before continuing. |
| `retry` | Only unsuccessful purchases will be prepared again. |
| `no-results` | No records match your permitted filters. |
| `loading` | Loading checkout information. |
| `unavailable` | Some information is temporarily unavailable. |
| `stale` | Last verified at {time}. |
| `success` | Your request has completed. |
| `error-summary` | Correct the highlighted fields. |
| `field-required` | Enter {field}. |
| `field-invalid` | Check {field}. |
| `field-limit` | {field} exceeds the permitted limit. |
| `confirmation-required` | Confirm that you have reviewed the purchase. |
| `focus-review` | Purchase details are ready for review. |
| `status-changed` | Purchase status: {status}. |
| `page` | Page {number}. |
| `results` | {count} matching records. |
| `export-ready` | Your export is ready. |
| `no-raw-card` | Enter payment details only with the authorised payment provider. |
| `express-ready` | Review the details below to complete your purchase |
| `provider-details` | Use available details from your payment provider |
| `missing-details` | We need the following details to complete your purchase |
| `review-changed-total` | Your total has changed. Review it before confirming |
| `provider-unavailable` | This payment option is unavailable. Choose another eligible method |
| `guest-available` | You can purchase without creating an account |
| `saved-details` | Check that your saved details are correct |
| `delivery-not-required` | No delivery address is required |
| `leave-safely` | You can leave this page and check the status later |
| `not-confirmed` | Your purchase has not yet been confirmed |

**Help titles** (`checkout.help.<suffix>`)

| Suffix | en-GB text |
|---|---|
| `start` | Starting a purchase |
| `review` | Reviewing your purchase |
| `delivery` | Delivery and collection |
| `price` | Prices and charges |
| `confirmation` | Confirming your purchase |
| `payment` | Payment options |
| `challenge` | Payment verification |
| `result` | Understanding purchase results |
| `guest-recovery` | Resuming a guest checkout |
| `cancellation` | Cancellation requests |
| `partial-outcome` | Separate seller outcomes |
| `operator-queue` | Managing checkout exceptions |
| `reconcile` | Verifying source outcomes |
| `compensation` | Compensation requests |
| `residual-resolution` | Outstanding obligations |
| `settings` | Checkout configuration |
| `privacy` | Privacy and retention |
| `integration` | Integrating Checkout |
| `express` | Express and one-click purchases |
| `provider-details` | Using payment-provider information |

**Errors** (`checkout.<suffix>`)

| Suffix | en-GB text |
|---|---|
| `invalid-input` | Check the information supplied. |
| `invalid-selection` | Choose an available option. |
| `limit-exceeded` | The request exceeds the permitted limit. |
| `authentication-required` | Sign in or verify your checkout access. |
| `access-denied` | You cannot perform this action. |
| `scope-invalid` | The selected context is unavailable. |
| `holder-invalid` | Verify your checkout access again. |
| `assurance-required` | Verify your identity again before continuing. |
| `representation-invalid` | Your authority to act for this buyer has not been established. |
| `not-found` | The requested information is unavailable. |
| `session-expired` | This checkout has expired. Refresh the purchase details. |
| `session-closed` | This checkout is closed. |
| `stale-revision` | The purchase has changed. Refresh and review it. |
| `idempotency-conflict` | This request conflicts with a previous request. |
| `invalid-state` | This action is not available at the current stage. |
| `unsupported-profile` | This type of purchase is unavailable. |
| `route-ineligible` | Choose an eligible payment or purchase option. |
| `source-ineligible` | The offer is no longer eligible. |
| `quote-expired` | The price has expired. Refresh and review it. |
| `terms-changed` | The terms have changed. Review and confirm again. |
| `price-inconsistent` | The total cannot be verified. Refresh the purchase. |
| `hold-unavailable` | The requested availability could not be confirmed. |
| `disclosure-incomplete` | Required purchase information is unavailable. |
| `authority-missing` | The required authority has not been established. |
| `policy-unavailable` | The applicable purchase conditions cannot be verified. |
| `procedure-required` | Complete the required procedure before continuing. |
| `procedure-invalid` | The supplied procedure evidence is not valid for this purchase. |
| `payment-declined` | The payment provider has declined the payment. |
| `customer-action-required` | Complete the required action to continue. |
| `source-rejected` | The responsible owner has rejected this request. |
| `compensation-rejected` | The compensation request was rejected. |
| `residual-unresolved` | An outstanding obligation still requires resolution. |
| `dependency-unavailable` | A required service is unavailable. |
| `dependency-incompatible` | A required service cannot support this operation. |
| `dependency-failure` | A required service could not complete the request. |
| `time-unavailable` | The purchase validity cannot currently be verified. |
| `audit-unavailable` | Required accountability evidence cannot currently be recorded. |
| `throttled` | Too many requests. Try again when permitted. |
| `capacity-unavailable` | Checkout is currently busy. Try again when permitted. |
| `outcome-unknown` | The outcome is not yet verified. Check the existing purchase before retrying. |
| `recovery-required` | This purchase requires reconciliation. |
| `internal-error` | Checkout could not complete the request. Use the existing reference to check its status. |

## 7. Headless surface

Everything above except §6 works without Nuxt, HTTP or a user interface. A consumer can start, prepare, confirm, submit, read, cancel, reconcile and export through `CheckoutService`, consume events, and run work through `tasks` or `CheckoutWorker`. Headless callers meet the same confirmation, disclosure, procedure and permission rules: the caller presents the preparation and returns the buyer's own attributable confirmation.

```ts
const c = await checkout.contextFor(caller)
const started = await checkout.service.start(c, { proposal: { qualified }, profile, channel: 'api', command: { key: startKey } })
// prepare, present PreparationView to the buyer, then:
await checkout.service.submit(c, { sessionId, preparationId, digest, route, acknowledgements, locale: 'en-GB', command: { key: submitKey, expectedRevision } })
```

The example illustrates the target; no package exists.

## 8. You will hit this

| Symptom | Cause and response |
|---|---|
| `checkout.unsupported-profile` | No enabled profile; set `checkout.profiles` and `checkout.enabled` |
| `checkout.disclosure-incomplete` | A source did not supply a mandatory term or charge; fix the source |
| `checkout.stale-revision` or `checkout.terms-changed` | Prepare again and obtain fresh confirmation |
| Attempt stays `recovery-required` | A source outcome is unknown; `reconcile`; never start a second payment |
| Live submission refused | `checkout.submitted-retention-rule` or a required policy is missing |
| `start` with `qualified` refused | The caller is not a trusted source authority for the profile |
| Events never arrive | No `events` binding, or `tasks` are not being run |
| Guest cannot resume | The proof expired or was claimed; sign in or use the recovery route |
| A consuming domain waits for Checkout while Checkout waits for it | The domain must send its result through `consumeSourceEvent`; Checkout never calls it |

## 9. Inter-artefact relationships

| Provider → consumer | Purpose and exchange | Authority | Failure behaviour |
|---|---|---|---|
| Shopping Basket → Checkout | Optional conversion lookup | Checkout owns the answer and calls nothing back | Basket keeps the preparation protected |
| Initiating domain or Basket → Checkout | Qualified proposal (data or verified reference) and source events | Source owns offer, eligibility, admission | Invalid or changed proposal invalidates preparation |
| Checkout → initiating domains and Basket | Events and `getAttempt`: per-line outcome and references | Checkout owns attempt disposition; consumer owns agreement, admission, entitlement and basket conversion | Consumer treats unknown as unresolved |
| Pricing → Checkout | Firm quote, promotion hold | Pricing | Priced confirmation blocked |
| Inventory, Booking → Checkout | Reserve, confirm, release, read | Capacity owner | Capacity profile unavailable; reconcile unknown |
| Order or commitment owner → Checkout | Submit, read, request cancellation | Commitment owner accepts or rejects | Attempt pending or recovery required |
| Order, Billing → Checkout | Collection authority | Grant owner | No collection |
| Payment Gateway → Checkout | Routes, payment operations, actions, read-back | Gateway and provider, including strong authentication | Never retried with a new key when unknown |
| Product, Marketplace, Party, Verification → Checkout | Eligibility, representation, claims | Each owner | Affected mode blocked |
| Policy, Workflow → Checkout | Evaluation, procedure outcome | Policy decides requirement; Workflow owns procedure | Act blocked |
| Legal Compliance, Privacy → Checkout | Disclosures, retention, holds, rights | Each owner | Affected act or disposal blocked |
| Logistics → Checkout | Fulfilment options | Logistics; no dispatch authority given | Option unavailable |
| IAM Integration → Checkout | Caller, access decision | IAM | Fail closed |
| Checkout → Audit, Logging, Observability, Notifications | Evidence, diagnostics, signals, notice intent | Receiver owns custody and delivery | Gated acts wait for Audit; others degrade |
| Checkout → Reporting | `readReportSource` and events | Checkout owns facts; Reporting owns measures | Native counts remain |
| Message Queue, Scheduler, Temporal Gateway ↔ Checkout | Event custody, due work, optional execution | No domain authority | Outbox and native execution |

No dependency cycle exists at runtime: every domain that consumes Checkout is reached only through data it sends and outcomes it reads.

## 10. Provider and consumer reconciliation

State of published target contracts. No provider or Checkout implementation exists.

| Port or exchange | Published provider mapping | State |
|---|---|---|
| `uuid` | `generateUuid` | Satisfiable |
| `clock` | `ClockPort.now()` plus host time-assurance evidence | Satisfiable |
| `cryptography` | `generateDigest`, `verifyDigest` (`sha256-v1`); proof bytes from the platform secure random source | Satisfiable |
| Errors | `normaliseError` with `checkoutErrorCatalogue` | Satisfiable |
| `configuration` | Setting declarations and `resolveScopeEffective` | Satisfiable |
| `audit` | `submit`, `submitBatch`, `reconcileReceipt` | Satisfiable; Checkout registers its definitions |
| `iam` | IAM Integration scoped caller and access decision | Satisfiable once that projection is accepted |
| `policy` | `registerDefinitions`, `evaluatePolicy`; `resolved` outcomes mapped to `PolicyEvaluation`, `no_applicable_policy` to `not-applicable`, other statuses to `unknown` | Satisfiable through an adapter |
| `procedures` | Workflow `getOutcome` | Satisfiable through a source binding |
| `reservations` (stock) | Inventory `reserve` (`partial: false`), `getReservation`, `releaseReservation` | Satisfiable |
| `reservations` (bookings) | Booking `requestHold`, `confirmReservation`, `getReservation`, `cancelReservation` | Satisfiable |
| `events` | Message Queue source claim and custody receipt | Satisfiable |
| `payments` | Payment Gateway `listPaymentOptions`, `requestPayment`, `capture`, `void`, `cancel`, `refund`, `beginCustomerAction`, `completeCustomerReturn`, `getPayment` and events | Satisfiable through `paymentGatewayPayments` |
| `payments.information` | Payment Gateway `beginInformationHandoff`, `completeInformationHandoff`, `getInformationResult` | Satisfiable where the adapter and `payment-gateway.informationHandoffEnabled` support it |
| `fulfilment` (delivery) | Logistics `checkoutFulfilment(runtime)` from its `/adapters` | Satisfiable; collection and appointment options come from the service owner |
| Basket conversion lookup | Shopping Basket `CheckoutLookupPort` | Provided by `basketCheckoutLookup` |
| `diagnostics`, `notices` | Logging `submit`; Notifications `submitNotice` | Satisfiable |
| Subscription consumption | `subscriptionCheckoutFacet` | Provided |

| Outstanding | Needed from the provider |
|---|---|
| `commitments` | Order publishes only read facets: submission of a confirmed purchase, read-back and cancellation request |
| `collection` | A published collection-authority grant from Order or Billing, and its mapping to Payment Gateway's `SourceAuthorityPort` |
| `quotes` | Pricing v1 target binding below; accepted implementation remains required |
| `eligibility` | Marketplace and Verification functional interfaces; Party representation beyond its bounded facets. Items use Product `validateSelection` (compatibility 1): `eligible` is `usable`, evidence is `pinned` and `validUntil` is carried over |
| `constraints` | Legal Compliance and Privacy publish facets for other consumers; none yet supplies Checkout's disclosures, acknowledgements and retention rule |
| Initiating domains | Enrolment, Membership and Course proposal and result mappings. Events is neither a proposal source nor a commitment owner: the owner of a ticket or place offer builds the proposal |

An outstanding item does not change Checkout's port: a substitute satisfies it now, and the provider or an adapter must meet it later without new Checkout behaviour.

### Payment Gateway adapter (target)

```ts
function paymentGatewayPayments<C>(gateway: import('@nuxt-layers/payment-gateway/server').PaymentGateway<C>, options: {
  context(call: PortCall): Promise<C>          // host maps the verified caller, including the payer session
  market?: string
  expressMethods?: readonly string[]           // method kinds the host qualifies for express purchase
}): PaymentPort
function paymentGatewaySourceEvent(event: import('@nuxt-layers/payment-gateway/contracts').PaymentEvent): SourceEvent   // kind 'payment-result'
```

| Checkout | Payment Gateway |
|---|---|
| `routes` | `listPaymentOptions` with the session as `source`. One route per connection, method and capture mode: `automatic` is `immediate`, `manual` is `authorise-capture-later`; `label` is the method kind; `information` is true where categories are listed |
| `initiate` | `requestPayment` with `authority` the collection grant reference, `idempotencyKey` the `operationKey`, the route's connection, method and capture mode |
| `capture`, `refund` | `capture`, `refund` with the grant or compensation `authority` and the revision just read |
| `void` | `void` for a verified authorisation, `cancel` before or during dispatch; `reason` is required |
| `beginAction`, `completeReturn` | `beginCustomerAction`, `completeCustomerReturn`, in the payer's session. `returnTarget` names a `payment-gateway.returnOrigins` entry. Without `providerReturn`, the adapter reads the payment |
| `information.begin`, `information.read` | `beginInformationHandoff` with `idempotencyKey` the `correlation`; `completeInformationHandoff` where `providerReturn` is given, then `getInformationResult`. `delivery-recipient` and `delivery-address` map to `shipping-address`, `billing-address` to `billing-address`, `email`, `phone` and `contact` to `contact` |
| `read` | `getPayment`. Where no payment identity was received the result is `unknown`; Checkout may then repeat the identical `initiate` with the same key, which Gateway answers with the original command |

The host binds Gateway's `SourceAuthorityPort` to the owner of the collection grant. Checkout only passes the reference: it confers no collection authority. The service identity needs `payment-gateway:initiate`, `view`, `capture`, `reverse` and `refund`; action and information operations use the payer's own session. Money converts exactly between decimal and minor units; a scope without tenant and group is refused.

A command maps its result: `accepted` or `pending` to `pending`, `action_required` to `action-required`, `confirmed` to `succeeded`, `rejected` or `cancelled` to `rejected`, `unknown` to `unknown`. A read maps the payment:

| Payment state | Outcome | `paymentStatus` |
|---|---|---|
| `requested`, `dispatch_pending` | `pending` | `unknown` |
| `action_required` | `action-required` | `unknown` |
| `authorised`; `partially_captured` with an open remainder | `succeeded` | `authorised` |
| `captured`, `partially_refunded` | `succeeded` | `captured` |
| `refunded` | `succeeded` | `refunded` |
| `voided`, `cancelled`, `expired` | `rejected` | `voided` |
| `declined` | `rejected` | `declined` |
| `partially_captured` with a closed remainder, `reversed`, `unknown`, open dispute, inconsistent or uncertain | `unknown` | `unknown` |

### Shopping Basket lookup (target)

```ts
function basketCheckoutLookup(runtime: CheckoutRuntime): import('@nuxt-layers/shopping-basket').CheckoutLookupPort
```

It reads under Shopping Basket's registered workload identity, only for the preparation named, and never calls Basket. A proposal from a preparation carries `basketIntent`.

| Checkout record | `status` answer |
|---|---|
| Session not yet submitted, including an expired one | `attached`: `{ sessionId }`, the session revision and each pinned line mapped to its Checkout line |
| Attempt with any group pending, action required or unknown | `attached` with `attemptId` |
| Attempt with every group final | `settled`: `sourceOwner: 'checkout'`, `sourceResultId` the attempt; `completed` is `accepted` with the line quantity, `rejected` and `cancelled` keep their names. `terminalWithoutCommitment` is true only where no commitment reference exists |
| Session abandoned unsubmitted, or none for the preparation | `confirmed-absent`. Checkout first records the preparation as closed, and a later `start` for it rejects `checkout.source-ineligible` |
| Anything it cannot establish | `unknown` |

A line removed before submission is reported `rejected` with `terminalWithoutCommitment: true` in the settled receipt.

## 11. Lifecycle, transactions and recovery

Each owned transition, command receipt, history entry, evidence intent and outbox event commits atomically in Checkout's PostgreSQL schema. No transaction spans another owner. Checkout persists an operation intent before dispatch and reuses its key on every retry. Workers hold fenced, expiring claims; a stale fence cannot commit. On timeout, cancellation, decline or restart, Checkout reads the original operation back and retries only where the owner establishes duplicate safety. Compensation is a new, separately authorised owner operation, not a rollback. Cancelling before submission releases holds through their owners.

`initialise` validates the runtime role, schema version, settings and providers and reconciles durable intents before admitting affected acts. After a restore, operations pending or recently dispatched are reconciled before dispatch resumes. Unsubmitted records are removed after the configured period once holds are released; submitted evidence follows the qualified retention rule. Unresolved obligations, lawful holds and replay guards are never erased. No authoritative eligibility, access, quote, confirmation or outcome is cached for decisions.

At reference load (100,000 attempts across 20 tenants, 100 active holders, 8 workers, 20 reads and 10 commands each second) local reads are at or below 250 ms and durable acceptance at or below 500 ms at the 95th percentile, excluding owner latency. Overload refuses before unsafe commitment and reserves capacity for recovery.

## 12. Compatibility

Contract identifier `1`. Changes within it are additive: new optional inputs, fields, events, error suffixes and profile options. Consumers must ignore unknown fields and treat an unknown state as unresolved. Removing or changing a type, operation, path, permission, setting, event or error, or making an optional input required, needs a new identifier, a migration path and consumer acceptance. The UUID binding and `SubscriptionCheckoutFacetV1` above are carried forward unchanged. Deprecations are announced here and kept for at least one released version. Incompatible workers are fenced during upgrade; a downgrade never discards a known effect.

## 13. Substitutes

```ts
import { createCheckoutSubstitute } from '@nuxt-layers/checkout/testing'
function createCheckoutSubstitute(options?: {
  now?: () => Instant
  profiles?: readonly Profile[]
  script?: readonly { operation: string; outcome: 'committed'|'pending'|'unknown'|'rejected'; code?: `checkout.${string}` }[]
}): CheckoutRuntime & { advance(seconds: number): void; emit(event: SourceEvent): Promise<void>; events(): readonly CheckoutEvent[] }
```

Until the package exists, a consumer writes its own double of `CheckoutService` to this contract. A conforming substitute enforces the lifecycle table, revision and idempotency rules, scope and permission refusal, guest proof rotation, expiry, partial and unknown outcomes, dependency unavailability and the error catalogue. It refuses to start with operational configuration, holds no real provider and adds no behaviour this contract lacks.

## 14. Consumer obligations

- Keep the host's server as the only source of context; never pass a browser's actor, scope, price or result through.
- Use one stable key per intended command and reuse it on retry.
- Present the exact preparation and obtain the buyer's own confirmation; do not pre-tick or infer it.
- Treat `pending` and `unknown` as unresolved and read back before acting.
- Do not infer order acceptance, payment capture, entitlement or revenue from checkout state.
- Never send card numbers, security codes or provider credentials to Checkout.
- Run `tasks` or the worker operations; protect guest proofs; validate return targets.

## 15. Acceptance and verification

Implementation is acceptable only when the following are evidenced against this contract. None has been performed.

- Direct purchase without Shop or Basket, and basket purchase with a concurrent edit.
- Free, approved credit and card journeys, each with explicit completion requirements.
- Expired price, terms or hold and withdrawn seller fail closed before an unsafe act.
- 100 concurrent duplicate submissions with two workers produce one attempt and at most one source commitment per step.
- Crashes before and after each source commit, before receipt, outbox and audit custody, during capture or cancellation, and after restore keep the original identity and never show unknown as success.
- Multi-seller partial outcomes keep separate scope and line coverage.
- Guest takeover, forged price, forged callback, redirect and cross-tenant, group and installation access are refused.
- Every typed and HTTP permission, filter, error, event, log and audit name, setting, retention and rights rule.
- Every selected profile, and every optional provider both absent and present.
- Headless use and each optional presentation separately, within the 50-line composition limit and WCAG 2.2 AA.
- A fully prepared returning buyer commits with one action and no re-entry; a first-time guest completes without an account.
- Usability walkthroughs with at least five participants covering returning, guest, mobile, assistive-technology and operator recovery use: at least 90% unassisted completion and no serious obstacle.
- Visual review at widths 320 to 1920 CSS pixels, light, dark and high contrast, long and right-to-left text.
- The conformance suite passes against both the implementation and the substitute.

## Process outcome consumption (target compatibility 1)

This optional owner-side integration uses only Process's published root target operations, not Process implementation or a new workflow engine. Actual source instance subject, scope, definition version, expected subject and source correlation are bound to the current owner resource. The owner retains all domain decisions; no Process progress, work, approval or receipt commits an order, payment, milestone, or other domain effect. An unknown/stale/contested outcome never qualifies a gate.

```ts
import type { ProcessOperations, Context, Ref, ProcessRef, StartRequest, InstanceSummary, Outcome, Read, Receipt } from '@nuxt-layers/process'
export type ProcessConsumer<E> = Pick<ProcessOperations<E>, 'startInstance' | 'getInstance' | 'getOutcome' | 'getReceipt' | 'submitSourceEvidence'>
```

Compose the optional provider only for selected scope/feature; use exact owner-controlled request facts, published Process definition/version and stable sourceCorrelationKey/commandId. Source service identity and explicit permission, no raw client actor. The provider is authoritative for progression; on pending/unknown reconcile by original receipt or query and do not start another instance. On outcome use getOutcome with the original expected subject reference, require a current qualification, exact resource/definition/revision scope and required disposition; independently re-evaluate the owner's own commitment rules and process invalidation when observed or on re-read. If unavailable, native operation that does not require a selected Process gate remains available; a required gate holds, never falls through. This is a bounded optional target binding, no mandatory reverse dependency or claim of whole-artefact acceptance.

Checkout may invoke generic Process progression and checkpoints only as optional context/evidence for its own confirmation, attempts and recovery. Bind the source subject to the Checkout attempt and current immutable revision. Checkout owns purchase-specific disposition; no Process outcome substitutes for payment, price, eligibility, acceptance, order or fulfilment checks. No Process mandatory dependency for native checkout.

## Pricing compatibility v1 — additive target binding

The authoritative source is Pricing's root CONTRACT.md (target v1); use only its public types and typed service. This section coordinates the approved owner boundary; it is not a release, implementation or change to legacy public shapes. Reference resolution, scope, purpose, actor, deadline and permission are independently qualified before every call; no browser-supplied authority. No consumer price calculation, storage access, synchronous reverse dependency or speculative fallback. Unknown effect reconciles by the original operation identity and stable key; new keys must not be used to hide uncertainty.


The existing QuotePort is retained for source contracts that provide its exact legacy shape. The Pricing-owned CommercialPricingFacetV1 supplies an additional exact-component projection for flat/package/tiered offers which may have no single unit price. The Pricing adapter is owner-bound; do not manufacture a unit price by division, squeeze multiple reservations into the singular hold field, infer tax, or substitute terms. The proposal's qualified lines map sourceLine to lineId, variant/item to offer, exact unit and quantity, verified seller and buyer, channel and qualified delivery/eligibility facts. Partition by seller and qualified currency; issue a firm quote per seller using stable attempt/group identity and preserve original input, digest, quote revision and all reservation IDs. For legacy Quote consumers adapt only where a unique unit price and a single hold or no hold exist and the source has supplied the required values. Otherwise use the following additive server-only exact projection through the canonical Pricing service:
```ts
type PricingExactQuote = import('@nuxt-layers/pricing/contracts').CommercialPricingFacetV1.CommercialQuote
type PricingQuoteBinding = import('@nuxt-layers/pricing/contracts').CommercialPricingFacetV1.Service
```
Exact-mode confirmation handles every component and all holds, with nullable unit price for flat or graduated rates; totals and tax must be complete, not estimated. Verify via verifyQuote with original digest and exact selection before irreversible acceptance; map only valid=true and current authoritative quote to ok. Before Order commitment mark all required promotions committing with qualified commitment reference; confirmRedemption only on qualified completion, or releaseReservation only with proven no commitment. If an external commitment outcome is uncertain, preserve reservations and query original owner operation; never release on timeout. Withdrawal/release uses the corresponding Pricing permission, expected revision and original stable operation key; do not withdraw on forged caller request. Capacity reservation, confirmation, terms disclosures and payment remain with their owners. A seller quote cannot create an Order, a Payment or a Subscription. Missing/expired/incomplete/ambiguous facts block confirmation rather than synthesising terms. This additive target projection does not replace the installed legacy QuotePort or create another API route.
