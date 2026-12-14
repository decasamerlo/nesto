# Coach plan

The handout a coached `feat`/`fix` issue gets, per [AGENTS.md](../../AGENTS.md#coach-mode): a plan the author types from, one step at a time, while the agent runs the checks. #22's handout is the model.

## Where it lives

`.scratch/<issue folder>/coach/`. The issue folder is the one `.scratch/` already holds for the issue, under whatever name it has (`22-due-date/`, `118/`); with none, create `<n>-<slug>/`, the slug two or three words from the issue's title (`22-due-date`). The handout goes in `coach/` alone. The issue's other files (`mutate.py` and its logs, commit and PR drafts, review notes) sit in the issue folder beside it.

## `coach/README.md`

The index the author returns to between steps, in this order:

1. **Header**: the issue, coach mode, and a table of each repo's branch and who types it (the agent on `docs`, the author on `feat`/`fix`). Then the marker line: blocks marked **`← YOU`** are the author's, everything else is complete code.
2. **Status**: one row per step, with its file, its stack layer, and its state. A done step's state carries its evidence: the test count and the mutants killed, linked to the log (`[log](../mutate-step-2.out)`). A step an author's question changed says so (`default flipped here, not in step 3 (R1)`).
3. **Seams under test**: one row per seam, with the test that covers it, what it catches and what it misses. A seam with nothing to miss says so.
4. **Order and why**: one numbered line per step, naming what forces that order (the compiler, a fixture that must guard before a store is written, a stack layer).
5. **Commands**: the single-test run, the module run, and the full build.

## One file per step

`step-<k>-<slug>.md`. Each opens with:

- **What kind of code it holds**: complete code, a skeleton with marked `← YOU` blocks, or both, and which parts carry the concept.
- **Done when**: a command and the result that ends the step (`./gradlew build` green at the current count plus `DueDateTest`'s two).

Then one section per cycle, headed `Cycle <k> — <what it proves>`, with `← YOU` or *(complete code)* in the heading. A cycle names:

- **The red it should show, and why** (`Red: UnsupportedOperationException`). A red for the wrong reason, such as a compile error, is called out.
- **What decides whether the test proves anything**: the two instants that must differ, the fixture field that must be set, the assertion that fits the type (`hasValue`, not `isEqualTo`, on an `Optional`). Traps met on earlier issues are cited by number (#17's trap 1).
- **A test green on arrival**, with the reason it stays: the earlier cycle that already covers it, or the change it guards against. The step's mutant run shows it still guards something.
- **A `← YOU` block**: an empty body plus a comment naming what to build and the constraint that matters, never the code itself.

The step ends with its check command and a hand-back: "tell me when it's green".

## The shape of the steps

- **Shape first, complete code.** The record, the field and the ripple the compiler demands, with the new method a **throwing stub**. A `return this` stub turns every no-op test green for free.
- **The step that adds a field flips its fixture default.** Read [test-fixtures.md](../conventions/test-fixtures.md) before writing that step: a default left at `null` guards nothing downstream.
- **A planted drop.** Where a later step makes a store or a mapper carry the field, the shape step leaves it passing `null`, so that later step starts red. If it starts green, the fixture isn't guarding anything.
- **One step per stack layer boundary**, so each layer commits at a step's end.

## Between steps

When the author reports green, the agent runs the mutants for that step (`.scratch/<issue folder>/mutate.py`, copied from `.scratch/mutate-template.py`), saves the output as `mutate-step-<k>.out`, and updates the status row before handing over the next step.

## The author's questions

The author numbers them R1, R2, and so on. When an answer changes a step, the step file is edited, and the change is noted at the point it applies, as *Amended after R1: …*.
