# ADR 007: Immutable Node Domain Entity

Status: accepted

## Context

`Node` was a mutable entity: `rename()` (now `withName()`) and `changeDescription()` (now `withDescription()`) mutated fields in place.

The repository contract tests pin defensive list copies on read — a naive in-memory impl would hand out the live list, and Java's `List` cannot express immutability. But the snapshot is shallow: a caller holding a read result could call `rename()` (now `withName()`) on it and corrupt stored state without a save. Deep-copying the lists' `Node` elements only makes sense if `Node` itself is immutable.

The mutator surface is about to grow (status transitions, dates, recurrence roll-over, move). Java convention leans mutable (buckpal's `Account`, dddsample-core), and immutable aggregates are a minority pattern (CodelyTV, functional DDD per Wlaschin). The choice needs recording.

## Decision

`Node` is fully immutable. All fields are `final`; the constructor stays private; `create()` is the only factory for new nodes, and a new `reconstitute()` factory rebuilds persisted nodes from explicit timestamps. `withName()` and `withDescription()` return new `Node` instances, stamping a fresh `updatedAt`; when the change is a no-op they return `this` and leave `updatedAt` untouched. All future mutators (move, status transitions, recurrence roll-over) follow the same pure-function shape. Each mutator that changes the node builds its copy through `Node`'s private Lombok builder, `@Builder(toBuilder = true, access = AccessLevel.PRIVATE, builderMethodName = "")` on the private constructor, in its own chain ending `toBuilder()…updatedAt(now).build()`, while `create()` and `reconstitute()` call the constructor. A mutator that sets one field from its argument, leaving aside the `updatedAt` stamp and any field derived from the one it sets, as `withStatus()` derives `completedAt`, is named `with` plus the field, and one that does more takes the verb [`GLOSSARY.md`](../../GLOSSARY.md) gives its operation.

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
