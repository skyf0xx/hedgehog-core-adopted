## This project's core: adopted (brownfield)

<!-- hedgehog:bootstrap-only start -->
Hedgehog was adopted onto this repo's existing codebase by
`hedgehog-adopt` rather than building a workspace from scratch.
<!-- hedgehog:bootstrap-only end -->
The build graph here covers **new change only**, and no task, commit, or
artifact record in it is ever fabricated for code Hedgehog didn't
touch — that's absolute. Pre-existing code is context to read and
respect, never a node in the build graph.

- **`.hedgehog/core.yaml`** — a linear chain of change-order layers (no
  module axis), each `verify` command drawn from this repo's own
  test/lint/typecheck commands, confirmed at adoption time. `hedgehog
  plan` compiles the build graph from it.
- **`.hedgehog/adoption.md`** — the rationale: what the repo's own
  commands are, why the layers are ordered the way they are, what
  `hedgehog-adopt` deliberately chose not to do (stack migration, legacy
  review), and a "Repo shape" section — module boundaries, entry points,
  and conventions observed, dated to when it was read. That section is a
  snapshot, refreshable by re-running `hedgehog-adopt`, never build-graph
  state and never treated as current past its date.

Read `adoption.md` to know what each layer covers and why, and to get
your bearings in this repo's shape before writing new code — then confirm
against the actual files, since the snapshot ages and the code doesn't
wait for a refresh. There is no `core-design.md` on this core —
`hedgehog-adopt` never designs a stack or proposes converting this repo
toward one; it only wraps the commands and seams already here.

**Coverage is partial, always.** `hedgehog status` and `hedgehog boundary`
describe the state of work under discipline, not the state of this repo.
A file with no entry under `hedgehog why` was never touched by Hedgehog —
that's expected on an adopted repo, not a bug.

**The packet is what actually runs.** `hedgehog plan` copies each layer's
scope globs, verify command, and commit message onto the task row, and
the packet is gated against that row. `hedgehog-authored-loop`'s
"core.yaml vs. the packet" has the drift and reconcile mechanics.

### The skills

- **`hedgehog-authored-loop`** — every unit of change: `hedgehog claim`
  reserves the packet for one ready layer (`hedgehog next` previews it
  without reserving), `layer-eng` builds it, `hedgehog verify` gates and
  commits it. Also holds the Correction Protocol and this core's per-change
  Stop Condition.
- **`hedgehog-adopt`** — run again whenever new change-work enters play:
  sizes the request (a large or ambiguous one gets a short clarifying pass
  first), adds intents for the change, and runs `hedgehog plan`. The layer
  chain stays as locked at adoption. It can also refresh `adoption.md`'s
  "Repo shape" section on request, and only that section.

### The agents

`layer-eng` builds one layer per claimed packet, inside its ALLOWED SCOPE,
and reports without committing. `hedgehog-adopt` describes how `planner`,
`reviewer`, and `tweaker` route work onto this core.

## The constants

### Stack: not Hedgehog's to choose

This repo's language, package manager, and tooling are whatever they were
before adoption. Every `verify` command in `.hedgehog/core.yaml` is one of
this repo's own commands.

### Layout

```text
.hedgehog/
  hedgehog.db      the build graph — intents, compiled tasks, verifications, committed to git
  core.yaml        the change-order layer chain, scope, verification, commit messages — locked
  adoption.md      the rationale behind core.yaml, this repo's own commands, and a dated repo-shape snapshot — locked except that snapshot
```

### Core rules

- **Change-scoped only.** No task describes pre-existing code as work to
  do; `hedgehog why` reports a file with no artifact record as never
  built by Hedgehog.
- **One layer, one commit**, in the message `.hedgehog/core.yaml` names
  for that layer.
- **Scope is the boundary.** On an unfamiliar codebase blast radius is the
  primary risk, and scope enforcement is what bounds it.
- **No global Stop Condition.** "Done" is per-change (`hedgehog boundary`
  on the current intent), never whole-graph.
- **The layer chain is locked.** A layer in the wrong place or a missing
  seam is a `hedgehog-adopt` re-run (adding a layer), never an edit to
  `core.yaml`.
