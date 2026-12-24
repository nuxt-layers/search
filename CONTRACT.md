# Search contract

> **In short:** everything needed to install, call, extend, substitute and verify `@nuxt-layers/search`. Search indexes minimised discovery projections published by source owners, answers permission-safe queries over them and reports how complete the answer is. It never owns source information, grants access or decides business facts.

| Status | Value |
|---|---|
| Contract version | 1.0.0-target (compatibility version 1) |
| Kind | Target contract: the interface to build |
| Implementation | Not implemented |
| Release | Not released |
| Verification | Not verified |

"Must" states a requirement on the implementation, a host, a source or a consumer. The approved design is *Search conceptual design*; it and the shared rules are entries in [RESOURCES.md](RESOURCES.md). This contract is the public surface; anything not listed is private.

**Contents:** [Install](#install) · [Settings](#settings) · [Host passes](#host-passes) · [Client and server functions](#client-and-server-functions) · [Permissions](#permissions) · [Screens](#screens) · [Headless surface](#headless-surface) · [You will hit this](#you-will-hit-this) · [Source contract](#source-contract) · [Subscription facet](#subscription-consumption-facet-v1) · [Behaviour](#behaviour) · [Errors](#errors) · [Events, evidence and diagnostics](#events-evidence-and-diagnostics) · [Security and ownership](#security-and-ownership) · [Relationships](#relationships-with-other-artefacts) · [Compatibility](#compatibility-and-versioning) · [Substitutes](#test-substitutes) · [Obligations](#consumer-obligations) · [Acceptance](#acceptance)

## Install

| Item | Value |
|---|---|
| Package | `@nuxt-layers/search` |
| Runtime | Node.js as declared in `toolchain.json`, with full ICU; authoritative code is server only |
| Persistence | PostgreSQL 18, private schema `search`; see [Host passes](#host-passes) |
| Error, event, permission, setting and message namespace | `search` |

The dependency is `"@nuxt-layers/search": "github:nuxt-layers/search#master"`. It follows the accepted default branch; the host lockfile records the commit. No install scripts.

| Export | Runtime | Offers |
|---|---|---|
| `@nuxt-layers/search` | Nuxt | Optional layer: HTTP mount and presentation |
| `@nuxt-layers/search/contracts` | Any | Types, `searchSchemas`, `searchLimits`, `searchPermissions`, `searchSettingDeclarations`, `searchErrorCatalogue`, `searchAuditActions`, `searchDiagnosticCodes`, event types, `SubscriptionSearchFacetV1` |
| `@nuxt-layers/search/server` | Server | `composeSearch`, `migrateSearch`, `createSearchHttpHandler`, `createHelpSource`, `createSubscriptionFacet` |
| `@nuxt-layers/search/testing` | Test only | `createSearchStub`, `createMemorySource`, port substitutes, `runSourceConformance` |
| `@nuxt-layers/search/tailwind.css` | Nuxt | Tailwind source registration |
| `@nuxt-layers/search/i18n/en-GB.json` | Any | Interface message catalogue |
| `@nuxt-layers/search/help/*` | Any | Native help resources |

`/contracts`, `/server` and `/testing` do not need Nuxt. Only the layer depends on Nuxt, Vue, the shared UI and Theme Manager, all optional peers.

```ts
import { composeSearch, migrateSearch } from '@nuxt-layers/search/server'

await migrateSearch({ pool: migrationPool, runtimeRole: 'search_runtime' }) // deployment step

export const search = await composeSearch({
  installationId, providerBinding: 'application-postgresql',
  database: { pool: runtimePool },
  clock, iam, workload, settings, evidence, protection,
  sources: [publisherSource],
})
```

A host's Search composition, including adapters, must fit within 50 lines. With Nuxt, add `extends: ['@nuxt-layers/search']` and serve `createSearchHttpHandler(search)`.

## Settings

Search declares these keys for Configuration as `searchSettingDeclarations`, version 1, with prefix `search.`. Configuration owns values, approval and precedence; Search owns their meaning and validation. "Platform" is the installation.

| Key | Default | Bounds | Scopes | Meaning |
|---|---|---|---|---|
| `enabled` | `true` | boolean | platform; tenant may disable | `false` stops admission and serving; restrictions and retention continue |
| `source-policy` | `[]` | list of `{ sourceId, collection, purposes[] }` | platform; tenant, group narrow | Admitted sources. Empty admits none |
| `default-locale` | `{ locale: 'en-GB', fallbacks: ['en-GB'] }` | BCP 47; ≤8 fallbacks | platform, tenant, account | Language preference |
| `page-size` | 20 | 1–100 | platform, tenant, account | Default page |
| `ranking-policy` | `{ version: 1, weights: { title: 3, keyword: 2, body: 1 }, fuzzy: false, hybrid: { lexical: 1, semantic: 1 } }` | field weights 1–10; hybrid 0.1–1; approved analyser and synonym revisions | platform; tenant narrows | Versioned relevance |
| `semantic-enabled` | `false` | boolean; `true` needs the `semantic` port | platform; tenant may disable | Semantic and hybrid modes |
| `federation-enabled`, `external-enabled`, `geo-enabled` | `false` | boolean; need approved sources, providers and fields | platform; tenant may disable | Optional content and filters |
| `freshness-seconds` / `stale-seconds` | 60 / 900 | 1–300 / 0–900 | platform, tenant | Normal freshness; extra allowance, never beyond source eligibility |
| `max-variants` / `tenant-max-variants` / `max-sources` | 1,000,000 / 100,000 / 100 | ≤10,000,000 / 1,000,000 / 500 with assessed capacity | platform; tenant lowers its own | Capacity quotas |
| `query-rate` / `tenant-query-rate` | 60 / 600 per minute | ≤120 / 1,200 | platform; tenant lowers | Per caller (or anonymous rate key) / per tenant |
| `tenant-concurrency` / `installation-concurrency` | 20 / 100 | ≤40 / 200 | platform; tenant lowers | Concurrent queries |
| `query-deadline-ms` | 3000 | 100–3000 | platform | Hard query deadline |
| `max-builds` / `batch-size` / `cursor-ttl-seconds` | 2 / 500 / 600 | 1–4 / 1–500 / 60–600 | platform | Build concurrency, batch size, cursor life |
| `facet-min-count` | 5 | 5–100 | platform, tenant | Smallest restricted facet bucket shown |
| `reconciliation-minutes` | 15 | 1–15 | platform | Gap reconciliation cadence |
| `retention-days` / `measures-days` / `backup-days` | 30 / 90 / 30 | 1–30 / 1–90 / 1–30 | platform; tenant stricter | Retention; lawful holds apply separately |
| `result-cache-enabled` | `false` | boolean; needs the `cache` port; entry life ≤30 s | platform; tenant may disable | Authorised result cache |

The design's deployment-locked choices are fixed by the host, never by Configuration: `provider-binding` is the composition option `providerBinding` (required, no default) and `presentation-enabled` is the layer configuration `presentation` (default `false`). The limits under [Capacity and limits](#capacity-and-limits) that have no key are fixed.

Narrower scopes may only tighten. Account scope holds display preferences only. A missing, invalid or unqualified answer disables the affected operations with `search.error.settings-unavailable`; a last known value is used only while its validity and any revocation can be established. Rights and access narrowing apply at once by exclusion, without waiting for a rebuild. An analysis change needs a new generation.

## Host passes

Types named `CallerAssertion`, `DecisionInput`, `Decision`, `Scope` and `PermissionDefinition` are those of the Authorisation public contract; `ClockPort`, `Audit`, `ScopeContext`, `ScopeEffectiveAnswer`, `Policy`, `Authority`, `KeyProvider` and `KeyRef` are those of the Clock, Audit, Configuration and Cryptographic contracts.

```ts
type Id = string        // 1–128 characters; owner references are opaque
type Uuid = string      // canonical; Search-issued identifiers are UUIDv7
type Token = string     // ^[a-z][a-z0-9-]{0,39}$
type Instant = string   // canonical UTC RFC 3339, as Clock
type Locale = string    // well-formed BCP 47 in canonical case

interface CompositionOptions<E = unknown> {
  installationId: Id
  providerBinding: Id                                   // approved opaque resource reference
  database: { pool: Pool }                              // pg-compatible, runtime role
  clock: ClockPort                                      // throws when time cannot be trusted
  iam: {                                                // IAM Integration scoped facet
    resolveScopedCaller(event: E): Promise<CallerAssertion | null>
    decideScoped(event: E, input: DecisionInput): Promise<Decision>
  }
  workload(): E                                         // context that iam resolves to Search's own service identity
  settings: {
    resolve(context: Extract<ScopeContext, { kind: 'platform' | 'tenant' }>,
      keys: readonly string[]): Promise<ScopeEffectiveAnswer>
  }
  evidence: Pick<Audit<E>, 'submit' | 'reconcileReceipt'>
  protection: { policy: Policy; authority: Authority; keys: KeyProvider; cursorKey: KeyRef }
  sources: readonly SearchSourceProvider[]              // see Source contract; may be empty
  publicPolicy?: { sourceIds: readonly Id[] }           // installation-public sources; default none
  diagnostics?: { submit(fact: DiagnosticFact): void }  // Logging; never blocks or throws
  events?: { handoff(event: SearchEvent): Promise<'accepted' | 'refused' | 'unknown'> }
  approvals?: { outcome(request: ApprovalQuery): Promise<'approved' | 'refused' | 'pending' | 'unknown'> }
  cache?: SearchCachePort
  semantic?: SemanticPort
  allowedOrigins?: readonly string[]                    // HTTP state changes
}

type ApprovalQuery = { operation: string; approvalRef: Id; targetRevision: number; digest: string; scope: Scope }
type SearchCachePort = {
  get(key: string): Promise<{ hit: true; value: Uint8Array } | { hit: false }>
  set(key: string, value: Uint8Array, ttlSeconds: number, tags: readonly string[]): Promise<void>
  invalidate(tags: readonly string[]): Promise<void>
}
type SemanticPort = {
  describe(): Promise<{ modelRevision: string; preprocessingRevision: string; dimension: number
    languages: Locale[]; region: string }>              // dimension 1–4096
  embed(texts: readonly string[], options: { signal: AbortSignal }): Promise<number[][]>
}
```

`iam` is IAM Integration's scoped facet. Search takes it in place of the shared `resolveCaller` and `decide` shapes of ADR-0012, which cannot express installation scope, owning group or step-up. The project owner accepted this for Search on 24 December 2026; the shared shapes are unchanged.

Error Normalisation, UUID Generator and Cryptographic are direct package dependencies, not ports; `protection` only supplies the policy, authority and key that Cryptographic needs. `migrateSearch({ pool, runtimeRole })` runs as a separate deployment step with the migration role.

`composeSearch` validates everything before admitting work and rejects with `SearchCompositionError` (`{ problems: { port: string; reason: string }[] }`) on a missing required port, an incompatible source contract, absent ICU or database extensions, or unapplied migrations. There is no in-memory or permissive fallback.

### Infrastructure

PostgreSQL 18 with UTF-8 and ICU, native full-text search, `pg_textsearch` (BM25), `pg_trgm` and `unaccent`; `pgvector` only for semantic mode. Exact versions come from the Infrastructure catalogue and must pass its gates DB-01 and DB-SEARCH-01. `infrastructure-requirements.json` states the requirements.

## Client and server functions

```ts
type Search<E = unknown> = {
  query: QueryApi<E>; sources: SourceApi<E>; ingestion: IngestionApi<E>; restrictions: RestrictionApi<E>
  jobs: JobApi<E>; status: StatusApi<E>; exports: ExportApi<E>
  tasks: SearchTask[]                                     // run by the host's one scheduler
  relay(options?: { limit?: number }): Promise<{ delivered: number; pending: number; uncertain: number }>
  health(): Promise<Health>
  close(): Promise<void>                                  // stop admission, checkpoint, drain; idempotent
}
type SearchTask = { name: 'search.work' | 'search.expiry' | 'search.reconcile' | 'search.purge'
  every: number /* seconds */; run(): Promise<{ processed: number; remaining: number }> }
type Health = { state: 'ready' | 'degraded' | 'unavailable' }   // coarse; no tenant facts
```

### Calls and results

Every operation takes the trusted host context first, never a caller supplied in the input. It returns an outcome and does not throw for expected failures.

```ts
type Call<E> = { event: E; correlationId?: Uuid; signal?: AbortSignal }
type Outcome<T> = { ok: true; value: T } | { ok: false; error: SearchError }
type SearchError = {
  code: `search.error.${string}`; category: ErrorCategory; retry: 'no' | 'conditional' | 'unknown'
  correlationId: Uuid; field?: string; retryAfterSeconds?: number
  receiptId?: Uuid                                        // reconcile an uncertain write
  requirement?: { level: 'aal1' | 'aal2'; phishingResistant: boolean; maxAgeSeconds?: number }  // step-up
}
type ErrorCategory = 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict'
  | 'throttled' | 'unavailable' | 'internal'
type Page<T> = { items: T[]; nextCursor?: string; asOf: Instant; completeness: 'complete' | 'partial' }
type ListRequest = { sourceIds?: Id[]; states?: string[]; from?: Instant; to?: Instant
  pageSize?: number /* 1–100 */; cursor?: string }
```

Unknown request properties are rejected. All operations are server functions; browsers use the [HTTP API](#http-api). `searchSchemas` exports a JSON Schema 2020-12 document for every request, result, projection, receipt and event type here, under the same type name; runtime validation must match them.

### Query

```ts
type QueryApi<E> = {
  query(call: Call<E>, request: QueryRequest): Promise<Outcome<SearchResponse>>
  suggest(call: Call<E>, request: SuggestionsRequest): Promise<Outcome<SuggestionsResponse>>
  related(call: Call<E>, request: QueryRequest & { relatedRef: CanonicalRef }): Promise<Outcome<SearchResponse>>
  lookup(call: Call<E>, request: QueryRequest & { exactRef: CanonicalRef }): Promise<Outcome<SearchResponse>>
}
type CanonicalRef = { owner: Id; type: Id; id: Id }

type QueryRequest = {
  text?: string; exactRef?: CanonicalRef; relatedRef?: CanonicalRef   // at most one of the three
  mode?: 'lexical' | 'semantic' | 'hybrid'                // default lexical
  match?: 'all' | 'any'                                   // default all
  fuzzy?: boolean; prefix?: boolean                       // default false
  sourceIds?: Id[]                                        // empty or absent: all eligible selected sources
  scope?: { tenantId?: Id; groupId?: Id }[]               // narrows trusted scope only
  locale?: Locale; allLanguages?: boolean                 // default false
  filters?: Filter[]; sorts?: Sort[]; facets?: { field: Token; limit?: number /* 1–20 */ }[]
  groupVariants?: boolean                                 // default true
  pageSize?: number; cursor?: string
}
type Scalar = string | number | boolean
type Filter =
  | { field: Token; operator: 'eq'; value: Scalar }
  | { field: Token; operator: 'in'; values: Scalar[] }                       // ≤20
  | { field: Token; operator: 'range'; from?: number | Instant; to?: number | Instant }  // [from, to)
  | { field: Token; operator: 'box'; south: number; west: number; north: number; east: number }
  | { field: Token; operator: 'distance'; latitude: number; longitude: number; metres: number }
type Sort = { field: Token; direction: 'asc' | 'desc' }    // nulls last

type SearchResponse = {
  requestRef: Uuid
  status: 'complete' | 'partial' | 'stale' | 'unavailable'
  modeApplied: 'lexical' | 'semantic' | 'hybrid'
  coverage: Coverage; asOf: Instant
  results: Hit[]
  facets: { field: Token; buckets: { value: Scalar; count: number; qualification: 'exact' | 'lower-bound' }[]
    qualification?: 'omitted' }[]
  total?: { value: number; qualification: 'exact' | 'lower-bound' }
  nextCursor?: string; retryAfterSeconds?: number
}
type Coverage = { sources: { sourceId: Id; state: 'complete' | 'partial' | 'stale' | 'missing'
  watermarkAt?: Instant }[]; limitations: ('source-unavailable' | 'source-gap' | 'disclosure-unavailable'
  | 'capacity' | 'approximate' | 'semantic-unavailable')[] }     // never names a source the caller may not know
type Hit = {
  canonicalRef: CanonicalRef; href?: string                  // safe owner link
  sourceId: Id; resourceType: Id; revision: string; locale: Locale; sectionId?: Id
  title?: string; excerpt?: string                           // plain text, ≤512 characters
  highlights: { start: number; end: number }[]               // UTF-16 offsets into excerpt
  attributes: Record<Token, Scalar | Scalar[]>               // displayable and permitted only
  matchClass?: MatchClass
  indexedAt: Instant; sourceChangedAt: Instant
  provenance: { origin: 'local' | 'external' | 'federated'; translated?: boolean; releaseRef?: Id }
}
type MatchClass = 'exact-reference' | 'exact-title' | 'title' | 'keyword' | 'summary' | 'body' | 'approximate'

type SuggestionsRequest = { prefix: string /* ≥3 characters */; locale?: Locale; sourceIds?: Id[]
  scope?: QueryRequest['scope']; filters?: Filter[]; limit?: number /* 1–10 */ }
type SuggestionsResponse = Pick<SearchResponse, 'requestRef' | 'status' | 'coverage' | 'asOf'> &
  { suggestions: { text: string; canonicalRef?: CanonicalRef }[] }
```

A response holds no raw score, hidden attribute or inaccessible source. `status: 'unavailable'` is never returned with `ok: true`; it is the `search.error.source-unavailable` or `provider-unavailable` error. A valid empty result means an authorised query was evaluated and matched nothing in the stated coverage.

A caller for whom `iam` confirms no session, or a `public` assertion, sees only the sources in `publicPolicy`. A failure to resolve the caller is `search.error.policy-unavailable`, never anonymity.

### Sources

```ts
type SourceApi<E> = {
  list(call: Call<E>, request: ListRequest): Promise<Outcome<Page<Registration>>>
  get(call: Call<E>, input: { sourceId: Id; scope: Scope }): Promise<Outcome<Registration>>
  register(call: Call<E>, input: SourceInput & { idempotencyKey: Id }): Promise<Outcome<CommandResult>>
  revise(call: Call<E>, input: SourceInput & { expectedRevision: number; idempotencyKey: Id }): Promise<Outcome<CommandResult>>
  setState(call: Call<E>, input: { sourceId: Id; scope: Scope; state: 'active' | 'paused' | 'disabled' | 'retired'
    expectedRevision: number; reasonCode: Token; approvalRef?: Id; idempotencyKey: Id }): Promise<Outcome<CommandResult>>
  settings(call: Call<E>, input: { scope: Scope }): Promise<Outcome<ScopeEffectiveAnswer>>   // non-secret, read only
}
type SourceInput = {
  sourceId: Id; collection: Id; ownerId: Id; scope: Scope
  audience: 'public' | 'restricted'; purpose: Token; policyRef: Id
  contractRef: Id; contractVersion: string                 // must match a composed source provider
  fields: FieldDefinition[]; locales: Locale[]             // at least one searchable field and one locale
  rights: { purpose: Token; basis: Token; licenceRef?: Id; regions: Token[]; expiresAt?: Instant }
  changeMode: 'snapshot-and-replay' | 'release'
  freshnessSeconds?: number; retentionDays?: number        // may only tighten settings
  evidenceRef: Id                                          // owner's authority for discovery use
}
type Registration = Omit<SourceInput, 'evidenceRef'> & {
  projectionVersion: 1; revision: number
  state: 'disabled' | 'active' | 'paused' | 'retired'
  health: { validated: boolean; stale: boolean; degraded: boolean; activeGenerationId?: Uuid }
  createdAt: Instant; changedAt: Instant
}
```

Registration starts `disabled`. `setState('active')` validates and starts initial indexing; no coverage is claimed until a generation is activated. `paused` stops ordinary ingestion, keeps processing restrictions and serves only while freshness and access allow. `disabled` removes the source from discovery at once; re-enabling needs current approval and reconciliation. `retired` is final: copies are disposed under retention and holds, and the ID is never reused. Narrowing applies at once; widening applies only after validation and activation.

### Ingestion

For sources that push changes, or owner adapters relaying committed events. The caller must resolve to the source's registered non-human identity. There are no HTTP routes.

```ts
type IngestionApi<E> = {
  applySnapshot(call: Call<E>, batch: SnapshotBatch): Promise<Outcome<CommandResult>>
  applyChange(call: Call<E>, notice: ChangeNotice): Promise<Outcome<CommandResult>>
  applyFederated(call: Call<E>, input: (SnapshotBatch | ChangeNotice) & { federation: FederationEvidence }): Promise<Outcome<CommandResult>>
}
type FederationEvidence = { origin: Id; peerRef: Id; rightsEvidenceRef: Id; expiresAt: Instant }
```

`SnapshotBatch` and `ChangeNotice` are under [Source contract](#source-contract). `applyFederated` is the only way to admit federated content: the peer and registration must be verified, items carry `provenance.origin: 'federated'`, and unverified, private, expired or incompatible records are refused.

### Restrictions

```ts
type RestrictionApi<E> = {
  apply(call: Call<E>, instruction: Instruction): Promise<Outcome<CommandResult>>
  list(call: Call<E>, request: ListRequest): Promise<Outcome<Page<Suppression>>>
}
type Instruction = {
  sourceId: Id; scope: Scope; resource: { type: Id; id: Id; locale?: Locale }   // no locale: all variants
  revisionFloor: string; kind: 'suppress' | 'withdraw' | 'erase' | 'lift'
  reasonCode: 'withdrawal' | 'erasure' | 'restriction' | 'expiry' | 'safety'
  instructionRef: Id; effectiveAt: Instant; expectedRevision?: number; idempotencyKey: Id
}
type Suppression = Omit<Instruction, 'idempotencyKey' | 'expectedRevision' | 'kind'> &
  { state: 'active' | 'retained' | 'lifted'; revision: number; liftedAt?: Instant; purgedAt?: Instant; holdReason?: Token }
```

An accepted instruction stops disclosure at once. `lift` needs newer authoritative eligibility and never revives erased material. A receipt states local application only, not deletion at the source or a peer.

### Jobs and receipts

```ts
type JobApi<E> = {
  request(call: Call<E>, input: JobRequest): Promise<Outcome<CommandResult>>
  cancel(call: Call<E>, input: JobChange): Promise<Outcome<CommandResult>>
  retry(call: Call<E>, input: JobChange): Promise<Outcome<CommandResult>>
  list(call: Call<E>, request: ListRequest): Promise<Outcome<Page<Work>>>
  get(call: Call<E>, input: { jobId: Uuid }): Promise<Outcome<Work>>
  receipt(call: Call<E>, input: { receiptId: Uuid }): Promise<Outcome<Receipt>>
  runDueWork(call: Call<E>, input: { limit: number }): Promise<Outcome<{ processed: number; remaining: number }>>
  reconcileOutcome(call: Call<E>, input: { jobId: Uuid }): Promise<Outcome<Receipt>>
}
type JobKind = 'snapshot' | 'ingest' | 'reconcile' | 'rebuild' | 'activate' | 'retire' | 'suppress' | 'purge' | 'export'
type JobRequest = { sourceId: Id; scope: Scope; kind: 'reconcile' | 'rebuild' | 'activate'
  expectedRegistrationRevision: number; generationId?: Uuid; reasonCode: Token; approvalRef?: Id; idempotencyKey: Id }
type JobChange = { jobId: Uuid; expectedState: Work['state']; reasonCode: Token; idempotencyKey: Id }
type Work = { jobId: Uuid; kind: JobKind; sourceId: Id; scope: Scope; targetRevision: number; generationId?: Uuid
  state: 'queued' | 'running' | 'retrying' | 'succeeded' | 'failed' | 'cancelled' | 'uncertain'
  requestedAt: Instant; startedAt?: Instant; finishedAt?: Instant; attempt: number; nextAttemptAt?: Instant
  progress: { processed: number; applied: number; rejected: number; remaining?: number; watermark?: string }
  correlationId: Uuid; errorCode?: string }
type Receipt = { receiptId: Uuid; operation: string; sourceId: Id; scope: Scope
  resource?: { type: Id; id: Id }; revision?: string; jobId?: Uuid; idempotencyKey?: Id
  outcome: 'accepted' | 'applied' | 'rejected' | 'uncertain'
  acceptedAt: Instant; appliedAt?: Instant; generationId?: Uuid; checkpoint?: string
  errorCode?: string; correlationId: Uuid }
type CommandResult = { receipt: Receipt; resultingRevision?: number; jobId?: Uuid; state?: string }
```

`accepted` means durable custody, not that the change is being served. `applied` means the index and access effect are durable. `runDueWork` and `reconcileOutcome` are worker operations; `search.tasks` calls them with `workload()`, so most hosts never do.

### Status, measures and export

```ts
type StatusApi<E> = {
  get(call: Call<E>, request: ListRequest): Promise<Outcome<Page<SourceStatus>>>
  generations(call: Call<E>, request: ListRequest): Promise<Outcome<Page<Generation>>>
  measures(call: Call<E>, request: ListRequest & { metric: Metric; grouping: 'minute' | 'hour' | 'day' }): Promise<Outcome<Page<Measure>>>
}
type SourceStatus = { sourceId: Id; scope: Scope; state: Registration['state']; health: Registration['health']
  lagSeconds?: number; gaps: number; indexedVariants: number; lastAppliedAt?: Instant }
type Generation = { generationId: Uuid; sourceId: Id; scope: Scope; registrationRevision: number
  state: 'building' | 'validating' | 'active' | 'retiring' | 'retired' | 'failed'
  analysisRevision: string; modelRevision?: string; releaseRef?: Id
  createdAt: Instant; activatedAt?: Instant; retiredAt?: Instant
  coverage: { snapshotComplete: boolean; watermark?: string; rejected: number; gaps: number } }
type Metric = 'sources-registered' | 'sources-active' | 'sources-degraded' | 'variants-indexed' | 'coverage-fraction'
  | 'lag-seconds' | 'gaps' | 'changes-applied' | 'changes-rejected' | 'queries' | 'query-latency'
  | 'results-incomplete-rate' | 'job-duration' | 'rebuild-backlog' | 'restriction-delay' | 'provider-capacity'
type Measure = { metric: Metric; periodStart: Instant; periodEnd: Instant; sourceId?: Id; scope: Scope
  mode: 'lexical' | 'semantic' | 'hybrid' | 'all'; value: number; unit: string; denominator?: number
  asOf: Instant; coverage: 'complete' | 'partial'; policyRevision: string }

type ExportApi<E> = {
  request(call: Call<E>, input: ExportRequest): Promise<Outcome<CommandResult>>
  get(call: Call<E>, input: { jobId: Uuid }): Promise<Outcome<ExportStatus>>
  download(call: Call<E>, input: { jobId: Uuid }): Promise<Outcome<ReadableStream<Uint8Array>>>
}
type ExportRequest = { sourceIds: Id[]; scope: Scope; kind: 'definitions' | 'checkpoints' | 'receipts' | 'measures' | 'derived-snapshot'
  filters?: Filter[]; format: 'json' | 'csv'; expectedRevision: number; idempotencyKey: Id }
type ExportStatus = { jobId: Uuid; state: Work['state']; expiresAt?: Instant
  manifest?: { version: 1; records: number; bytes: number; sha256: string; coverage: 'complete' | 'partial'; classification: Token } }
```

Measures hold counts only: no query text, history or per-person figures. Exports recheck authority at request, processing and delivery; CSV is formula safe; `derived-snapshot` holds only explicitly permitted content; delivery ends 15 minutes after availability and bytes are purged within 24 hours. Exported definitions can be re-imported through `register` and `revise`. Index binaries and another installation's state cannot be imported.

### HTTP API

`createSearchHttpHandler(search: Search<E>): (request: Request, event: E) => Promise<Response>`, under `/api/search/v1`. Bodies are JSON; queries use `POST` so that terms stay out of URLs. State changes require an allowed origin.

| Method and path | Operation |
|---|---|
| `POST /query`, `/suggestions`, `/related`, `/lookup` | `query.query`, `suggest`, `related`, `lookup` |
| `GET /sources`, `GET /sources/:id` | `sources.list`, `get` |
| `POST /sources`, `PUT /sources/:id`, `POST /sources/:id/state` | `sources.register`, `revise`, `setState` |
| `GET /settings` | `sources.settings` |
| `POST /restrictions`, `GET /restrictions` | `restrictions.apply`, `list` |
| `POST /jobs`, `POST /jobs/:id/cancel`, `POST /jobs/:id/retry` | `jobs.request`, `cancel`, `retry` |
| `GET /jobs`, `GET /jobs/:id`, `GET /receipts/:id` | `jobs.list`, `get`, `receipt` |
| `GET /status`, `/generations`, `/measures` | `status.get`, `generations`, `measures` |
| `POST /exports`, `GET /exports/:id`, `GET /exports/:id/content` | `exports.request`, `get`, `download` |

A `GET` takes the request properties of its operation as query parameters, repeating a parameter for each list item; `:id` is the `sourceId`, `jobId` or `receiptId` of that route. A source scope travels as `kind`, `tenantId`, `groupId` parameters on reads and as `scope` in bodies; Search resolves it against the caller's authority and never trusts it. Bodies are the request types above, `idempotencyKey` included; a path `:id` must equal the body's identifier. Unknown or repeated single-valued parameters are `invalid-request`. Search generates the correlation ID.

Success is the JSON of `value`: 200 for reads and confirmed updates, 201 for committed registration, 202 for accepted deferred work, with `Location` for the receipt or job. Errors are RFC 9457 problem details built with Error Normalisation's `formatStandardError`. Status codes: 400 invalid; 401 unauthenticated; 403 refused or step-up, or 404 where existence is restricted; 404 absent within scope; 409 stale, conflicting or invalid cursor; 413 too large; 429 throttled with `Retry-After`; 503 unavailable; 504 timed out. A partial or stale search is 200. Query responses are `Cache-Control: no-store`. Settings are changed through Configuration's own interface, never here.

## Permissions

`searchPermissions` is a list of Authorisation `PermissionDefinition` with owner `search`, scopes installation and tenant, not delegable to owners, and no guest eligibility. Each has `revision` `'1'`, no facts, and the assurance below for high and critical risk. Register them with Authorisation; Search asks `decideScoped` about them and never implements roles.

| Permission | Risk | Effect | Allows |
|---|---|---|---|
| `search.results:view` | low | view | Query, suggest, related, lookup, plus each source's own disclosure rules |
| `search.sources:view`, `search.index:view`, `search.receipts:view`, `search.measures:view`, `search.restrictions:view` | medium | view | Safe scoped operational records; no raw content |
| `search.sources:register`, `search.sources:change` | high | change | Register, revise, enable, pause, disable |
| `search.index:maintain` | high | change | Reconcile, rebuild, cancel, retry |
| `search.settings:change` | high | change | Search setting changes, together with Configuration authority |
| `search.restrictions:apply` | high | change | Suppress, withdraw, erase |
| `search.sources:retire`, `search.index:activate`, `search.restrictions:lift` | critical | change | Retire, activate, lift |
| `search.exports:create` | critical | change | Request exports |
| `search.exports:view` | critical | view | Read and download exports, subject to current source rights |
| `search.ingestion:apply`, `search.worker:execute` | high | change | Non-human source or worker identities only; never public |

High risk needs AAL2 and current recency. Critical needs phishing-resistant AAL2 within 900 seconds, or stricter policy; no non-human identity holds critical human authority. A worker may carry out only the exact bounded transition already authorised, rechecking revision, approval and policy. Routine activation of a fully validated generation follows the approved registration policy and never widens access.

`Decision.outcome` `step-up` becomes `search.error.insufficient-assurance` with `requirement`; `deny` becomes `forbidden`; `unavailable`, a thrown error or an unknown value becomes `policy-unavailable`. Administrative operations refuse public and guest callers.

## Screens

Optional, off unless `presentation: true` in the layer's `search` configuration, which also takes `paths` overrides. Headless use needs neither UI nor Theme Manager.

| Screen | Default path | Shows and does | Needs |
|---|---|---|---|
| `search.results` | `/search` | Input, mode and language, source filters, facets, sorting, excerpts, owner links, coverage, freshness, paging | Public policy or `search.results:view` |
| `search.context` | embedded (`SearchContext`) | The same within a trusted source and scope narrowing | As above |
| `search.overview` | `/admin/search` | Health, generations, watermark, lag, counts, errors, job progress | `search.index:view` and the other view permissions |
| `search.sources` | `/admin/search/sources` | List, register, revise, enable, pause, disable, retire; effective settings read only | Per action |
| `search.jobs` | `/admin/search/jobs` | Filter, progress, receipts, reconcile, rebuild, activate, cancel, retry, export | Per action |
| `search.restrictions` | `/admin/search/restrictions` | Apply and lift with reason, effective time, purge and hold state | Per action |

```ts
// components registered by the layer
SearchContext: { props: { sourceIds?: string[]; scope?: QueryRequest['scope']; placeholder?: string /* message key */ }
  emits: { select: [hit: Hit]; status: [status: SearchResponse['status']] }
  slots: { hit: { hit: Hit }; empty: Record<string, never> } }
SearchResults: { props: { sourceIds?: string[]; pageSize?: number }; emits: { select: [hit: Hit] }; slots: { hit: { hit: Hit } } }
```

Search exports no composables; a browser outside these components uses the [HTTP API](#http-api). Components use the shared UI components and Theme Manager's semantic theme, meet WCAG 2.2 AA, and refuse to render without both. They render plain text with highlight ranges, never source or model HTML. Message keys are `search.results.*`, `search.context.*`, `search.overview.*`, `search.sources.*`, `search.jobs.*`, `search.restrictions.*`, `search.settings.*`, `search.status.*`, `search.mode.*`, `search.action.*`, `search.validation.*` and `search.error.*`, complete in `en-GB`, resolving exact locale, then base language, then `en-GB`. Parameters are bounded counts, safe enum labels, durations and authorised display names only. Help topic IDs are `search.results`, `search.context`, `search.overview`, `search.sources`, `search.jobs`, `search.restrictions` and `search.integration`; they ship as release resources and need no help engine to be published.

## Headless surface

Any screen built on this contract must:

- distinguish loading, no matches, partial, stale, unavailable, refused and expired cursor, and offer recovery;
- show accepted, queued, running, applied, failed, cancelled and uncertain as different states, never completion on acceptance;
- show a revision conflict and reload; confirm destructive actions; support step-up and approval;
- clear results, selections and pending requests on sign-out or scope change, and ignore late responses;
- keep queries out of URLs and browser history unless the user explicitly shares a verified non-sensitive one;
- render highlights from offsets as text, and follow only the returned `href`;
- treat a result as a candidate: the owner rechecks detail and actions.

## You will hit this

- **No sources, no results.** `source-policy` is empty by default, and each source must also be composed, registered and set `active`.
- **Public search is opt-in** twice: `publicPolicy.sourceIds` and a source registered with `audience: 'public'`.
- **A query needs something to match:** text, `exactRef`, `relatedRef`, or an authorised bounded filter. A blank global query and wildcard-all are refused.
- **Fuzzy and prefix are off.** Fuzzy allows one edit for 4–7 characters and two for longer terms, none for shorter tokens or identifiers. Prefix and suggestions need three characters.
- **Cursors are fragile by design.** A change of caller, scope, query, policy, registration, ranking or generation gives `cursor-invalid`; restart the query.
- **Facet buckets and totals can be missing.** Restricted small counts are suppressed, and nothing is estimated to fill them.
- **Uncertain is not failed.** Retry with the same `idempotencyKey`, or read the receipt; never invent a new key.
- **Critical actions** need recent phishing-resistant step-up, and some need `approvalRef`; without the `approvals` port those are refused.
- **Pausing is not hiding.** Use `disabled` to remove a source from discovery.

## Source contract

A source owner, or a Search-owned adapter, supplies a `SearchSourceProvider`. It is a contribution independent of Search's query service: it must never call Search to produce it.

```ts
type FieldDefinition = { key: Token; type: 'text' | 'keyword' | 'integer' | 'decimal' | 'boolean' | 'instant' | 'reference' | 'geo'
  maxLength?: number; cardinality: 'one' | 'many' /* ≤32 */
  searchable: boolean; filterable: boolean; sortable: boolean; facetable: boolean; displayable: boolean
  disclosure: 'public' | 'restricted'; language: 'variant' | 'neutral' }

interface SearchSourceProvider {
  describe(): Promise<{ contractRef: Id; contractVersion: string; ownerId: Id; collections: Id[]
    changeModes: ('snapshot-and-replay' | 'release')[]; fields: FieldDefinition[]; locales: Locale[]
    protected: boolean }>
  snapshot(input: SourceRead & { continuation?: string }): Promise<SnapshotBatch>
  changes?(input: SourceRead & { after: string }): Promise<ChangePage>          // snapshot-and-replay
  current?(input: SourceRead & { resources: { type: Id; id: Id }[] }): Promise<SnapshotBatch>  // snapshot-and-replay
  compareRevisions?(left: string, right: string): -1 | 0 | 1                    // snapshot-and-replay
  disclose?(input: { caller: CallerAssertion; purpose: Token; correlationId: Uuid; signal: AbortSignal
    items: { type: Id; id: Id; revision: string; sectionId?: Id }[] /* ≤500 */ }):
    Promise<{ type: Id; id: Id; revision: string; sectionId?: Id; outcome: 'allow' | 'deny' | 'unavailable'
      fields?: Token[]; validUntil?: Instant }[]>                               // required when protected
}
type SourceRead = { sourceId: Id; collection: Id; scope: Scope; limit: number /* ≤500 */; signal: AbortSignal }

type ResourceKey = { sourceId: Id; collection: Id; resourceType: Id; resourceId: Id; locale: Locale; sectionId?: Id }
type Projection = { key: ResourceKey; scope: Scope; revision: string; sourceChangedAt: Instant; observedAt: Instant
  contractVersion: string; releaseRef?: Id; canonicalRef: CanonicalRef; href?: string
  title?: string /* ≤512 */; summary?: string /* ≤2,048 */; keywords?: string[] /* ≤64, each ≤128 */
  text: string[] /* ≤64 KiB in total */; attributes: Record<Token, Scalar | Scalar[]> /* ≤64; text ≤512 */
  eligibility: 'eligible' | 'restricted' | 'withdrawn'; restrictedFields?: Token[]; policyRef: Id; expiresAt?: Instant
  rights: SourceInput['rights']; classification: Token
  provenance?: { origin: 'local' | 'external' | 'federated'; originRef?: Id; evidenceRef?: Id; translated?: boolean } }
type SnapshotBatch = { sourceId: Id; collection: Id; scope: Scope; schemaVersion: 1; snapshotId: Id; watermark: string
  items: Projection[]; continuation?: string; end: boolean }                    // ≤500 and ≤8 MiB
type ChangeNotice = { eventId: Uuid; sourceId: Id; collection: Id; scope: Scope; schemaVersion: 1
  resource: { type: Id; id: Id; locale?: Locale }; revision: string; change: 'upsert' | 'withdraw'
  watermark: string; causationId?: Uuid }                                       // never protected content
type ChangePage = { notices: ChangeNotice[]; watermark: string; more: boolean; gap: boolean }
```

Rules a provider must keep:

- Publish only approved, minimised fields: no source binaries, private documents, credentials or unsigned redirects. Large records use stable sections.
- `canonicalRef` identifies all variants and sections of one resource.
- Snapshots are consistent at their watermark; changes after it are replayable and ordered. A gap is reported, not hidden.
- In `release` mode a new release replaces the whole generation, so revisions are compared only for equality.
- Withdrawals are published as `withdraw` notices or `eligibility: 'withdrawn'` items.
- `disclose` answers current item and field access. Without it a protected source is not admitted.

Search deduplicates identical revisions, quarantines different content at the same revision, never lets an older revision overwrite a newer one or a suppression, and never writes to the source.

### Help source

`createHelpSource({ getIndexProjection })` adapts Help's published projection function to a `release` source: `topicId` becomes `canonicalRef { owner: 'help', type: 'topic', id }` and `resourceType 'topic'`, `section` becomes `sectionId`, `keywords` and `synonyms` become `keywords`, and `withdrawn` stays withdrawn. It admits only projections whose access audience is `everyone`. Protected topics are excluded and reported as `disclosure-unavailable` until Help publishes a disclosure operation that `disclose` can use.

No other content source adapter is promised; [Subscription](#subscription-consumption-facet-v1) has a bounded facet of its own. A source without a conforming provider cannot be enabled.

## Subscription consumption facet v1

Scope: source-registration, index-projection. Normative source: entry *Search conceptual design* in [RESOURCES.md](RESOURCES.md). This bounded, server-side target projection defines the independently mockable contract for Subscription consumption, not a replacement for the owner's full contract or a claim of implementation. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

```ts
export namespace SubscriptionSearchFacetV1 {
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
export interface Source { source:Ref; schemaVersion:string; owner:string; mappingRevision:string; disclosureAuthority:Ref; withdrawalAuthority:Ref }
export interface Projection { resource:Ref; revision:string; kind:'upsert'|'withdraw'; eventId:string; schemaVersion:string; data:Readonly<Record<string,string|boolean|number|null>> }
export interface Receipt { receipt:Ref; state:'accepted'|'applied'|'rejected'|'uncertain'; resource?:Ref; revision?:string }
export interface Service {
 registerSource(ctx:Context,input:{source:Source;operationKey:string;expectedRevision?:string}):Promise<CommandResult<Receipt>>
 applyChange(ctx:Context,input:{source:Ref;change:Projection}):Promise<CommandResult<Receipt>>
 applySnapshot(ctx:Context,input:{source:Ref;snapshot:string;watermark:string;projections:readonly Projection[];continuation:string|null}):Promise<CommandResult<Receipt>>
 getReceipt(ctx:Context,input:{receipt:Ref}):Promise<Result<Receipt>>
}
}
```

Times are UTC instants; decimal values are exact decimal strings with explicit currency or unit. Verify input authority, scope, reference type, current revision, permitted purpose and deadline at execution, not caller assertion. A verified result is only valid for its exact subject, authority, purpose, action, revision and validity interval; expiration, changed authority or conflicting evidence requires requalification. A verified negative is not unavailable. Use owner error codes normalised without revealing inaccessible existence; refused means no authorised effect, unavailable means no verified result, unknown means insufficient evidence. A command commitment confirms only the named owner operation, not any later external effect. Identical authorised key and canonical input return the original durable result; conflicting reuse is refused; pending/unknown must be reconciled by original identity before any new dispatch. Cancellation or timeout does not imply rollback. The owner applies its conceptual limits and permission vocabulary; no cross-tenant access, privileged browser caller or private data bypass.

Registration requires search.sources:register, ingestion search.ingestion:apply and authenticated registered origin; receipt read search.receipts:view or original authorised service. Only approved minimised public/authorised plan fields, never subscriber terms or personal entitlements. Apply monotonic revisions and withdrawal; verify current owner visibility at reading. Accepted custody is not applied/serving. On outage native authorised queries remain available.

Conformance: verify authorised and denied scope, stale revision/expiry, missing/unknown facts, dependency outage, operation replay and conflicting key (where commands apply), minimised output, and independent mock behaviour. Production availability requires implementation and separate acceptance.

### How Search provides the facet

The facet above is facet version 1, types exported as `SubscriptionSearchFacetV1` from `/contracts`. Search supplies the adapter, so Subscription writes none of it:

```ts
type SubscriptionFacetSource = {
  registration: Omit<SourceInput, 'sourceId' | 'ownerId' | 'contractVersion' | 'scope'>   // approved details the facet input does not carry
  locale: Locale
  compareRevisions(left: string, right: string): -1 | 0 | 1
}
function createSubscriptionFacet<E>(search: Search<E>, options: {
  event(): E                                             // resolves to the registered non-human origin
  sources: Readonly<Record<Id, SubscriptionFacetSource>>  // by source ID
}): SubscriptionSearchFacetV1.Service                    // from /server
```

| Facet | Full contract |
|---|---|
| `Context` | `actor` and `authority` are checked against the caller that `iam` resolves from `event()`, never trusted; `deadline` bounds the call; `correlationId` is carried |
| `registerSource` | `sources.register` (or `revise` with `expectedRevision`), from the input and the matching `sources` entry; `operationKey` is the `idempotencyKey` |
| `applyChange`, `applySnapshot` | `ingestion`; the adapter is the push-only source. `data` keys `title`, `summary`, `text` and `keywords` fill those projection fields, registered field keys become attributes, other keys are rejected. `continuation: null` ends a snapshot |
| `getReceipt` | `jobs.receipt`; `validUntil` is that of the access decision |
| `scopeKind` `installation-system` | installation scope |
| `scopeKind` `group`, `personal-tenant` | tenant scope with `groupId` = `ownerGroupId` |
| `scopeKind` `tenant`, `personal-installation` | refused: Search needs a tenant and owning group for tenant data |
| Committed receipt | `committed`; `value.state` still distinguishes `accepted` from `applied` |
| `timeout`, `outcome-uncertain` | `unknown` |
| Dependency errors on a read | `unavailable` |
| Every other error | `refused` on a read, `rejected` on a command; `code` is the Search error code |

The facet publishes no disclosure operation, so only `audience: 'public'` sources are admitted through it. A source with no `sources` entry is rejected.

## Behaviour

### Retrieval

1. Resolve caller, purpose, scope, assurance and policy before reading the index.
2. Restrict to authorised sources, items and fields **before** matching, scoring, counting, faceting, suggesting or highlighting. Never filter an unrestricted top-N afterwards.
3. Recheck current access before disclosure. If authority changed, re-run within the deadline or refuse.
4. Suppressions, expiry and revocation apply at read, independently of indexing lag.

Lexical mode supports Unicode words, quoted phrases, exact references, optional prefix and typo tolerance, typed filters and sorts. No raw SQL, regular expressions, query languages or caller embeddings. Ranking puts exact reference and title, then phrases, above title, keywords and body by the ranking policy, with ties broken by canonical reference and variant; scores stay private. Grouped results pick the matching locale and best eligible section. Facets count distinct resources, at most 20 values each. Language: requested locale, then primary language, then configured fallbacks; results keep their actual language. Full ICU segmentation and analysis must cover CJK, Arabic, Indic and Thai text.

Semantic mode uses one model and preprocessing revision for content and queries; hybrid fuses ranks by reciprocal rank (constant 60, ≤200 authorised candidates a branch). Hybrid without semantics returns `partial` lexical results labelled `semantic-unavailable`; a semantic-only request returns `provider-unavailable`.

### Consistency, concurrency and recovery

- Writes are atomic with their receipt and outbox entry. Reads are eventually consistent with sources and report watermarks; access decisions are current.
- Mutations take an `idempotencyKey`: the same key and input returns the same receipt; different input is `idempotency-conflict`. `expectedRevision` mismatches are `revision-conflict`.
- One build or reconciliation per source and scope; other work waits or coalesces. Activation is atomic and expects the registration revision. A failed build never replaces the serving generation.
- Jobs retry after 1, 2, 4, 8, 16, 32 and 60 seconds, then every 5 minutes for up to 24 hours, with jitter; then they need intervention. An unapplied withdrawal is never discarded. Cancelling stops at a checkpoint and never undoes a committed activation or suppression; erasure and mandatory restriction cannot be cancelled.
- `tasks`: `search.work` every 5 s, `search.expiry` every 60 s, `search.reconcile` every `reconciliation-minutes`, `search.purge` daily. Missed runs coalesce; several instances are safe.
- After a crash, restore or provider change, serving stays closed until permissions, rights and suppressions are reconciled. Prohibited content is never restored from backup.
- Each query ends at `query-deadline-ms` with `timeout`; `signal` cancels. Search does not retry a query for the caller.

### Degraded operation

| Condition | Behaviour |
|---|---|
| Clock cannot be trusted | Refuse time-sensitive serving and all changes: `clock-unavailable` |
| IAM unavailable | Protected queries and administration refuse; public policy still serves |
| Settings unqualified | Affected scope refuses: `settings-unavailable` |
| Evidence cannot be recorded where required | Refuse the protected change or disclosure: `audit-unavailable` |
| One source fails, others safe | `partial`; a source older than freshness but within allowance, with current access established, is `stale` |
| Protection unavailable | No cursors are issued or accepted; dependent writes refuse |
| Database unavailable | `provider-unavailable`; nothing is reported accepted |
| Cache, diagnostics or event transport fails | Direct retrieval; bounded local counters; events stay pending |

### Capacity and limits

Per request: 512 characters of text, 20 terms, 10 filters of at most 20 values, 5 sorts, 5 facets, page 20 (maximum 100), 1,000 results per cursor journey, 32 KiB request. Exports: 1,000 records a chunk, 100,000 rows or 100 MiB a job. Excess is `limit-exceeded`; a full instance answers `throttled` or `capacity-exceeded` without unbounded queueing, and reserves capacity for withdrawals and recovery.

Targets under the reference load (1 million variants in 10 tenants plus public content, 20 concurrent callers, 10 lexical queries a second, 100 changes a minute): p95 lexical 500 ms, suggestions 300 ms, protected 750 ms, hybrid 1.5 s; p99 lexical 2 s; 95% of changes discoverable in 60 s and all in 5 minutes; accepted suppression effective within 5 s; purge within 24 hours; service restored in 4 hours and full index in 8; 99.9% monthly availability excluding declared maintenance and owner or provider outages. Relevance: nDCG@10 ≥ 0.80 lexical, semantic and hybrid no worse than lexical, approximate recall@20 ≥ 0.90. Targets never justify weakening access or integrity.

## Errors

`searchErrorCatalogue` is an Error Normalisation catalogue (`schemaVersion 1`, `source 'search'`, `revision '1'`). For each row the input code is the suffix, and code and message key are `search.error.<suffix>`. Unknown raw errors become `internal`. Rejection happens before any change unless stated.

| Suffix | Category | Retry | Meaning and recovery |
|---|---|---|---|
| `invalid-request`, `invalid-filter`, `limit-exceeded` | invalid | no | Correct the input |
| `incompatible-contract`, `unsafe-source` | invalid | no | Source schema, mapping, rights or disclosure unacceptable; the source owner corrects |
| `unauthenticated` | unauthenticated | conditional | Sign in |
| `forbidden`, `insufficient-assurance` | forbidden | conditional | Obtain authority or step up |
| `not-found` | not_found | no | Nothing visible matches |
| `revision-conflict`, `idempotency-conflict`, `invalid-state` | conflict | conditional | Reload and reconcile |
| `cursor-invalid` | conflict | conditional | Restart the query |
| `job-cancelled` | conflict | no | Cancelled at a checkpoint; committed effects remain |
| `source-gap`, `stale-source` | unavailable | conditional | Reconcile the source |
| `policy-unavailable`, `source-unavailable`, `provider-unavailable`, `clock-unavailable`, `settings-unavailable`, `audit-unavailable` | unavailable | conditional | Restore the dependency |
| `timeout` | unavailable | conditional | A read failed, or a write is uncertain: reconcile the same key |
| `outcome-uncertain` | unavailable | unknown | Commitment unknown: reconcile, never a new key |
| `throttled`, `capacity-exceeded` | throttled | conditional | Wait, or an operator adds capacity |
| `integrity-failure` | internal | conditional | Conflicting or corrupt state is quarantined; investigate |
| `internal` | internal | unknown | Unexpected failure |

No error carries provider text, records, stacks or query terms.

## Events, evidence and diagnostics

### Events

```ts
type SearchEvent = { eventId: Uuid; type: SearchEventType; schemaVersion: 1; scope: Scope
  aggregateRef: CanonicalRef /* owner 'search' */; aggregateRevision: number; occurredAt: Instant
  correlationId: Uuid; causationId?: Uuid; data: { state?: string; coverage?: 'complete' | 'partial' | 'stale' | 'unavailable'
    reasonCode?: Token; generationId?: Uuid } }
type SearchEventType = 'search.source.registered' | 'search.source.changed' | 'search.source.state-changed'
  | 'search.generation.activated' | 'search.generation.retired' | 'search.restriction.applied'
  | 'search.restriction.lifted' | 'search.settings.activated' | 'search.export.completed' | 'search.coverage.changed'
```

One event for each committed change, never for each query or token. Events are written with the change, relayed at least once through `relay()` and the `events` port, and kept pending until custody is confirmed. Consumers deduplicate `eventId` and compare `aggregateRevision`. Delivery proves nothing about the consumer's effect.

### Accountable evidence

Through `evidence`, with source `search` and these actions (prefix `search.`): `source.registered`, `source.changed`, `source.enabled`, `source.paused`, `source.disabled`, `source.retired`, `settings.changed`, `index.rebuild-requested`, `generation.activated`, `job.cancelled`, `restriction.applied`, `restriction.lifted`, `export.requested`, `export.delivered`, `access.denied-risk`, `protected-disclosure-risk`, `recovery.intervened`. `searchAuditActions` exports each action's risk and trigger for Audit's event catalogue: the trigger is the committed or refused outcome of the named operation. `source.retired`, `generation.activated`, `restriction.lifted`, `export.requested` and `export.delivered` are critical risk; all others are high. Evidence records actor, action, target, revision, time, authority, reason, correlation and actual outcome, never query terms or content. Where evidence is mandatory and cannot be made durable, the change or disclosure is refused; a safety restriction already applied stays.

### Diagnostics

`diagnostics.submit` receives `DiagnosticFact = { code: string; severity: 'info' | 'warning' | 'error' | 'critical'; operation: string; at: Instant; correlationId: Uuid; sourceId?: Id; durationBucket?: Token; outcome?: Token; category?: ErrorCategory; count?: number }`. Codes (prefix `search.`): `query.completed`, `query.partial`, `query.failed`, `input.rejected`, `source.validation-failed`, `ingest.applied`, `ingest.rejected`, `ingest.gap`, `job.state-changed`, `generation.activation-failed`, `restriction.delayed`, `policy.unavailable`, `provider.degraded`, `capacity.limited`, `recovery.failed`, `export.failed`, `evidence.unavailable`. No terms, snippets, personal details, URLs or credentials. A missing sink never blocks a query.

## Security and ownership

- **Isolation.** Every record carries the installation and, where tenant owned, the true tenant and owning group; database roles and row-level security contain it, but do not replace access decisions. No parentage, tenancy administration, platform role or infrastructure standing grants access. Cross-tenant queries are explicit and checked per tenant.
- **No inference.** Protected sources, items and fields must not show through counts, facets, suggestions, scores, shared ranking statistics, timing, size or cache behaviour.
- **Personal context.** Personal records belong to the personal group; organisation context follows explicit membership and grants.
- **Privacy.** Only registered, approved projections are kept; no query history or personalisation by default; private queries are not logged or stored. Indexes are copies: Search supports source-authorised correction, restriction, erasure and scoped export by owner reference, and reports its local outcome and backup bound. It decides no rights request.
- **Retention.** Withdrawn and expired copies purge within 24 hours; retired generations within 24 hours of cursor expiry; jobs, receipts, checkpoint history and acknowledged events after 30 days; measures 90; export bytes 24 hours; backups 30. Holds and unresolved items keep only the isolated minimum. Suppression records stay until no replay or restore could reintroduce the content.
- **Untrusted input.** Source text, links, metadata and vectors are data, never code or instructions. Links are checked for scheme and origin.
- **Baseline.** OWASP ASVS 5 level 2, level 3 by risk; secrets stay server side with their owner.

| Concern | Owner |
|---|---|
| Source information, publication, item and field access, detail and actions | Source owner |
| Callers, standing, roles and grants | IAM artefacts |
| Projections, index, ranking, suppression of its copies, receipts | Search |
| Restriction, moderation, privacy and legal decisions | Their owners; Search applies qualified instructions |
| Settings values / translations workflow / vocabularies / places | Configuration / Localisation / Metadata / Location |
| Crawler-facing metadata and sitemaps | SEO; Search needs no SEO and SEO none of Search |

## Relationships with other artefacts

| Artefact | Direction and purpose | Interface used | State of the other side |
|---|---|---|---|
| Clock | Search consumes time | `ClockPort` | Published |
| Configuration | Search declares and reads settings | `searchSettingDeclarations`, `settings` port | Published |
| Error Normalisation | Search consumes safe error projection | package | Published target |
| UUID Generator, Cryptographic | Search consumes identifiers, digests, sealed cursors | packages, `protection` | Published |
| IAM Integration, Authorisation | Search consumes caller and decisions | `iam` port | Scoped facet is a published target; the older tenant-only facet is not enough |
| Audit | Search submits evidence | `evidence` | Published target |
| Logging | Search submits diagnostics | `diagnostics` | Published target; host adapter from `DiagnosticFact` |
| Message Queue, Scheduler, Workflow | Optional transport, scheduling, approval | `events`, `tasks`, `approvals` | No Search-specific approval facet is published by Workflow |
| Caching | Optional result cache | `cache` | No Search cache handle is published |
| UI, Theme Manager | Optional presentation | components, theme | Theme published; component set not verified |
| Subscription | Publishes approved plan fields and reads receipts; Search does not depend on it | [Subscription facet](#subscription-consumption-facet-v1) | Agreed facet, public sources only |
| Help | Help supplies projections and consumes queries; Search needs neither to run | `createHelpSource`, `query`, `suggest` | See below |
| Publisher, Marketplace, Product, Media and other sources | Supply discovery content | `SearchSourceProvider` | No conforming provider or adapter is published |
| Reporting | May read measures and exports; may ask Search to index its definitions | `status.measures`, `exports` | Its `SearchPort` has no locale or required revision, so no adapter is offered |
| Privacy, Legal Compliance, Moderation | Send qualified instructions | `restrictions.apply` | Their custodian or contribution shapes are not yet mapped to Search |
| Federation, Integrations | Verified remote and external content | source providers | Federation publishes no contract; Integrations no Search facet |
| Metadata, Localisation, Location | Approved terms, variants and places | projection fields and synonym revisions | Supplied through sources |

Help maps its search port onto `query`: `sourceIds`, `text`, `locale`, `pageSize` and `cursor` pass through; `categoryId`, `type` and `contextKey` become registered filters; `matchClass` `exact-reference` is Help's `exact-key`; `stale` is Help's `partial`. Search calls need a host event, and Help's published port passes a reduced caller only, so protected help search needs Help to pass the event; without it only public results are possible. Help's 250 ms target is tighter than Search's 500 ms and needs measurement.

No Search operation calls Help or Reporting. Hosts must reject any optional binding that creates a path back to Search.

## Compatibility and versioning

Compatibility version 1 covers the exports, types, routes, permissions, settings keys, message keys, help topic IDs, event types, error codes and the source contract. Additive optional properties, operations, codes of an existing category and exports are compatible once verified; consumers must ignore unknown response and event properties and treat an unknown `status`, `state` or limitation as not complete. Source providers and requests are validated strictly against the supported `schemaVersion`. Removing or reinterpreting anything, tightening a fixed limit, or changing permission meaning needs compatibility version 2 with a documented migration and a period supporting both; the deprecated member stays working and is named in `CHANGELOG.md`. Index schema or analysis changes build a new generation and never silently reinterpret stored data or cursors. Hosts follow the latest accepted revision and lock it.

## Test substitutes

`@nuxt-layers/search/testing` must work without PostgreSQL or Nuxt. Every value it creates is marked as a substitute, and `composeSearch` refuses marked values when `NODE_ENV` is `production`.

```ts
function createSearchStub(options?: { now?: () => Instant; sources?: SearchSourceProvider[]; publicSourceIds?: Id[]
  decide?(event: unknown, permission: string, sourceId?: Id): 'allow' | 'deny' | 'step-up' | 'unavailable'
  faults?: { operation: string; code: `search.error.${string}` }[] }): Search<unknown>
function createTestPorts(options?: { now?: () => Instant
  decide?(event: unknown, permission: string, sourceId?: Id): 'allow' | 'deny' | 'step-up' | 'unavailable' }):
  Pick<CompositionOptions<unknown>, 'clock' | 'iam' | 'workload' | 'settings' | 'evidence' | 'protection'>  // for use with a disposable database
function createMemorySource(options: { sourceId: Id; projections: Projection[]; protected?: boolean }): SearchSourceProvider & {
  upsert(projection: Projection): void; withdraw(type: Id, id: Id): void; gap(): void }
function runSourceConformance(provider: SearchSourceProvider, input: { sourceId: Id; collection: Id; scope: Scope }):
  Promise<{ passed: boolean; failures: { rule: string; detail: string }[] }>
```

A conforming stub or mock implements the same types, validation, limits, codes and state transitions. It may match simply, but it orders by `matchClass` in the order listed with the tie-break above, applies access before matching, never invents a score, and reports `complete` only when every selected source is. Its default `decide` denies everything except public sources. Consumers must not depend on its ranking or timing. Stub results are never evidence of real behaviour.

## Consumer obligations

- Call with the real host context; never build caller, tenant or assurance from request fields.
- Handle every `status` and error; do not treat `partial` or `unavailable` as "no results".
- Recheck detail and action permission at the owner; treat hits as candidates, not business facts.
- Keep native browse, exact retrieval and filtering working without Search.
- Do not cache results beyond the request, or log queries and excerpts.
- Use new idempotency keys for new intentions only.
- Source owners keep the [Source contract](#source-contract) rules and publish withdrawals promptly.

## Acceptance

An implementation must show, with real providers and through this contract alone:

| ID | Outcome |
|---|---|
| SEARCH-A01 | Headless composition within 50 lines, without Federation, AI, specialist engine, UI or Reporting; safe refusal of missing providers; an independent consumer |
| SEARCH-A02 | A real source registers, is validated and builds a consistent snapshot while changing, with no loss or duplication and gap recovery |
| SEARCH-A03 | Withdrawal, expiry, revocation, correction and erasure block disclosure on live, rebuilt, cached, vector, cursor, restored and exported paths |
| SEARCH-A04 | Every query feature behaves alike through typed and HTTP calls, with qualified statuses, language and provenance |
| SEARCH-A05 | No unauthorised item, field, count, facet, suggestion, score, timing, cache, URL or export disclosure across accounts, groups, tenants and installations |
| SEARCH-A06 | Idempotency, concurrency, interruption, cancellation, uncertainty, approval, step-up, atomic activation and safe rollback |
| SEARCH-A07 | Performance, freshness, quota, recovery and relevance targets under the reference load |
| SEARCH-A08 | Each claimed semantic, hybrid, geo or federated mode, including quality, access, rights and degraded behaviour |
| SEARCH-A09 | Error catalogue, diagnostics, evidence, events, measures and exports with separate receipts and no private query data |
| SEARCH-A10 | Selected infrastructure with scoped roles, migrations, ICU, extensions, licences, storage register, recovery, DB-01 and DB-SEARCH-01, and a compatible upgrade |
| SEARCH-A11 | With screens: journeys, protected navigation, accessibility, locale fallback and help |
| SEARCH-A12 | Integrated sources and consumers through public contracts with acyclic calls; fixtures alone are not evidence |

The repository must also supply `examples/minimal-host` within 50 lines and `STORAGE-REGISTER.md` with its implementation.


## Process source cooperation facet (target compatibility 1)

These are additive, server-only, compatibility-1 target projections of this owner's existing public service, not a replacement contract, new runtime dependency on Process, new HTTP route, new permission, alternative owner, or claim of implementation. The source's context and reference types are structural projections; a recipient validates them, does not trust request values or widen scope. The source event identifies the registered workload and current actor/authority independently; authenticate the invoking workload, re-establish current authority, deadline and purpose, validate the exact source, subject, scope, revision and allowed operation using owner-public bindings. Source Scope remains the actual source scope; provider-owned references use their actual context and a separately qualified association to the source; do not fabricate a tenant/group, elevate personal use to installation, or assume scope from identity, a UUID, role, membership or reference. Tenant-wide uses the exact independently verified tenant and authority anchor only; personal uses the permanent group and its actual tenant or null. An optional mode unsupported in the actual scope refuses; mandatory unavailable operations fail closed. Scope, revision, observedAt, validUntil and provenance on verified query results reflect independently qualified current facts; partial, stale, denied or unrepresentable facts do not become confirmed. Safe codes only; no sensitive data or protected existence in refusal. Command UUID is stable, exact input and source fingerprint; same identity and content reconciles original result, conflicting identity refuses, unknown is reconciled before any repeat. Provider implementation owns this projection and native mapping; host only supplies composed owner projection, never access, retry, data or business mappings.

The following projection is supplied by the owner through its composed service, retaining the native target's operations and behaviour.

```ts
export type ProcessSourceScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'tenant'; tenantId: string }
  | { installationId: string; kind: 'group'; tenantId: string; groupId: string }
  | { installationId: string; kind: 'personal'; tenantId: string | null; groupId: string }
export type ProcessSourceRef = { owner: string; type: string; id: string; scope: ProcessSourceScope; revision?: string }
export type ProcessBindingCall<E> = { event: E; scope: ProcessSourceScope; purpose: string; correlationId: string; deadline: string; signal?: AbortSignal }
export type ProcessQualification<T> =
  | { status: 'verified'; value: T; scope: ProcessSourceScope; source: ProcessSourceRef; revision: string; observedAt: string; validUntil: string }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
export type ProcessBindingCommand = { commandId: string; expectedRevision?: string; source: ProcessSourceRef }
export type ProcessBindingReceipt<T> =
  | { status: 'committed'; value: T; receipt: ProcessSourceRef; revision: string }
  | { status: 'pending' | 'unknown'; reconciliation: ProcessSourceRef; code: string }
  | { status: 'refused'; code: string }
export interface ProcessSearchFacet<E> {
  publishProcessProjection(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { resource: ProcessSourceRef; title: string; state: string }): Promise<ProcessBindingReceipt<{ projection: ProcessSourceRef }>>
  withdrawProcessProjection(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { resource: ProcessSourceRef }): Promise<ProcessBindingReceipt<{ resource: ProcessSourceRef }>>
}
```

Use existing source-registration/index-projection for authorised minimal Process definition and instance titles/ref/state. Verify scope and exact source revision, query access at index and current Process permission on opening. Restriction/withdrawal/disposal invalidate projection; late events must not resurrect; stale or unknown not authoritative. No evidence, reason, personal detail, private terms or general full-text engine in Process. If scope cannot be supported, omit discovery, native authorised filtering remains.
