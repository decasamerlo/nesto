# Nesto

A personal list-of-lists app for capturing any hierarchical structure (todos, shopping lists, recipes, ideas, exercise logs, diaries) organized as a tree of recursively composable nodes.

## Language

**Node**:
The single domain entity in Nesto. A node has a name and a status, plus an optional description, dates, and recurrence rule, a nullable parent, and a position among its siblings.
_Node mutations_: renaming a node or setting a value it already holds is a no-op; `updatedAt` is stamped only on effective change.
_Avoid_: List, item, task, entry

**NodeId**:
An opaque identifier for a node. Any value is accepted as long as it is present and not blank; the format is never validated, so migrated (non-ULID) ids keep working.
_Avoid_: ID, key

**Root**:
A node with `parentId == null`. A user's top-level view shows all root nodes.
_Avoid_: Workspace, dashboard, home, inbox

**Position**:
An integer that orders siblings. Gaps are allowed, and a create or a move never puts two siblings on one position; siblings that already share one are ordered by id. A node's position is supplied by its creator (the creation use case); the entity itself does not compute or assign it. A new node goes last. A move places a node right before the sibling it names, or last when it names none; it takes a free value between that sibling and the one before it when there is one, and otherwise shifts the shorter run of siblings toward the nearer gap.
_Avoid_: Order, sort index, rank

**Status**:
The lifecycle state every node carries: `UNTRACKED`, `OPEN`, `IN_PROGRESS`, or `DONE`. A new node starts `UNTRACKED`, and a status is never empty. The matrix below is total — every transition is valid and none is ever rejected. Giving an untracked node a status is opt-in: the first mutation jumps straight to the chosen state rather than passing through `OPEN`. Leaving is equally free — a tracked node can return to `UNTRACKED` at any time.

Transition matrix:

```text
FROM \ TO     UNTRACKED  OPEN  IN_PROGRESS  DONE
UNTRACKED         ✓       ✓         ✓        ✓
OPEN              ✓       ✓         ✓        ✓
IN_PROGRESS       ✓       ✓         ✓        ✓
DONE              ✓       ✓         ✓        ✓
```

_Avoid_: State, workflow, phase

**Completion time**:
The instant a node's status became `DONE`, held in `completedAt`. Set on any transition into `DONE` and cleared on any transition out of it, so a node carries at most one completion time and never a stale one. A node that has never been `DONE` has none. No record of past completions is kept anywhere — clearing discards the instant, and nothing else retains it.
_Avoid_: Finished at, closed at, done date

**Due date**:
The instant by which a node is meant to be done, held in `dueDate`. A node carries at most one, and may carry none. It is an instant, not a calendar day: a client that offers a day picker chooses the instant. Any instant is accepted, a past one included, and nothing stores or derives "overdue": a reader compares the due date with its own clock.
_Avoid_: Deadline, due day, expiry

**Recurrence**:
An optional schedule attached to a node. It defines a recurring cycle that periodically resets the node's status to OPEN and recomputes its dates.
_Avoid_: Repeating, schedule, template

**Status summary**:
An aggregate computed from a node's children on each read: counts of DONE, IN_PROGRESS, OPEN, and UNTRACKED nodes. Never stored.
_Avoid_: Roll-up, aggregate status

**Child** / **Parent**:
Relationship terms. A node's children are those nodes whose `parentId` points to it. A node's parent is the node referenced by its `parentId` (always null for roots). "Has children" is a query-backed derived check, not a stored flag.
_Avoid_: Sub-node, descendant

**Ancestor** / **Subtree**:
Transitive relationship terms layered on Child/Parent. A node's ancestors are its parent, that parent's parent, and so on up to the root. A node's subtree is the node itself plus everything below it. Rules are written against the subtree — the collective noun — rather than against a plural relation. A node is never its own ancestor: a move never puts a node under itself or under another node of its own subtree.
_Avoid_: Descendants, offspring, branch, lineage

**Deleted**:
A node is deleted when it carries a `deletedAt` instant. Deletion is soft — nothing is destroyed and there is no purge. Deleting a node stamps its whole subtree with the same instant, skipping any node that already carries one, so a node deleted on its own keeps its original stamp. Every read path excludes deleted nodes; only restore reaches them, through `findDeletedById`. A node may not be created under a deleted parent, or moved under one, and a node whose ancestor is deleted is not restored on its own.
_Avoid_: Removed, archived, inactive, trashed

**Trash**:
The deleted nodes that have no deleted ancestor — each one the restorable unit for its whole subtree. Restoring a node clears its `deletedAt` and that of every node in its subtree carrying the same instant, which returns the subtree to exactly the state it was deleted in while leaving independently deleted nodes deleted. Membership is a derived check, not a stored flag: a node hidden behind a deleted ancestor joins the trash when that ancestor is restored.
_Avoid_: Bin, recycle bin, archive, graveyard
