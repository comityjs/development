# ADR-038 — Logging Capability Contract and Technology Adapters

> **Provenance:**
> - Canonical owner: comity-development
> - **Accepted:** recorded 2026-11-28, by Comity Core Team decision, reported by the
>   requester in the working session of 2026-11-28 and instructed to be recorded as
>   a formal acceptance. The status changes from **Proposed** to **Accepted**.
>   Accepted **as written**, including D7's clarification of `child()` after an
>   internal failure. **Not supplied, and not invented:** individual approver
>   names, a decision identifier, a meeting reference, a signature, and the date
>   on which the Core Team itself reached its decision — 2026-11-28 is the date of
>   this record.
> - **What acceptance does not do.** It accepts an architectural decision. It does
>   **not** establish that any implementation conforms, does **not** authorize the
>   implementation of `@comity/logger` or of any other work package, does **not**
>   record a human sign-off, and does **not** authorize publication, release, or
>   deployment. Under the B10 responsibility model
>   (`docs/architecture/dependency-remediation-roadmap.md` §8 item 7 and
>   `docs/standards/reviews/dependency-policy-decision-resolution.md` §3), an
>   `Accepted` ADR does **not** automatically authorize implementation of a work
>   package: that requires separate, explicit authorization by the architecture
>   owner.
> - **Update — implementation work package (2026-11-28).** A **separate**
>   implementation work package for `@comity/logger` was subsequently
>   **authorized by the architecture owner**, executed, and **closed**. Its
>   record is in "Implementation work package status" below. This update records
>   that work package's lifecycle only: it **does not** alter the accepted
>   decision text, **does not** change this ADR's `Accepted` status, and **does
>   not** authorize publication, release, or deployment. **2026-11-28 is the
>   date of this record.**

**Status:** Accepted

## Context

Comity provides no logging contract. An application that needs to record
diagnostic information must either call a logging library directly from
application code or invent a local abstraction that no other Comity package can
reuse.

Adopting a logging library directly in the Application layer is a
dependency-direction defect, for the same reason ADR-028 identifies for queue
libraries: the Application becomes bound to one technology's API surface,
level vocabulary, error model, and configuration surface, and replacing the
logging technology then requires rewriting application code.

The gap is already visible in the repository:

- `@comity/development`'s semgrep rule `comity-no-console-log`
  (`packages/semgrep-rules/rules/core-domain-no-crypto.yaml`) instructs Core
  Modules to *"Use the framework's logger abstraction"*. **That abstraction does
  not exist.**
- ADR-022 planned a `Logger` interface (`info`, `error`, `debug`) for
  `@comity/cli` and explicitly rejected *"Concrete logger implementation (pino)
  in Core"* as an architectural violation. The CLI subsequently dropped the
  `Logger` interface entirely rather than resolve it in the wrong layer.

Comity already resolves this class of problem for other technologies:

| Capability  | Core Module            | Technology Adapters                                      |
| ----------- | ---------------------- | -------------------------------------------------------- |
| HTTP        | `@comity/http`         | `@comity/http-hono`, `@comity/http-fetch`                |
| SQL         | `@comity/sql`          | `@comity/sql-kysely`                                     |
| Caching     | `@comity/cache`        | `@comity/cache-kv`, `@comity/cache-redis`                |
| GraphQL     | `@comity/graphql-client` | `@comity/graphql-client-fetch`, `@comity/graphql-client-ws` |
| Markup      | `@comity/html`         | `@comity/html-react`, `@comity/html-preact`              |
| Command line | `@comity/cli`        | `@comity/cli-commander`                                  |
| Job queue   | `@comity/queue`        | `@comity/queue-pg-boss`                                  |

This ADR introduces the equivalent for logging. It is modelled on **ADR-028
(Job Queue Core Module and Technology Adapters)**, the most recent precedent for
adding a Core Module together with its Technology Adapter, and on **ADR-022
(CLI Core Module and Technology Adapter)**, which first rejected a concrete
logger from the Core layer.

### Problem statement

Define a technology-independent logging capability such that:

1. Application code depends on a Comity contract and never on a logging
   library.
2. Any logging technology can be bound by a replaceable Technology Adapter.
3. The contract exposes the minimum surface that every logging technology can
   honour, and does not conceal meaningful differences between them.
4. No logging library and no logging-technology-specific type enters the Core
   Module.
5. The contract does not become an observability framework: it defines logging,
   not metrics, tracing, or distributed observability.

### Verified repository facts

These facts were verified against the Community checkout during preparation of
this ADR. They are recorded because several decisions below depend on them.

- The Community repository contains **54** runtime packages. The `comity.layer`
  distribution is `core` 32, `technology-adapter` 19, `composition` 1,
  `kernel` 1, `primitives` 1, `integration-adapter` 0.
- **No `@comity/logger` package exists.** No identifier named `Logger`,
  `LogLevel`, `LogRecord`, or `LogFields` is declared in any Community package
  source, and no reference to `@comity/logger` exists in any Community package.
- **No Community package declares a logging library.** `pino`, `winston`,
  `bunyan`, and `log4js` appear in no Community `package.json` as a dependency
  or a peer dependency.
- `development/packages/schemas/src/constants.ts` defines exactly six runtime
  layers — `primitives`, `kernel`, `composition`, `core`,
  `technology-adapter`, `integration-adapter` — and the package-metadata schema
  restricts `@comity/*` packages to that set. `integration-adapter` is currently
  used by no package.
- `layering-policy.md` §5 states: *"Observability MUST NOT be embedded in the
  Kernel… Tracing, metrics, and logging are integration concerns — not core
  semantics."*
- `modules.md` §10.2 lists *"Observability implementations"* among the
  concerns that must remain Extensions.
- `lifecycle-events.md` §2.3 classifies logging under **Events**, not Hooks.
- ADR-022 records under *"Discarded (architectural violations)"*: *"Concrete
  logger implementation (pino) in Core"*. It records under *"Core Module
  Contract"*: *"`Logger` — minimal interface (info, error, debug)"*.
- The semgrep rule `comity-no-console-log` exists and references a logger
  abstraction that is absent. Its `metadata.standard` points to `coding.md`,
  which contains no logging section.
- `@comity/primitives` already exports `toSafePayload(error: unknown):
  SafeErrorPayload` — an existing `unknown`-accepting normalizer that removes
  the stack trace and cause and sanitizes metadata to JSON-safe values.
- `ErrorMeta` is `Readonly<{ httpStatus?, reason?, cause?, details?,
  context? }>`, where both `details` and `context` are
  `Readonly<Record<string, unknown>>`.
