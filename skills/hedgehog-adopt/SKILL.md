---
name: hedgehog-adopt
description: Use once, at the start of bringing Hedgehog's discipline to an existing repo whose code Hedgehog didn't build — "adopt this repo", "add Hedgehog here", "I want scope/verify enforcement on my changes to this existing codebase". Invoked by the `planner` agent as Phase 0's fourth outcome, in place of any bootstrap skill. Reads the repo read-only, proposes a linear-chain `.hedgehog/core.yaml` whose `verify` commands are the repo's own, and writes only `.hedgehog/` — never touches working code. Also invoked again, briefly, whenever new change-work enters play on an already-adopted repo.
---

# Hedgehog Adopt

Brings Hedgehog's discipline to a repo that already exists, in place of
bootstrap: the workspace is already there, built by whoever wrote the
repo, so there is nothing to generate. This skill writes `.hedgehog/` and
nothing else.

## What this is, precisely

Hedgehog on an existing repo is a **permanent discipline for how change
lands**, not an authority over what exists. The build graph covers new
work only. Pre-existing code is context to read and respect, never a
node in the graph, and no task, artifact record, or commit ever claims
Hedgehog wrote code it didn't. `adoption.md`'s "Repo shape" section (Step
4) is a dated prose snapshot of what Step 1 observed, refreshable by
re-running this skill: never build-graph state, never authoritative past
its date, and never a substitute for reading the code.

- **The graph never models pre-existing architecture.** Boundaries,
  conventions, and shape live in `adoption.md`'s prose.
- **No completion backfill.** `rebuild.mjs` marks a task complete only
  when a real commit's subject matches its `commit_message`, so no commit
  is fabricated to make `hedgehog db rebuild` believe pre-existing files
  were built by Hedgehog.
- **No stack migration.** The repo's language, tooling, and conventions
  are decided, and the skill proposes no move toward any shipped core's
  stack. Every `verify` command it writes is one of the repo's own,
  confirmed with the user.
- **No legacy-code review.** `reviewer` judges only the unit under
  change.
- **No generators.** The skill's only output is `.hedgehog/`.

What carries over from the rest of Hedgehog: scope as a hard boundary on
every task, no self-certification, the dependency graph with its leases
and safe parallelism, small per-layer context loops, and
`reviewer`/`debt`/`friction` as real channels. Scope enforcement is worth
more on code you didn't write, where blast radius is the primary risk.

## When this runs

`planner`'s Phase 0 outcome 4, "An existing repo, ongoing adoption",
routes here, detected at its Workflow step 2. The question is that no new
workspace is being built. `hedgehog-planning-intake`'s BMAD shelf is
skipped: its product drivers (persistence, deployment target,
integration surface) are settled facts of an existing repo.

- **First run** — nothing under `.hedgehog/` yet. Run every step below
  through Confirm & Lock, then add the first intent(s).
- **Later run** — `.hedgehog/core.yaml` already exists and was written by
  this skill. New change-work entered play: go to "Adding the first (or next) change-work".
  Every earlier step is locked state, except `adoption.md`'s "Repo shape"
  section, which a later run may refresh on request (Step 4).

## Step 1 — read the repo, read-only

Open [references/first-run.md](references/first-run.md) on a first run, before any proposal, to survey the repo.

## Step 2 — propose the verify commands, confirm with the user

Open [references/first-run.md](references/first-run.md) on a first run, after Step 1, to propose and confirm the repo's own verify commands.

## Step 3 — propose the layer chain

Open [references/first-run.md](references/first-run.md) on a first run, after Step 2, to propose the linear layer chain.

## Step 4 — write `.hedgehog/adoption.md`

Open [references/first-run.md](references/first-run.md) on a first run, after Step 3, to write `adoption.md`, or when refreshing its "Repo shape" section on a later run.

## Step 5 — Confirm & Lock

Open [references/first-run.md](references/first-run.md) on a first run, after Step 4, to lock `.hedgehog/core.yaml` and record the adopted core.

## Adding the first (or next) change-work

`tweaker`, keyed off `hedgehog-daily`, routes a request here: that gate
reads `.hedgehog/core.yaml` and sends anything reaching more than one
layer, or introducing something new, to this section, while a same-layer
edit stops at its own tweak exit. The bar below is a second, narrower
decision: whether the intent can be written now or needs a clarifying
pass first. The fast path, straight to `hedgehog intent add`, applies only
when **all** of these hold:

- The ask names its own acceptance condition: you can state what "done"
  looks like without guessing.
- It fits inside one layer of the locked chain, with no new seam.
- The `verify` command that proves it is already one of this repo's own,
  in `.hedgehog/core.yaml`.
