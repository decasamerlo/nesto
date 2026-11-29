# ADR 001: Self-Referential Node Type

Status: accepted

## Context

A list-of-lists app needs to represent nested structures: todos, shopping lists, exercise logs, recipes, ideas. The obvious approach is two distinct types — `List` and `Item` — or a `type` column.

## Decision

A single self-referential `Node` type replaces both. "List-ness" is derived: a node with children renders as a list; a node without children renders as an item. Conversion is automatic — adding a child makes a node a list, removing the last child makes it an item again.

The domain `Node` holds only a `NodeId parentId` value, not object references. "Get children" is an explicit repository call, not a traversable property.

## Consequences

- No polymorphic dispatch or type-checking.
- The domain never solves a graph-loading problem — hierarchy queries stay in the repository.
- All fields persist regardless of list/item state; the UI hides or shows fields based on derived state.
- Hierarchy is stored as an adjacency list (`parent_id`) — lowest complexity at solo/small-friends scale. A closure table and recursive CTEs (`WITH RECURSIVE`) were rejected: the former adds complexity without need, the latter has no Spring Data JPA support.
  — *Narrowed by [ADR 010](010-node-persistence-seam.md): true of Spring Data derived queries, not of `@Query(nativeQuery = true)`.*
- "Has children" is a derived, query-backed check via a repository method, not a stored counter — more correct-by-construction than a manually maintained cache.
- Cycle prevention lives in a domain service, not on `Node` itself — the service receives the new parent's ancestor chain to check. A move closes a cycle exactly when the moving node is its new parent or one of that parent's ancestors, so the chain above the new parent is all the rule needs.
- Ordering is a domain concern: `Node` carries its own `position` field, and a create or a move never puts two siblings on one position; siblings that already share one are ordered by id. Reindexing (shifting siblings when a move places a node among them) is hand-rolled — no `acts_as_list` equivalent in Java. Create appends and delete leaves a gap, so neither shifts anything.
- Move is a single use case, not two: `MoveNodeUseCase(nodeId, newParentId, beforeSiblingId)`, where `beforeSiblingId` is the sibling the node goes before, none for the end, and `newParentId` is none for a move to the roots. "Reorder" is the special case where `newParentId == currentParentId`.

## Amendments

- **2026-08-11** — folded the Node domain-model details into Consequences ([090b5eb](https://github.com/decasamerlo/nesto/commit/090b5eb)).
- **2026-09-15** — narrowed by ADR 010: the recursive-CTE claim holds for Spring Data derived queries only ([#71](https://github.com/decasamerlo/nesto/pull/71)).
- **2026-11-09** — corrected the move's third parameter from `newPosition` to `beforeSiblingId`, and narrowed ordering: siblings already sharing a position are ordered by id, and only a move shifts siblings ([#134](https://github.com/decasamerlo/nesto/pull/134)).
- **2026-11-10** — narrowed the ordering claim from every domain rule to create and move: a restore puts a node back at the position it held, even one a newcomer now holds, an open question in [#104](https://github.com/decasamerlo/nesto/issues/104) ([#137](https://github.com/decasamerlo/nesto/pull/137)).
- **2026-11-29** — narrowed the chain cycle prevention receives from "ancestor/descendant" to the new parent's ancestors, and recorded that a move's `newParentId` is none for a move to the roots, both decided in [#76](https://github.com/decasamerlo/nesto/issues/76) ([#151](https://github.com/decasamerlo/nesto/pull/151)).