- `public-api.md` §2.1 requires a Core Module root barrel to contain contract
  interfaces and types, and forbids helper functions, setup/wiring types,
  internal implementation details, and adapter-specific code. §3.1 makes the
  `/errors` sub-entrypoint required only *"When the package defines domain
  errors"*. §3.2 forbids `/utils`, `/helpers`, `/shared`, `/internal`, and
  `/lazy`.
- `adapters.md` §13 requires a Technology Adapter to declare every Core Module
  it consumes as a `peerDependency`, and requires `workspace:^` for published
  sibling references (ADR-033).
- The Community root `tsconfig.json` enables `strict` and
  `exactOptionalPropertyTypes: true`.
- The highest existing ADR number is **ADR-037**. ADR-004, ADR-005, and
  ADR-006 were never created; ADR-023 and ADR-024 were proposals superseded by
  ADR-025. Gaps are not reused. **ADR-038** is therefore the next number.

> **Update (2026-11-28).** These are the facts **as verified during the
> preparation of this ADR**. One of them has since changed: the
> "`@comity/logger` package does not exist" fact no longer holds, because the
> implementation work package authorized after this ADR's acceptance has since
> added `@comity/logger@0.9.0` to the Community repository. The remaining
> facts are unchanged. See "Implementation work package status" below; the
> bullets above are preserved as written.

## Architectural Constraints

This decision is constrained by existing, already-ratified rules. None is
relaxed here.

| Constraint | Source |
| --- | --- |
| Dependencies flow downward only; Core Modules MUST NOT depend on Adapters | `layering-policy.md` §2.2, §2.3 |
| Core Modules MUST NOT depend on other Core Modules unless registered in ADR-008 | `layering-policy.md` §2.2, ADR-008 §Decision 2-5 |
| A Technology Adapter implements exactly **one** Core Module | `adapters.md`, `layering-policy.md` §2.3 |
| A Technology Adapter MUST declare every Core Module it consumes as a `peerDependency` | `adapters.md` §13 |
| Adapters MUST NOT contain business, domain, or module logic | `adapters.md` §2 |
| Observability MUST NOT be embedded in the Kernel | `layering-policy.md` §5 |
| Observability implementations must remain Extensions | `modules.md` §10.2 |
| Core Modules expose contracts; implementations belong to Adapters or Applications | `AGENTS.md` "Contracts vs Implementations" |
| New abstractions are permitted only to enable dependency inversion, enable testability, or replace conditional dispatch with polymorphism | `AGENTS.md` "New Abstraction Criteria" |
| Core Modules MUST NOT use `Date`, `performance`, `crypto`, or `Math.random` except in the documented observational allow-list | `layering-policy.md` §7 |
| The root barrel is the public identity of a package | `public-api.md` §2 |

## Decision

### D1 — Package classification and dependency boundary

`@comity/logger` is a **Core Module** classified as:

```json
"comity": { "layer": "core" }
```

It is a **capability contract**, in the sense ADR-028 §D2 defines: a set of
interfaces and value semantics that Technology Adapters and Applications
implement. It is not a Composition Module and therefore does not satisfy
`ModuleMeta`.

| Aspect | Decision |
| --- | --- |
| `dependencies` | none |
| `peerDependencies` | none |
| `@comity/primitives` | excluded |
| `@comity/kernel` | excluded |
| `@comity/composition` | excluded |
| Other Core Modules | excluded — no Core-to-Core edge |
| `./setup` subpath | excluded |
| Logging libraries | excluded |
| OpenTelemetry SDK or types | excluded |
| `node:*` runtime imports | excluded |
| Runtime code | excluded — types and interfaces only |

**Rationale.** The package has no dependency on `@comity/primitives` because
the contract it defines needs nothing from the Primitives layer: `LogLevel` is
a plain string-literal union, `LogFields` is a plain readonly record, and
`LogRecord` and `Logger` are plain interfaces. Declaring the dependency would
create an edge with no consumer.

Excluding `@comity/composition` follows ADR-028 §D1 and §D2. A module
descriptor would require a DI token and a `ModuleMeta` dependency on
`@comity/composition`; no requirement of this decision justifies either.

**Consequence.** No Core-to-Core dependency is introduced, so no ADR-008
register entry is required and ADR-008 §Decision 5 is not triggered.

**Ownership.** `@comity/logger` is a runtime package and is implemented in the
Community repository. This ADR governs the contract, not the implementation,
which is authorised separately.

### D2 — The public contract

The Core Module exposes exactly four public symbols from its root barrel:

```ts
/**
 * Log severity levels.
 */
export type LogLevel = "trace" | "debug" | "info" | "warn" | "error";

/**
 * Structured fields carried by a log record.
 */
export type LogFields = Readonly<Record<string, unknown>>;

/**
 * A single structured log record.
 */
export interface LogRecord {
  /** Severity of the record. */
  readonly level: LogLevel;

  /** Human-readable message. */
  readonly message: string;

  /** Optional structured fields. */
  readonly fields?: LogFields;

  /** Optional error value. */
  readonly error?: unknown;
}

/**
 * Technology-independent logging contract.
 */
export interface Logger {
  /** Emit a structured log record. */
  log(record: LogRecord): void;

  /** Emit a trace-level message. */
  trace(message: string, fields?: LogFields): void;

  /** Emit a debug-level message. */
  debug(message: string, fields?: LogFields): void;

  /** Emit an info-level message. */
  info(message: string, fields?: LogFields): void;

  /** Emit a warn-level message. */
  warn(message: string, fields?: LogFields): void;

  /** Emit an error-level message. */
  error(message: string, fields?: LogFields): void;

  /** Create a child logger carrying the supplied bindings. */
  child(bindings: LogFields): Logger;
}
```

**Compatibility verification.** The shape was checked against the conventions
in use in the Community repository. No incompatible element was found; no
signature was changed.

| Element | Verification |
| --- | --- |
| `LogLevel` as a `type` alias over a string-literal union | Matches `HttpMethod`, `KernelLifecycleState`, `CoreErrorReason` |
| `LogFields` as `Readonly<Record<string, unknown>>` | Matches `ErrorMeta.details`, `SafeErrorPayload.context`, `SqlClientOptions.context`, `Route.meta` |
| `LogRecord` and `Logger` as `interface` declarations | Matches the house rule that `interface` is used for object shapes and `type` for unions and function types (`HttpRequest`, `EventBus`, `DiContainer`) |
| `readonly` on every property | Matches every contract interface in the framework |
| `message: string` rather than a message object | Matches the framework's preference for explicit scalar parameters over wrapper objects; a wrapper would add an abstraction no logging technology requires |
| Root barrel containing only contract types | Satisfies `public-api.md` §2.1; the barrel contains no helper function, wiring type, or implementation detail |
| No `/errors` sub-entrypoint | `public-api.md` §3.1 requires `/errors` only when the package defines domain errors; this package defines none (D8) |
| No `./setup` sub-entrypoint | D1 |

