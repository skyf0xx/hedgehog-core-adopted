---
name: hedgehog-authored-loop
description: Use for every unit of change-work on an adopted core (`.hedgehog/core.yaml` present, written by `hedgehog-adopt`) — building one layer per claimed packet, gated by `hedgehog verify` and committed one layer at a time. Triggers on "next step", "what's next", "build this", or the start of any work session on an adopted repo. Adds this core's linear-chain, Correction Protocol and per-change Stop Condition deltas to `hedgehog-orchestrating`.
---

# Hedgehog Authored Loop

The loop for a repo Hedgehog was adopted onto. `hedgehog-orchestrating`
owns the core-neutral loop (the cycle, test-depth and review rule,
Friction log, Correction Protocol with its Post-build entry, Stop
Condition, Graph exits); this skill names the agent that builds each layer
and adds what is specific to an adopted core.

## Where this core's shape lives

Two locked files carry the layer sequence. **`.hedgehog/core.yaml`** is
the design authority, always a linear chain with no module axis and no
`{module}`. **`.hedgehog/adoption.md`** is the rationale: the repo's own
commands and where they came from, why the layers are ordered as they
are, and what was left unmodeled (`hedgehog-adopt`'s "No global Stop
Condition" and "Coverage is partial" apply here). Read `adoption.md` at
the start of a session; `layer-eng` reads it before any layer. Its "Repo
shape" section is a dated snapshot for calibrating new code.

### core.yaml vs. the packet

`hedgehog plan` copies each layer's scope globs, verify command and commit
message onto every task row, and `claim` and `verify` read the row, not
`core.yaml`. An edit to `core.yaml` after `plan` reaches no compiled task,
and re-running `plan` does not apply it (it reads only `proposed` and
`planned` intents). When packet and `core.yaml` disagree, the packet
governs; reconcile like this:

1. `hedgehog status` prints a **DRIFT** section: each task's compiled
   fields against `core.yaml`'s, field by field.
2. `hedgehog plan --recompile` rewrites those fields on tasks nothing has
   acted on (`proposed`, `planned`, `ready`) and refuses `building`,
   `verifying`, `complete` and `blocked` ones, naming each and why.
   `--dry-run` previews, `--include-blocked` opts the blocked ones in
   (check their working-tree work against the new scope), and `--strict`
   exits non-zero while drift remains.
3. Drift `--recompile` leaves (a built task, a dropped layer, a changed
   `depends_on`) is a Correction Protocol case, not a field rewrite.

## Linear chain

One pass, one task per layer. `hedgehog claim --count N` returns at most
one task at a time, so there is no fan-out.

## The Loop

Run `hedgehog-orchestrating`'s "The cycle". On this core, dispatch each
packet to a `layer-eng` subagent, reminding it to read
`.hedgehog/adoption.md` for what its layer owns. Build inline only on
the conditions step 2 of "The cycle" lists.

## Intra-layer conventions

The repo's own idioms (error handling, naming) and what earlier layers
put on disk for this change set the conventions inside a layer: read
before writing. A layer owns one artifact, reached through the seam the
rationale file named, and its tests live inside its scope and run under
its own `verify` command.

## Correction Protocol

`hedgehog-orchestrating`'s "Correction Protocol", "Post-build entry" and
"Narrow out-of-scope fix" apply. An adopted core has no build to be
"post" on (see "Stop Condition"), so a structural correction to
`complete` tasks is fixed forward in new commits.

When the correction is to the layer sequence itself, `core.yaml` and
`adoption.md` are locked: stop, say what the design got wrong, and hand to
`hedgehog-adopt`. After it changes `core.yaml`, run `hedgehog plan
--recompile`; tasks it refuses are fixed forward through the protocol.

## Layer Transition Checks

Use the `reviewer` agent at the last layer of a batch of change-work. It
checks what the mechanical gate cannot: whether the layer boundary
`adoption.md` described held, and whether the interfaces between layers
stayed as designed.

## Stop Condition

There is no global Stop Condition: adoption is the permanent way change
lands on the repo, so `hedgehog-orchestrating`'s completion handoff does
not apply (`hedgehog-adopt`, "No global Stop Condition"). Its "Managing
context" applies per change.

New change-work goes to `hedgehog-adopt`'s "Adding the first (or next)
change-work"; there is no BMAD archive to re-enter. Changing the layer
sequence is the Correction Protocol case above.
