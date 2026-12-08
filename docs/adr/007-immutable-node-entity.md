# ADR 007: Immutable Node Domain Entity

Status: accepted

## Context

`Node` was a mutable entity: `rename()` (now `withName()`) and `changeDescription()` (now `withDescription()`) mutated fields in place.

The repository contract tests pin defensive list copies on read — a naive in-memory impl would hand out the live list, and Java's `List` cannot express immutability. But the snapshot is shallow: a caller holding a read result could call `rename()` (now `withName()`) on it and corrupt stored state without a save. Deep-copying the lists' `Node` elements only makes sense if `Node` itself is immutable.

The mutator surface is about to grow (status transitions, dates, recurrence roll-over, move). Java convention leans mutable (buckpal's `Account`, dddsample-core), and immutable aggregates are a minority pattern (CodelyTV, functional DDD per Wlaschin). The choice needs recording.

## Decision

`Node` is fully immutable. All fields are `final`; the constructor stays private; `create()` is the only factory for new nodes, and a new `reconstitute()` factory rebuilds persisted nodes from explicit timestamps. `withName()` and `withDescription()` return new `Node` instances, stamping a fresh `updatedAt`; when the change is a no-op they return `this` and leave `updatedAt` untouched. All future mutators (move, status transitions, recurrence roll-over) follow the same pure-function shape. Each mutator that changes the node builds its copy through `Node`'s private Lombok builder, `@Builder(toBuilder = true, access = AccessLevel.PRIVATE, builderMethodName = "")` on the private constructor, in its own chain ending `toBuilder()…updatedAt(UpdatedAt.of(now)).build()`, wrapping the bare `Instant now` it takes once per timestamp field it lands in, while `create()` and `reconstitute()` call the constructor. A mutator that sets one field from its argument, leaving aside the `updatedAt` stamp and any field derived from the one it sets, as `withStatus()` derives `completedAt`, is named `with` plus the field, and one that does more takes the verb [`GLOSSARY.md`](../../GLOSSARY.md) gives its operation.

**Untracked is `UNTRACKED`, a value of `Node.Status`, and a node's status is never empty.** `create()` starts a node at `UNTRACKED`, the constructor rejects a `null` status, and so `reconstitute()` does, `getStatus()` returns a `Status`, and `withStatus()` takes one. The enum then names every state of the [glossary](../../GLOSSARY.md)'s transition matrix. [#17](https://github.com/decasamerlo/nesto/issues/17) had made untracked the absence of a status, a `null` field read through an `Optional`, and the commit that built it, [decasamerlo/nesto-backend@4f8e7ef](https://github.com/decasamerlo/nesto-backend/commit/4f8e7ef3338987fe4dcb8bb4fe71e8475f566f3f), turned a fourth constant down because it "would give one state two encodings to normalise at every comparison". With `null` rejected by the constructor, untracked has one encoding, `UNTRACKED`; and #17's reason for the `Optional`, that an accidental `null` costs more on a state-machine target than on free text, argues for no `null` at all. [#141](https://github.com/decasamerlo/nesto/issues/141) reversed it, for readability.

**Every switch over `Status` is a switch expression with no `default`.** javac then fails the compile on a switch that leaves a value out, so a value added later is named at every switch. A switch statement compiles with a value missing and skips it silently, and a `default` hides the missing value from the compiler, which #141 probed with JDK 25.

The repository read methods may return the stored instances directly — no node-level defensive copies are needed. The existing list-level copy contract remains, and the shallow-snapshot caveat disappears by construction. `Node` gets `equals()`/`hashCode()` on `id` only (entity semantics). The write path stays replace-by-id `save()`, with last-write-wins accepted for now — optimistic locking is deferred until a real adapter with concurrent access exists.

## Consequences

- `NodeTest` reshapes: mutation tests assert on the returned instance instead of the receiver; the no-op tests keep their shape (`this` returned, `updatedAt` unchanged).
- The snapshot contract test stays list-only; a node-level snapshot test is no longer expressible (that is the point).
- Persistence, when it arrives, keeps the immutable domain model separate from a mutable persistence model, mapped to/from `Node` via mappers — `reconstitute()` is the mapping target.
- `updatedAt` can never go stale or be forgotten: every state change stamps it inside the pure function.
- Concurrent writes resolve by last-write-wins until a `@Version`-style guard is added with the first real adapter.

## Amendments

- **2026-11-30** — recorded how a mutator builds its copy: through `Node`'s private Lombok builder, in a chain that stamps `updatedAt`, while `create()` and `reconstitute()` call the constructor, decided in [#135](https://github.com/decasamerlo/nesto/issues/135) ([#153](https://github.com/decasamerlo/nesto/pull/153)).
- **2026-12-01** — recorded how a mutator is named: `with` plus the field when it sets one field, the glossary's verb when it does more, so `rename()` and `changeDescription()` became `withName()` and `withDescription()`, decided in [#136](https://github.com/decasamerlo/nesto/issues/136) ([#154](https://github.com/decasamerlo/nesto/pull/154)).
- **2026-12-07** — recorded that untracked is `UNTRACKED`, a value of `Node.Status`, so a node's status is never empty; the empty status #17 chose, and why it lost; and that every switch over `Status` is a switch expression with no `default`, decided in [#141](https://github.com/decasamerlo/nesto/issues/141) ([#155](https://github.com/decasamerlo/nesto/pull/155)).
- **2026-12-08** — corrected the mutator chain to `toBuilder()…updatedAt(UpdatedAt.of(now)).build()`: `Node`'s timestamp fields became the value types `CreatedAt`, `UpdatedAt`, `DeletedAt` and `CompletedAt`, so the builder's setter no longer takes the bare `Instant` the chain passed it, decided in [#94](https://github.com/decasamerlo/nesto/issues/94) ([#157](https://github.com/decasamerlo/nesto/pull/157)).