**Type-level notes.**

- `exactOptionalPropertyTypes: true` is enabled in the Community `tsconfig.json`.
  `fields?: LogFields` and `error?: unknown` are therefore *optional
  properties*: absence is expressed by omitting the key, not by passing
  `undefined` explicitly. This matches the rest of the framework's contracts,
  such as `ErrorMeta` and `HttpRequest`, and requires no deviation.
- `unknown` is the correct top type for `error`. Every value is assignable to
  it, it constrains no implementation, and it does not require the caller to
  narrow. Because `unknown` admits `undefined` as a value while the property
  is optional, the optionality of the property is the only expression of
  absence — which is the intent.

**Formatting note.** The illustrative snippets above use double quotes, which
is the Community Prettier configuration (`singleQuote: false`). This is a
formatting alignment only and changes no semantics.

### D3 — Log levels

The contract defines exactly five levels: `trace`, `debug`, `info`, `warn`,
`error`.

- The set is closed. There is no `fatal`, no custom level, and no configurable
  level registry.
- The set is sufficient: every mainstream logging technology supports these
  five, and they map one-to-one onto the conventional severity ordering.
- The contract defines **no** numeric severity, no ordering, and no threshold.
  A level is an opaque tag. An implementation MAY define an ordering for its
  own filtering, but that ordering is not part of the contract.

**Rationale.** A configurable level registry would require the contract to
define ordering, comparison, and configuration semantics — a policy surface in
a mechanism package. The framework has no demonstrated requirement for it.

**Consequence.** An implementation MUST NOT synthesise a level outside this
set. In particular, an implementation whose technology provides a sixth level
(for example Pino's `fatal`) MUST NOT emit it through the Comity contract; it
may remain reachable through that implementation's own technology-specific
surface.

### D4 — Fields and records

`LogFields` is a generic, closed-key-free bag of `unknown` values. The
contract:

- prescribes **no** field names — not `tenantId`, `requestId`,
  `correlationId`, `traceId`, or `spanId`, and not any other;
- requires **no** nesting depth, value type, or serializability;
- treats field values as opaque. An implementation MUST NOT interpret them.

Trace and span identifiers are ordinary application-supplied fields. An
application that participates in tracing supplies them as fields; the contract
neither knows nor requires that they exist.

**Rationale.** Prescribing field names would bind the contract to a specific
observability vocabulary and make it impossible to add a field without a
contract change. The framework's own free-form bags (`ErrorMeta.details`,
`SafeErrorPayload.context`) are equally unprescribed.

**Naming note.** Elsewhere in the framework, `fields` denotes *field
selection* — for example `CatalogRepositoryContext.fields` — whereas
free-form diagnostic bags are named `context` or `meta`. `LogFields` is a
deliberate, narrow use of the word in the logging domain, and the distinct
meaning is recorded here so that it is not later read as a selection type.

### D5 — The `error` channel

`LogRecord.error` is a distinct property, separate from `fields`, typed
`unknown`.

- The contract requires **no** particular error type. It does not require
  `Error`, does not require `BaseError`, and does not require any Comity
  subtype.
- The contract creates **no** logging-specific error abstraction. The
  framework's error model is unchanged by this decision.
- The error value is **not** merged into `fields`. A field named `error` and
  the error channel remain distinguishable.

**Rationale.** A separate channel lets an implementation route the error to a
technology-native error slot and apply error-specific serialization, without
guessing which field key holds the error. Embedding the error in `fields` would
make that key a de-facto reserved word — an implicit contract that the type
does not express, and the same defect that D4 rejects for other field names.

**Relationship to the existing error model.** `@comity/primitives` already
exports `toSafePayload(error: unknown): SafeErrorPayload`, which strips the
stack trace and cause and sanitizes metadata to JSON-safe values. That
function serves **transport-bound** error projections, such as event payloads.
A log record is a different surface: a local diagnostic record is where a stack
trace conventionally belongs. The two are therefore complementary and are not
substitutes for one another. An implementation MAY enrich a Comity `BaseError`
with its `code` and `meta.reason`; the contract neither requires nor forbids
it.

**Serialization.** The contract imposes no serialization rule on the error
value or on any field value. `unknown` means arbitrary, including values that
are not serializable. The obligation to tolerate such values is placed on
implementations by D7 and D9.

### D6 — Child bindings, inheritance, and precedence

`child(bindings)` returns a new `Logger` that carries the supplied bindings.

**Scope.** The semantics below govern normal child creation. When an internal
failure prevents normal child creation, D7's fallback rules apply instead, and
the bindings requested in that call are not guaranteed to be carried.

Normative semantics:

1. **Bindings apply to subsequent records.** Every record emitted through the
   child carries them.
2. **Child creation does not mutate its parent.** The parent and the child are
   independent; the parent's own bindings and output are unchanged.
3. **Nested children inherit their ancestors' bindings.**
4. **Collision precedence is `parent bindings < child bindings < record
   fields`.** Between two binding sets, the nearest (most recently created)
   child wins. A record field always wins over any binding.
5. **Bindings do not apply retroactively.** Records already emitted are
   unaffected.
6. **There is no ambient context.** `child` returns a value; it does not
   install process- or async-scoped state. The contract defines no context
   manager and no implicit propagation. An implementation MAY use an ambient
   mechanism internally, but the contract neither exposes nor depends on it.
7. **`child({})` is well-defined.** It returns a logger with the parent's
   semantics. An implementation MAY return the parent instance.

**Rationale for the precedence.** The rule is stated as *"explicit beats
ambient; nearer beats farther"*. A record field is the most specific and most
intentional expression of context at the call site, so it MUST NOT be silently
overwritten by an ambient binding. Between bindings, the nearest scope is the
more specific one. The rule is total, deterministic, and identical across
implementations.

**Rationale for keeping the semantics implementation-independent.** The
precedence is defined by the contract rather than inherited from a particular
logging technology. An implementation whose technology merges bindings in a
different order MUST invert it to honour this rule.

### D7 — Best-effort semantics; implementations MUST NOT throw

The contract is **best-effort**. It makes no guarantee of persistence,
delivery, durability, ordering across processes, or observability of internal
failures.

Normative obligations on implementations:

1. **No logging method and no `child()` call may throw.** A diagnostic path
   MUST NOT become a failure path in application execution.
2. **No logging method may reject or return a failure.** Every logging method
   returns `void`; `child()` returns a `Logger`.
3. A failure inside an implementation — a serialization failure, a transport
   failure, or an internal defect — MUST be contained within the
   implementation. It MUST NOT surface to the caller.