- It touches no security, auth, migration, or data-loss surface.

When one fails, run `hedgehog-adopt-elicit` first: a short clarifying pass
on what is in scope, what is out, and known constraints. Fold the answers
into the intent's `--goal`/`--outcome` text; nothing is archived or
locked. **Security-sensitive work never takes the fast path**: anything
touching auth, permissions, migrations, or data deletion goes through
elicitation.

**State which path was taken, and why, in one line, before proceeding**
(for example "fast path: single-layer log-format fix, verify is the
repo's existing lint command", or "elicitation: touches the auth session
table"). A large change sent straight to `intent add` yields an
under-specified intent whose cost surfaces layers later, while an
unnecessary elicitation costs the user friction at once; the stated call
makes a wrong one visible immediately.

*The bar and the stated call are adapted from
[twilson63/lfg](https://github.com/twilson63/lfg)'s "Triage: when to use
the full loop" (MIT-licensed).*

Once `core.yaml` is locked and any elicitation is done, add intents as
any core does: `hedgehog intent add --id <id> --goal <goal> --outcome
<outcome>`, one per distinct unit of change, each `id` naming the change
(`fix-auth-timeout`, `add-rate-limiting`), never a module. Then `hedgehog
plan` compiles it through the locked chain. The shape is the same for the
first intent on a freshly adopted repo and the fifth one three months
later.

An adoption re-run can refresh `adoption.md`'s "Repo shape" section on
request, when the user or `planner` flags that the repo has changed
enough to re-scan. Re-run Step 1's Shape bullet and Step 4's write for
that section only; the rest of `adoption.md` stays locked.

Commit this as `chore(planning): adopt` (first run, alongside the Confirm
& Lock commit) or `chore(planning): adopt change` (every later run), which
sets it apart from `hedgehog-planning-intake`'s `chore(planning):
intake`/`extend scope`, since no BMAD archive backs these.

Then hand off to `hedgehog-authored-loop`: this core's `core.yaml` is
shaped like an authored core's, so the same loop skill runs it, reading
as a linear chain here.

## `hedgehog why` on pre-existing code

A file this skill's chain never touched has no `artifacts` row, and
`hedgehog why <path>` says so (`(no artifact recorded for this path)`).
That is the expected answer for almost every file in a freshly adopted
repo, and nothing here backfills it.

## No global Stop Condition

Every other core's Stop Condition fires once the whole graph is
`complete`. Adoption is the permanent way change lands on this repo, so
read `hedgehog-authored-loop`'s Stop Condition as **per-change**:
`hedgehog boundary` still answers whether now is a safe moment to clear
context for the change in flight. "Every task complete" is no
project-level milestone worth a handoff ceremony; the next change is
another `hedgehog intent add` away.

## Coverage is partial — say so

`hedgehog status` and `hedgehog boundary` describe the state of work under
discipline, never of the repo as a whole: an adopted repo's graph covers
only what has passed through it since adoption. Asked whether the repo is
fully covered, the answer is "no, only the changes that went through
Hedgehog since adoption are", and no status summary implies a percentage
of the whole.

## Constraints

- **The skill touches no working code.** Its writes are
  `.hedgehog/core.yaml`, `.hedgehog/adoption.md` (rationale and "Repo
  shape"), the instructions-file Hedgehog section and the adopted-core
  record (both via `hedgehog core record-adopted`, first run only), and
  the build graph via `hedgehog intent add` and `hedgehog plan`.
  `hedgehog-adopt-elicit` writes nothing of its own. The change-work is
  `layer-eng`'s, through `hedgehog-authored-loop`.
- **No conversion of the repo's stack, structure, or conventions toward
  any shipped core's** (Nx, a particular ORM or framework), even as a
  suggestion. Opinionated stack and generators are the one pillar that
  does not come along to a brownfield adoption; say so when asked.
- **Every `verify` command comes from something Step 1 found and Step 2
  confirmed.** A wrong `verify` looks like success while checking
  nothing.
- **No task for pre-existing code.** A task exists only for work an
  intent asked for.
- **No `{module}` in `core.yaml`**: a linear chain only (Step 3).
- **The chain ends with an `exclusive: true`, `scope: ["**"]` join
  layer**, the cross-cutting net a narrower layer's verify cannot be.
- **`.hedgehog/core.yaml` is locked once written, and so is everything in
  `adoption.md` except "Repo shape".** A wrong layer chain is a re-run of
  this skill, adding or adjusting a layer through a fresh Confirm & Lock,
  which leaves compiled or completed tasks alone (`hedgehog-authored-loop`,
  "core.yaml vs. the packet", has the drift mechanics). "Repo shape" is
  regenerated only by re-running Steps 1 and 4.
