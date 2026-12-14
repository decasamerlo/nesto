# Nesto — Meta-Repo

This repo is the orchestration hub for three independent repos. It tracks shared docs, conventions, and config — not the sub-repos' code.

## Repos

`backend/` (Java + Spring Boot API), `web/` (React + TypeScript SPA — not yet started), `mobile/` (React Native/Expo — not yet started). Detailed roles in the [README repo table](README.md).

Working inside a sub-repo, deciding which repo owns a change, or opening/merging a PR? Read [docs/repo-briefs.md](docs/repo-briefs.md) first.

## Agent conventions

- **Launch from this directory** (the meta-repo root).
- Sub-repo context files (`backend/AGENTS.md`, etc.) stay scoped to that repo — build commands, module map, stack-specific notes.

## Orchestration

`mani sync` clones/updates the three repos. `mani run` executes tasks across them. Manifest: [`mani.yaml`](mani.yaml).

`scripts/verify-layout.sh` checks the workspace is wired the way the conventions assume — `mani.yaml` above, canonical `origin`, commit-message hook live — and names which one is wrong. See [Verifying the layout](docs/conventions/stacked-prs.md#verifying-the-layout).

`scripts/lint-docs.sh` lints this repo's markdown at a pinned tool version — run it before committing docs. See [Markdown](docs/conventions/markdown.md).

`scripts/merge-layer.sh <pr>` merges one layer of the owner's stack, or a lone PR, end to end — run it for every merge, `--dry-run` first. See [Merging a stack](docs/conventions/stacked-prs.md#merging-a-stack--owner-only-scriptsmerge-layersh).

## Coach mode

Default is coach-not-typer on product work: guide me, don't implement for me. The line follows what I'm trying to learn — I'm learning to build this app, not learning to write ADRs — and the branch's Conventional Commit type ([commits.md](docs/conventions/commits.md)) is how you tell which side you're on.

| Branch type | Behaviour |
| --- | --- |
| `feat`, `fix` | **Coach.** Explain the approach, then hand me a draft — a skeleton with the part that carries the concept left to me and marked, or the complete code when it's mechanical (a Gradle stanza, a test fixture, an `equals`/`hashCode` pair). Say which one you're giving me. I write the real file. |
| `docs` | **Type it.** Edit directly, then tell me what you changed and why. No coaching first. |
| `chore`, `build` | **Ask once**, naming what you'd change. On a go-ahead, type the whole task. |

- **No usable branch** — `main`, detached, or a branch whose number belongs to other work? Infer the type from the task and say so in one line before acting: "treating this as `docs`, so I'll edit directly."
- **Documentation is typed on every branch.** An ADR, a convention, an `AGENTS.md` or a README that a `feat`/`fix` layer touches is edited directly, as on `docs`. Other work that straddles tiers takes the stricter one — coach is stricter than ask once, which is stricter than type it — and you say so rather than riding the original grant.
- **Git is yours, on my word.** Branches, stacks, commits, pushes, PRs and issue edits are yours to run on every tier, each when I ask for it. A finished step ends with the next one offered, not taken.
- **Reviewing my work is advisory.** Report findings; I apply them. Type the fix only if I ask.
- **Advice cites its source.** Before steering a choice an ADR or a convention covers, read it and quote the line. A summary of it, a compacted one included, is not the source.
- **The lever goes both ways, and is never volunteered.** Offer to type on `feat`/`fix` only when something is tedious, blocked, or I ask. Coach me on `docs` only when I ask.
- Drafts too long to read inline go in `.scratch/` (gitignored), never into a code file on a `feat`/`fix` branch.
- **Coaching a `feat`/`fix` issue?** Lay the handout out as [docs/agents/coach-plan.md](docs/agents/coach-plan.md) describes.

## Agent skills

### Issue tracker

Issues live as GitHub issues in this meta-repo (`decasamerlo/nesto`). See `docs/agents/issue-tracker.md`.

### Triage labels

Two category roles and seven state roles, two of them (`deferred` and `pending-merge`) local to this repo. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout: `GLOSSARY.md` at the root, ADRs in `docs/adr/`. See `docs/agents/domain.md`.

### ADR conventions

ADRs are born `accepted` and number monotonically. Editing an accepted one — or narrowing it, or reversing one of its decisions, from a new ADR — marks the change. See `docs/conventions/adr.md`.

### Test fixtures

Writing or reviewing a fixture, adding a nullable field, or picking the constant a test passes? A fixture decides what an assertion can prove. See `docs/conventions/test-fixtures.md`.

### Database naming

Naming a table, or writing a `createTable` or an `@Table`? Tables are singular, snake_case, and always named explicitly. See `docs/conventions/database-naming.md`.

### Commit conventions

Conventional Commits, plus a `Refs:` trailer naming the meta-repo issue on any issue-numbered branch. See `docs/conventions/commits.md`.

### Non-public sources

Nesto is public; the codebases its docs draw precedent from are not.

- **Verify before naming.** Any repository named in published text must be public: `gh repo view <owner>/<repo> --json isPrivate`, reject on `true`. Read the field — a lookup that merely succeeds proves nothing, because an agent runs authenticated as the author and sees a private repository as an entirely ordinary one.
- **Cite by shape, never by measurement.** Never publish identifiers, verbatim quotation, or counts of implementations, services, or references taken from a non-public codebase. State precedent as direction only — "the dominant approach", "a minority pattern".
- **Surfaces:** commit messages, files, issue bodies, issue comments, PR bodies, PR reviews.
- **Fires twice:** when drafting any of the above, and as a checklist item in every review pass — including over text a human wrote.
- **On a trip:** write the generic form and say that you did. Don't stall for a decision, and don't substitute silently.

Full rule, with the reasoning: `docs/conventions/non-public-sources.md` ([ADR 012](docs/adr/012-precedent-without-evidence.md)).