4. An implementation MUST NOT alter application control flow, including by
   throwing, by returning a failure, or by mutating caller-owned state.

**`child()` after an internal failure.** `child()` is subject to the same
prohibitions as every other method, so it has no failure channel of its own.
It has exactly one permitted outcome: it returns a `Logger`.

5. **`child()` MUST return a usable `Logger` in every case.** When an internal
   failure prevents normal child creation, the implementation MUST still return
   a `Logger`, and that logger MUST satisfy the same public `Logger` contract —
   `log`, all five level methods, and `child`. The caller may therefore
   continue to use it without a null check, a type assertion, or a
   try/catch.
6. **The fallback MUST NOT mutate the parent and MUST NOT introduce ambient or
   global state.** It is an ordinary value returned to the caller, with the
   same properties as any other logger: the parent logger is not mutated, and
   no process-, thread-, or async-scoped state is introduced.
7. **The degradation applies only to the failure path.** When normal child
   creation succeeds, D6's semantics hold in full, and an implementation MUST
   NOT substitute a degraded logger for a successful one.
8. **After a failure, the contract CANNOT guarantee that the requested bindings
   are carried.** The requested bindings are applied by normal child creation;
   if that step fails, the implementation MAY apply them if it can do so
   safely, and MAY omit them if it cannot. It MUST NOT represent the returned
   logger as carrying bindings it does not carry, and it MUST NOT signal the
   degradation by any other means — in particular, it MUST NOT throw and MUST
   NOT return a failure. The degradation is observable only in the records the
   returned logger emits.
9. **The fallback is implementation-specific and internal.** The contract does
   not prescribe how it is produced; an internal fallback implementation or any
   other implementation-specific mechanism is equally acceptable. It MUST NOT
   introduce a public fallback class, an additional contract symbol, or any
   other public API element, and the base contract remains the four symbols
   fixed by D2.

**Rationale.** A logging call sits on the ordinary execution path of an
application. A logger that can throw turns any diagnostic call into a latent
failure source, and one that can reject couples the caller's control flow to a
diagnostic concern. The framework's observer convention already requires this
posture for observability hooks — `sql`'s observability documentation states
that the hooks *"must never throw"* and *"must never alter control flow"* — and
the same posture is required here.

**Non-guarantees, stated explicitly.** The contract guarantees none of:

- that a record reaches any destination;
- that a record reaches a destination exactly once;
- that records are ordered relative to one another;
- that a record survives process termination;
- that a failed write is reported anywhere;
- that the bindings requested in a `child()` call are carried by the returned
  logger when normal child creation failed;
- that an implementation's internal failures are observable.

An implementation MAY provide stronger guarantees, and MUST document them on
its own surface. They are not portable, and application code MUST NOT rely on
them.

### D8 — Deliberate exclusions from the base contract

The base contract defines **none** of the following. Each exclusion is
recorded with its reason, so that re-adding one is a deliberate decision
rather than an omission.

| Excluded | Reason |
| --- | --- |
| Timestamps or timestamp generation | `layering-policy.md` §7.3 places `Date.now()` on an explicit allow-list and requires architectural review to extend it; the transport already owns time |
| A DI token or a `./setup` entry point | ADR-028 §D1/D2 — a capability contract with no Composition Module needs neither; no requirement of this decision justifies a module descriptor |
| A no-op logger implementation | The Core Module is types-only; a default implementation is runtime surface with no demonstrated consumer |
| A `LogEnricher` abstraction | D4 — trace, span, and other ambient context are ordinary fields; a second mechanism for adding fields is not justified by a demonstrated interoperability need |
| OpenTelemetry integration or SDK types | D4 and the exclusion of infrastructure from the Core Module |
| Runtime helpers, factories, base classes, or abstract classes | `public-api.md` §2.1; `AGENTS.md` "New Abstraction Criteria" |
| A logging-specific error class | D5 — the framework's error model is unchanged |
| Metrics, tracing APIs, or distributed observability | `layering-policy.md` §5; `modules.md` §10.2 |
| HTTP request/response abstractions or framework middleware | The contract is transport-agnostic |
| Global logger registries, singletons, service locators, or ambient application state | The contract is a value, resolved and supplied by the Application |
| Dependency-injection containers | The contract is injected into a container, and does not provide one |
| Environment-variable configuration | Configuration is Application-owned (`configuration.md`) |
| Transports, sinks, formatting, serialization policy, file rotation | Implementation concerns |
| Redaction and sampling policies | Implementation or Application concerns |
| Buffering, flushing, and async delivery guarantees | A flush surface would imply durability guarantees the contract explicitly does not make (D7) |
| Retry mechanisms | Implementation concerns |
| Domain-specific logging events | The contract is domain-neutral |

### D9 — Technology Adapter responsibilities

A Technology Adapter for this contract — provisionally `@comity/logger-pino` —
is classified as:

```json
"comity": { "layer": "technology-adapter", "implements": "@comity/logger" }
```

The selection of Pino as the first technology, the ordering of adapters, and
the adapter's implementation are **outside this ADR's scope** and require
separate authorisation. This decision fixes only the boundary.

A conforming Technology Adapter:

1. **MUST** implement the complete `Logger` contract — `log`, all five level
   methods, and `child`.
2. **MUST** depend on `@comity/logger`, declaring it as a `peerDependency`, and
   MUST use `workspace:^` for the sibling reference (ADR-033, `adapters.md`
   §13).
3. **MUST** depend on the logging technology, declared as a `peerDependency`,
   and MUST NOT carry it as a runtime dependency of the adapter.
4. **MUST NOT** leak technology-native types through the `Logger` interface.
   The adapter's own options and configuration are its own public surface, and
   are separate from the Comity contract.
5. **MUST** implement D6's child semantics — non-mutating creation, inherited
   bindings, and `parent bindings < child bindings < record fields` precedence —
   regardless of the underlying technology's own merge order.
6. **MUST** implement D7's best-effort posture: no method throws, no method
   returns a failure, and an internal failure never surfaces to the caller.
   `child()` MUST return a usable `Logger` even when normal child creation
   fails, and that logger MUST satisfy the same public contract.
7. **MUST NOT** drop the error value. Where the technology provides a
   dedicated error slot, the adapter MUST use it; otherwise the adapter MUST
   preserve the value under its own key. A non-`Error` value carried in
   `LogRecord.error` MUST remain observable to the caller of the technology.
8. **MUST NOT** silently discard a non-serializable field or error value; it
   MUST degrade rather than fail.
9. **MUST NOT** define a portable option surface on the Comity contract. Any
   technology-specific option is exposed on the adapter's own surface and
   MUST be documented as non-portable.
