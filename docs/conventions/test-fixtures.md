# Test Fixtures

A fixture decides what an assertion is able to prove. An assertion over a field the fixture never populated is **vacuous**: it passes whether or not the code is correct, and reads exactly like one that means something.

The bar: for every field a test asserts on, name the mutant the fixture would kill. If no mutant comes to mind, that field is unguarded.

Each rule below was found by a mutant that survived a green suite.

## A comparison guards only the fields the fixture populates

`usingRecursiveComparison()` looks like it covers everything. It covers what is there. If every node in a suite is built by a factory that leaves `status` at its default, then a comparison of two such nodes checks the default against itself on that field, in every test, forever.

The failing case: soft delete rebuilds a node to stamp `deletedAt`. Dropping `status` and `completedAt` from that rebuild kept the whole suite green, because the only test asserting "restored to exact prior state" compared nodes that had never carried either field.

**In practice:** a field is guarded when some fixture sets it to something other than its default. Adding a nullable field to an entity therefore means revisiting the fixtures, not only the tests.

## Fields that must stay distinct need distinct values

Two fields holding the same value are indistinguishable, so any code that swaps them compares equal. This matters most for same-typed neighbours — several `Instant`s in a row is the usual case.

The failing case: a fixture built its node with `withStatus(…, NOW)`, and `NOW` was already the creation instant. That left `createdAt`, `updatedAt` and `completedAt` all holding one value, and code feeding the wrong one into the rebuild passed. A different instant killed it.

**In practice:** give each timestamp in a fixture its own value. Some collisions are forced by the code — a mutator that stamps two fields from one argument makes those two equal whatever you pass.

## Name a constant for what it holds

Two kinds of constant, two naming schemes:

| Kind | Name | Example |
| --- | --- | --- |
| A clock reading handed to an operation | ordinal | `repository.softDeleteSubtree(id, LATER)` |
| A pre-existing field value injected into a factory | role | `Node.reconstitute(…, DELETED_AT, DONE, COMPLETED_AT)` |

An operation names the role itself, so a role-named constant says it twice — and starts lying the moment the same value serves a second operation. A positional factory argument names nothing, so there the constant is the only thing telling a reader which slot it fills.

A clock reading resists a role name, because it rarely maps to one field: an instant passed to a creation factory becomes both `createdAt` and `updatedAt`, and one passed to a status transition becomes both `updatedAt` and `completedAt`. Naming it after either is wrong half the time.

**In practice:** a file that builds its state only through operations needs no role-named constants at all. A file that injects state directly needs both kinds, and which is which follows the table. A value an operation sets, handed as its argument, is labelled by the operation, so any fixture constant distinct from the other values in play serves there, whatever role its name gives: `withDueDate(Optional.of(CREATED_AT), LATER)` is a due date at the creation instant.

## A value asserted inside text needs a shape no wording has

`withMessageContaining(id.value())` proves the message names the id only when nothing else in the message can match. An id that is an ordinary word can't prove it: with `NodeId.of("node")`, the template `"node %s not found"` contains `"node"` whether the id is filled in or not.

The failing case: the application layer's rejection tests asserted that the not-found message contained `"absent"` and `"node"`, the two ids' values. A service throwing the fixed message `"node absent or deleted"` kept both green. ULID-shaped ids killed it.

**In practice:** a value asserted with `contains` gets a shape no prose has, such as the ULID `NodeIdTest` uses. Its mutant is a fixed message built from the template's own words.

## Why

A test suite is a claim about what the code may not do. A fixture too sparse to distinguish right from wrong makes that claim vacuous, and the suite still reports green — so nothing tells you. The mutant is what tells you.