10. **MAY** provide timestamps, trace/span correlation, enrichment, redaction,
    sampling, buffering, and transport configuration — internally or on its own
    options surface. These are explicitly outside the Comity contract.

An adapter MAY additionally expose the underlying technology's own instance or
lifecycle controls on its own surface, so that an Application that needs them —
for example process-exit flushing — can reach them without the Comity contract
growing a flush operation.

### D10 — Package versioning and release alignment

This ADR does **not** select an initial version for `@comity/logger`.

Package versioning and release alignment MUST follow the repository's
established Comity conventions, verified against the relevant existing
packages at implementation time. Those conventions include the Changesets
workflow, the `workspace:^` sibling range protocol (ADR-033), the release
review gate (`release-review.md`), and the ADR-033 peer-dependent release
cascade. The implementation change MUST state the chosen version explicitly
and justify it against the then-current Community baseline; it is not decided
here.

## Contract Scope

### In scope — the first version

- the classification of `@comity/logger` as a Core Module, and of
  `@comity/logger-<technology>` packages as Technology Adapters;
- the package and dependency boundaries of the Core Module, including the
  exclusion of `@comity/primitives`, of `@comity/composition`, of logging
  libraries, of OpenTelemetry, and of a `./setup` subpath;
- the public contract: `LogLevel`, `LogFields`, `LogRecord`, `Logger`;
- the closed five-level set;
- the generic, unprescribed nature of field names;
- the separate `error` channel and its `unknown` type;
- child binding inheritance, non-mutation, and the
  `parent bindings < child bindings < record fields` precedence;
- the best-effort posture and the prohibition on throwing;
- the exclusions in D8;
- the responsibilities and boundary of a conforming Technology Adapter;
- the fact that the Pino adapter is out of scope.

### Out of scope — explicitly excluded

- the implementation of `@comity/logger` in any repository;
- the selection, ordering, or implementation of any Technology Adapter,
  including `@comity/logger-pino`;
- any dependency-injection token, module descriptor, or `./setup` surface;
- timestamps, enrichment, OpenTelemetry integration, metrics, or tracing;
- redaction, sampling, buffering, flushing, transport, and formatting
  policies;
- adoption of the contract by any existing Core Module, Application, or
  Enterprise package — each such adoption creates a Core-to-Core edge and
  requires its own ADR-008 register entry where applicable;
- a no-op or default logger implementation;
- changes to the existing error model, to `errors.md`, or to `coding.md`;
- any change to tooling, schemas, or validation rules.

## Rejected Alternatives

### A1 — Placing the contract in `@comity/primitives` or `@comity/kernel`

**Rejected.** `layering-policy.md` §5 forbids embedding observability in the
Kernel, and `modules.md` §10.2 requires observability implementations to remain
Extensions. The Primitives layer holds exactly one package, and a second
Primitives-layer package would blur that model. A contract consumed by
arbitrary Core Modules, adapters, and Applications sits above the Kernel as a
Core Module.

### A2 — A Composition Module descriptor with a `./setup` subpath and a DI token

**Rejected.** ADR-028 §D1 and §D2 established that a capability contract whose
realization is an Application-owned factory call needs no `ModuleMeta` and no
DI token, and that adding one would introduce an unjustified
`@comity/composition` dependency. The `Logger` contract is an ordinary value
that an Application resolves and supplies; it does not need to be registered by
the kernel. `createToken` from `@comity/kernel` is available to an Application
that wants type-safe resolution, without the Core Module depending on it.

### A3 — A timestamp on `LogRecord`

**Rejected.** `layering-policy.md` §7.3 requires architectural review and a
policy update to add a package to the `Date.now()` allow-list, and
`Instant.now()` is allow-listed only for `@comity/primitives`. A timestamp
would also constrain the transport: it is the transport that owns time, and
each technology supplies its own representation. Excluding it keeps the
Core Module dependency-free.

### A4 — A base `LogEnricher` abstraction

**Rejected.** The capability it would provide — adding ambient context such as
trace and span identifiers — is already expressible as ordinary fields and
child bindings (D4). A second, parallel mechanism for adding fields would be
an abstraction created without a demonstrated interoperability need, which
`AGENTS.md` "New Abstraction Criteria" forbids. An adapter MAY offer
enrichment on its own surface (D9, requirement 10). If a second adapter later
requires a shared enrichment type, promoting it to the Core Module is a
separate decision.

### A5 — A no-op logger in the Core Module

**Rejected.** It would give a types-only Core Module runtime surface with no
demonstrated consumer, and would make the package's public identity ambiguous
under `public-api.md` §2.1. An Application that needs a null logger can supply
one, or can depend on an adapter that provides one.

### A6 — Requiring `Error` or `BaseError` for the error channel

**Rejected.** It would constrain callers to a type the framework does not own
at the catch site. A caught value is `unknown` in TypeScript, and forcing a
conversion at every call site would move error handling into the diagnostic
path. `unknown` accepts every value and requires no narrowing. The framework's
existing `toSafePayload(error: unknown)` already demonstrates the house
preference for accepting `unknown` at a boundary.

### A7 — Carrying the error inside `fields`

**Rejected.** It would make the field key `error` a de-facto reserved word
that the type does not express, prevent an implementation from applying
error-specific serialization, and reproduce the defect D4 rejects for all
other field names.

### A8 — A message-object abstraction instead of `message: string`

**Rejected.** It would add a wrapper type that no logging technology requires,
and would make the ergonomic call site more verbose for no benefit. A scalar
`message` matches the framework's preference for explicit scalar parameters.

### A9 — Prescribing reserved field names

**Rejected.** Prescribing `tenantId`, `requestId`, `correlationId`,
`traceId`, or `spanId` would bind the contract to one observability vocabulary
and make every additional field a contract change. D4 keeps the bag generic.

### A10 — Deferring the decision until a consumer exists

**Rejected.** The repository already contains a rule that instructs Core
Modules to use a logger abstraction that does not exist, and a prior ADR that
planned a `Logger` and then discarded it without replacing it. The contract is
small, entirely additive, and introduces no dependency edge. Deferral leaves
the dangling reference in place and invites each consumer to invent its own
local abstraction — the exact fragmentation ADR-028 identifies for queues.

## Consequences

**Positive**

- Application code depends on a Comity contract and stays independent of any
  logging library.
- Logging technology becomes replaceable without touching Application code,
  as HTTP, SQL, caching, GraphQL, rendering, CLI, and queues already are.
- The Core Module acquires no dependency, no runtime code, no infrastructure
  initialization, and no Core-to-Core edge.
- No ADR-008 register change is required.
- The contract states its non-guarantees explicitly, so differences between
  logging technologies surface as documented adapter behaviour rather than as
  silent semantic change.
- The `comity-no-console-log` rule gains the referent it already assumes.
- Child binding precedence is defined by the contract, not inherited from the
  first adapter, so it does not become a technology's semantics by accident.

**Negative / trade-offs**

- The Application must perform wiring a module descriptor would have
  automated: constructing the logger and supplying it to whatever consumes it.
- The first version is deliberately small. Per-record correlation identifiers,
  timestamps, and enrichment are not expressible through the portable contract
  except as ordinary fields and child bindings.
- An implementation whose technology merges bindings differently must invert it
  to honour D6.
- A logger that MUST NOT throw has to decide what to do with an
  unserializable value, and the choice is invisible to the caller. The
  alternative — surfacing the failure — was rejected in D7.
- The contract says nothing about where records go, so an Application that
  needs delivery guarantees must read the adapter's own documentation.

## Risks and Limitations

| # | Risk | Mitigation recorded by this ADR |
| --- | --- | --- |
| 1 | The contract is shaped by one technology and becomes a false common denominator | Only the capabilities every logging technology can honour are contracted; technology-specific capability stays on the adapter's own surface (D9, requirement 9) |
| 2 | A concrete logger ends up in the Core layer, repeating ADR-022's discarded design | D1 excludes runtime code and logging libraries; D9 places every implementation in a Technology Adapter |
| 3 | The contract is read as guaranteeing delivery, durability, or ordering | D7 enumerates the non-guarantees explicitly and forbids implementations from throwing |
| 4 | `error` is silently dropped for non-`Error` values by an adapter | D9 requirement 7 requires preservation; D5 requires a separate channel so the adapter need not guess a field key |
| 5 | Child binding precedence diverges between adapters | D6 fixes the precedence in the contract and D9 requirement 5 obliges every adapter to honour it regardless of its technology's merge order |
| 6 | A timestamp is added later without the allow-list review | D8 records the exclusion and its reason; the §7.3 review requirement applies to any later addition |
| 7 | The `comity-no-console-log` rule is treated as satisfied while Core Modules still call `console.log` | The rule's `metadata.standard` points to `coding.md`, which has no logging section; aligning that reference is a separate standards change and is out of scope here |
| 8 | An existing Core Module adopts the contract and creates an unregistered Core-to-Core edge | Adoption is explicitly out of scope and requires its own ADR-008 register entry where applicable |
| 9 | The contract is extended into an observability framework | D8 and the out-of-scope list bound the contract; each addition requires a new decision |
| 10 | `fields` is read as field selection, matching its use elsewhere in the framework | D4 records the distinct meaning of `LogFields` |
| 11 | A degraded fallback is used on the normal path, so bindings silently stop being applied | D7 requires the degradation to apply only to the failure path, and the adapter's test suite MUST cover the fallback path |

**Known limitations of this ADR**

- It does not select the first adapter technology; that is a separate decision.
- It does not fix the exact JSDoc wording of each exported symbol, nor the
  internal file layout of the package; both are implementation details.
- It does not decide the package's initial version (D10).
- It does not decide how any consumer obtains a `Logger` instance.
- It does not align the `comity-no-console-log` rule's `standard` reference in
  `coding.md`; that is a separate standards change.

## Testing and Migration Implications

**Testing.** Per `testing.md`:

- **Core Module.** The package has no runtime behaviour, so it has no
  behavioural tests. Its tests are public-surface and type-conformance tests:
  the root barrel exports no runtime value; the manifest declares exactly the
  intended export subpaths; the level union accepts exactly the five levels and
  rejects any other; `LogFields` accepts arbitrary values and rejects
  non-object inputs; `LogRecord` accepts an `Error`, a string, `null`, and a
  plain object in `error`, and rejects a missing `level` or `message`;
  `child` returns a `Logger`; and a hand-written implementation satisfies
  `Logger` structurally, proving that no base class or helper is required.
- **Technology Adapter.** Integration tests against the real logging
  technology, never mocks (`testing.md` §3.3). The adapter's suite MUST cover:
  level mapping for all five levels; the absence of a sixth emitted level; the
  shape and argument order of the ergonomic methods; the preservation of an
  `Error` and of a non-`Error` error value; child binding inheritance,
  non-mutation, and the `parent bindings < child bindings < record fields`
  precedence; tolerance of a non-serializable field value without throwing; the
  return of a usable `Logger` from `child()` after a simulated internal
  failure; and the absence of technology-native types in the Comity-facing
  public surface.
- A reusable conformance suite for adapters is desirable but MUST NOT become a
  public subpath of `@comity/logger`, because `public-api.md` forbids
  non-contract helper exports. If it is built, it belongs in development
  tooling or in each adapter's own test tree.

**Migration.** None. The package does not exist; no existing contract, package,
or consumer is modified by this decision.

> **Update (2026-11-28).** This records the position **at acceptance**. The
> package now exists — added by the separately authorized implementation work
> package — and **no migration was required**: the implementation added a new
> Core Module and modified no existing contract, package, or consumer. The
> text above is preserved as written.

## Acceptance status and remaining questions

**Accepted** (recorded 2026-11-28) by Comity Core Team decision (see Provenance).
No architectural question about this ADR's content remains open: the package
classification and dependency boundary (D1), the public contract (D2), the closed
five-level set (D3), the generic field bag (D4), the separate `error` channel
(D5), the child binding semantics and precedence (D6), the best-effort posture
and the `child()` failure fallback (D7), the deliberate exclusions (D8), the
Technology Adapter boundary (D9), and the versioning constraint (D10) are
decided and were confirmed at acceptance.

### Confirmed at acceptance

1. **The ADR is accepted as written**, including D7's clarification of `child()`
   after an internal failure (obligations 5–9): `child()` always returns a usable
   `Logger`; the fallback does not mutate the parent and introduces no ambient or
   global state; degradation applies only to the failure path; the requested
   bindings are **not** guaranteed to be carried after a failure; and the
   fallback is internal and implementation-specific. D6's `**Scope.**` note and
   the D9 requirement 6 extension stand as accepted.
2. **Acceptance authorises no work package.** Under the B10 responsibility model
   (`docs/architecture/dependency-remediation-roadmap.md` §8 item 7 and
   `docs/standards/reviews/dependency-policy-decision-resolution.md` §3), an
   `Accepted` ADR does **not** automatically authorize implementation: each work
   package requires separate, explicit authorization by the architecture owner.
   **No implementation work package for `@comity/logger` is recorded as
   `AUTHORIZED` or `STARTED`**, and no such authorization accompanies this
   acceptance record.

   > **Update (2026-11-28).** This item records the position **at acceptance**.
   > It remains true of the acceptance record itself: acceptance authorized no
   > work package. A **separate** implementation work package for
   > `@comity/logger` was subsequently **authorized by the architecture owner**,
   > executed, and closed — see "Implementation work package status" below. The
   > text above is preserved as written.
3. **The accepted decision text is unchanged by this record.** Only the status and
   the acceptance metadata were added. D1–D10, A1–A10, the Contract Scope, the
   Risks and Limitations, and the Testing and Migration Implications stand
   exactly as recorded above.

### Deferred — explicitly not a prerequisite for acceptance

- The implementation of `@comity/logger` in any repository. It is a separate work
  package requiring its own authorization, and it is out of scope for this ADR
  (see "Scope" above).
- The selection, ordering, and implementation of any Technology Adapter,
  including `@comity/logger-pino` (D9).
- The package's initial version and its release schedule (D10). The Changesets
  workflow, the `workspace:^` sibling range protocol (ADR-033), the release review
  gate (`release-review.md`), and the ADR-033 peer-dependent release cascade
  apply to any future release of this package.
- Publication, release, and deployment. No release-owner scope approval and no
  release-execution authorization is given or implied by this record.
- Adoption of the contract by any existing Core Module, Application, or
  Enterprise package. Each adoption creates a Core-to-Core edge and requires its
  own decision and, where applicable, an ADR-008 register entry.
- The alignment of the `comity-no-console-log` rule's `standard` reference in
  `coding.md`; that is a separate standards change.

> **Update (2026-11-28).** Two of the deferred items have moved since
> acceptance; the rest stand:
>
> - **The implementation of `@comity/logger`** was deferred at acceptance and
>   was subsequently **authorized as a separate work package**, executed, and
>   closed — see "Implementation work package status" below. It remains outside
>   this ADR's scope, which is unchanged.
> - **The package's initial version** was deferred at acceptance. As D10
>   requires, the implementation change states the chosen version explicitly and
>   justifies it against the then-current Community baseline: `0.9.0`, following
>   the Community convention that every newly added package starts at `0.9.0`
>   (the baseline observed at implementation time was `media`,
>   `graphql-builder`, `seo`, `storage`, `queue`, `queue-pg-boss` and
>   `sql-drizzle`, all created at `0.9.0`). **The release schedule remains
>   deferred and unapproved.**
>
> **The selection, ordering, and implementation of any Technology Adapter**
> (including `@comity/logger-pino`), **publication, release, and deployment**,
> **adoption of the contract by any existing Core Module, Application, or
> Enterprise package**, and **the `coding.md` standards alignment** remain
> deferred and unauthorized. The bullets above are preserved as written.

## Implementation work package status

This section records the lifecycle of the work package that implements this ADR.
It **does not extend this ADR's scope**: the implementation itself remains
governed by the work package's authorization, not by this ADR (see "Scope"
below), and the decision text of D1–D10 is unaffected.

**Work package:** the `@comity/logger` implementation work package — implement
the contract-only Core Module `@comity/logger` in the **Community** repository,
per this ADR. **Target repository:** Community (`comity-community`).
**Package:** `@comity/logger@0.9.0`. **Architectural classification:** Core
Module. **Scope:** a contract-only package exposing exactly the four public
symbols of D2, with no runtime implementation, no runtime or peer dependency,
and no dependency on any other Comity package.

**No work-package identifier is assigned or recorded.** This work package is
identified by its subject — the `@comity/logger` implementation in Community —
because no identifier was supplied for it and none is invented here. It is
**not** part of the dependency-remediation work-package programme
(`docs/architecture/dependency-remediation-roadmap.md` §2), whose identifiers
(`WP-0`, `WP-A*`, `WP-B`, `WP-C*`, `WP-D*`, `WP-DOC`, `WP-E`) belong to that
programme.

### Status transitions

The B10 responsibility model
(`docs/standards/reviews/dependency-policy-decision-resolution.md` §3) defines
the distinct statuses `NOT AUTHORIZED` → `AUTHORIZED` → `STARTED` → `COMPLETED`
and requires each transition to be recorded separately, with **authorisation not
being evidence of execution or completion**. This work package moved through
them as follows.

| Transition | Status | Record |
| --- | --- | --- |
| Architecture-owner authorization | `AUTHORIZED` | Granted by the architecture owner, as explicitly reported by the requester in the current project conversation (2026-11-28). Scope: the `@comity/logger` implementation in Community only. |
| Execution | `STARTED` | Implementation performed in the Community repository on branch `feature/logger`. |
| Implementation | `COMPLETED` | Implementation and verification complete; evidence below. |
| Governance closure | **closed** | The work package is closed. Closure records completion and authorizes nothing further. |

**What authorization covered.** The implementation of the contract-only
`@comity/logger` package in Community. It did **not** authorize the Pino
adapter, publication, release, deployment, registry operations, the package's
version, the consumption of the contract by any other package, or any standards
change.

**Authorization source.** An explicit confirmation by the architecture owner in
the current project conversation, reported by the requester. **Not supplied, and
not invented:** individual approver names, a decision identifier, a meeting
reference, a signature, or any additional sign-off.

### Repository state of the implementation

The implementation is present in the Community working tree on branch
`feature/logger`, **staged but not committed and not merged**; the Community
`HEAD` is unchanged from the pre-implementation commit. No pull request, merge,
tag, or release exists for this package.

### Implementation evidence

- **Package:** `packages/logger` in the Community repository — `@comity/logger`,
  version `0.9.0`, `comity.layer: "core"`, `type: "module"`, `sideEffects:
  false`.
- **Public surface:** exactly four public symbols — `LogLevel`, `LogFields`,
  `LogRecord`, `Logger` — exported from the root barrel as types only. The
  emitted `dist/index.js` is `export {};`: **no runtime export** and no runtime
  implementation. The emitted declarations reproduce D2 verbatim.
- **Dependency boundary:** no `dependencies`, no `peerDependencies`, no
  `optionalDependencies`; no dependency on any other Comity package, on a
  logging library, or on OpenTelemetry. The only declared dependencies are the
  development dependencies `typescript` and `@types/node`.
- **Documentation:** `README.md`, `docs/overview.md`, and `docs/conventions.md`
  state the D3–D7 semantics, the D8 exclusions, and the best-effort and
  `child()`-fallback obligations an implementation must satisfy.
- **Tests:** `src/__tests__/public-api.test.ts` (public surface, declaration
  output, package metadata, dependency edges) and
  `src/__tests__/contract-types.test-d.ts` (type-level conformance, including
  the five-level union, the generic field bag, the `unknown` error channel, the
  `Logger` signatures, and the `exactOptionalPropertyTypes` behaviour of
  `fields`).
- **Changeset:** `.changeset/add-logger-package.md` (`minor`). It records
  release intent and is **unconsumed**.

### Validation evidence

Validation was performed in the Community repository on the implementation
branch and recorded in the work package's final technical report. It was
**re-verified for this closure record** on 2026-11-28 by running the
package-scoped build and test suite against the current repository state:

- `pnpm build` (in `packages/logger`) — pass; declarations and the empty runtime
  module emitted.
- `pnpm exec vitest run` (in `packages/logger`) — **2 files, 20 tests passed**,
  `Type Errors no errors`.

The full repository suite was **not** re-run for this closure record; the
package-scoped suite was, because the repository state had been staged since the
report was written. The following are **cited from the final technical report**,
not re-executed here:

- `pnpm validate` (Community) — **PASS**, including Package metadata,
  Dependencies (depcruise), Source rules (ESLint), Structural patterns
  (Semgrep), Adapter peers, and Declarations.
- `pnpm validate:packed-surface` (Community) — **PASS**.
- `pnpm build`, `pnpm type-check`, `pnpm test` (229 files; 2,515 tests passed,
  32 skipped; `Type Errors no errors`), `pnpm exec eslint packages/` (0 errors),
  `pnpm normalize:package-json:check`, `pnpm normalize:exports:check`, and `pnpm
  exec prettier --check .` — all pass.

### Work package closure

The `@comity/logger` implementation work package is **closed**. Closure means
that the authorized implementation was executed, verified, and recorded, and
that no further action on this work package is open. It has **no** further
effect on the framework.

**Closure does not imply release readiness or release authorization.** The five
states are distinct and must not be used interchangeably:

1. **ADR acceptance** — this ADR's `Accepted` status established the
   architectural decision. It authorized no implementation.
2. **Work-package authorization** — the architecture owner's explicit
   authorization, above, authorized this implementation. It was not evidence of
   execution or completion.
3. **Implementation completion** — the state of the Community repository,
   evidenced above.
4. **Work-package closure** — this record.
5. **Release readiness and release authorization** — **separate, and not
   granted.** No release-owner scope approval, no release-execution
   authorization, no Changesets version run, no tag, no publication, no
   deployment, and no registry operation has occurred for this package. The
   `minor` changeset is present but **unconsumed**. Under the B10 model the
   **release owner** retains approval authority for release-specific activities;
   that authority has not been exercised. The package is therefore **not
   release-ready**.

### Outstanding items and exclusions — not part of this work package

These are recorded so that closure is not read as their completion. Each remains
open, and **none is reopened, expanded, or authorized by this closure**:

- **`@comity/logger-pino` is not implemented.** The Pino Technology Adapter is
  excluded by this ADR (D9, Scope) and by the work-package scope. It requires
  **its own** work package and its own authorization; **no such work package is
  created, authorized, or started by this closure.**
- **No publication, release, deployment, or registry operation has occurred.**
  The changeset is present but unconsumed.
- **The package is not yet consumed by another package.** Adoption by an
  existing Core Module, Application, or Enterprise package creates a
  Core-to-Core edge and requires its own decision and, where applicable, an
  ADR-008 register entry. It is not authorized here.
- **Future Technology Adapters must comply with this ADR**, including D7's
  best-effort posture and `child()`-fallback obligations: `child()` always
  returns a usable `Logger`; the fallback does not mutate the parent and
  introduces no ambient or global state; degradation is confined to the failure
  path and never substitutes for a successful normal child; the requested
  bindings are not guaranteed after a failure; and the fallback is internal and
  implementation-specific, introducing no public API element. These obligations
  bind adapters; no adapter exists yet.
- **The alignment of the `comity-no-console-log` rule's `standard` reference in
  `coding.md`** remains a separate standards change, as recorded under
  "Deferred" above.

## References

- ADR-008 — Explicit Core Module Composition Exceptions
- ADR-022 — CLI Core Module and Technology Adapter
- ADR-025 — Execution Context Composition via Application-Owned Wiring
- ADR-026 — Architecture Validator Authoritative Classification
- ADR-028 — Job Queue Core Module and Technology Adapters
- ADR-033 — Sibling Dependency Publication and Version Ranges
- `layering-policy.md` — §2.2 Core Modules, §2.3 Adapters, §2.4 Extensions, §5
  Observability Policy, §7 determinism and telemetry exceptions, §8 minimal
  surface, §9 dependency graph rules
- `adapters.md` — adapter responsibilities and boundaries, §13 Core Module
  peer dependency requirement
- `modules.md` — Module Authors, module metadata, §10.2 what cannot be
  promoted
- `errors.md` — `BaseError`, `namespace:reason`, error-explosion rule
- `lifecycle-events.md` — §2.3 Events versus Hooks
- `configuration.md` — configuration ownership
- `public-api.md` — package classification, §2 root barrel rules, §3
  sub-entrypoint rules, §6 concrete implementation rules
- `testing.md` — testing by layer, mock policy
- `architecture-principles.md` — capability versus workflow
- `repository-ownership.md` — ADR and standards ownership
- `release-review.md` — release gate
- `AGENTS.md` — change classification, new abstraction criteria, contracts vs
  implementations, module philosophy
- `CONTRIBUTING.md` — ADR contribution process

## Scope

This ADR governs:

- the classification of `@comity/logger` as a Core Module, and of
  `@comity/logger-<technology>` packages as Technology Adapters;
- the package and dependency boundaries of the Core Module, including the
  exclusion of `@comity/primitives`, of `@comity/composition`, of logging
  libraries, of OpenTelemetry, and of a `./setup` subpath;
- the public contract: `LogLevel`, `LogFields`, `LogRecord`, `Logger`;
- the closed five-level set and the absence of a level registry;
- the generic, unprescribed nature of field names;
- the separate `error` channel, its `unknown` type, and its relationship to the
  existing error model;
- child binding inheritance, non-mutation, and the
  `parent bindings < child bindings < record fields` precedence;
- the best-effort posture, the prohibition on throwing, and the explicit
  non-guarantees;
- the deliberate exclusions in D8;
- the responsibilities and boundary of a conforming Technology Adapter;
- the exclusion of the Pino adapter and of all implementation work.

This ADR does NOT govern:

- the implementation of `@comity/logger` in any repository;
- the selection, ordering, or implementation of any Technology Adapter,
  including `@comity/logger-pino`;
- the package's initial version or its release schedule (D10);
- how any consumer obtains, registers, or supplies a `Logger` instance;
- the internals of any logging technology, or its version support;
- an observability contract for metrics, tracing, or distributed observability;
- the alignment of the `comity-no-console-log` rule's `standard` reference in
  `coding.md`;
- adoption of the contract by any existing package, which requires its own
  decision and, where it creates a Core-to-Core edge, an ADR-008 register
  entry;
- changes to tooling, schemas, validation rules, or any other standard.
