# Adopt: first run, Steps 1 to 5

Reference for the `hedgehog-adopt` skill. Steps 1 to 5 run once, on a repo with nothing under `.hedgehog/` yet: read the repo read-only, propose the verify commands, propose the layer chain, write `.hedgehog/adoption.md`, then Confirm & Lock. The skill writes only `.hedgehog/`.

## Step 1 — read the repo, read-only

Read enough of the repo, without writing, formatting, or installing
anything, to answer:

- **Layout.** Where source and tests live, and whether it is a monorepo
  (workspaces, packages) or a single package.
- **Package manager and toolchain.** The repo's own manifest
  (`package.json` with its lockfile, `Cargo.toml`, `pyproject.toml`,
  `go.mod`).
- **Existing commands.** `package.json` `scripts` (test, lint, typecheck,
  build), a `Makefile`, CI config (`.github/workflows/*.yml`,
  `.gitlab-ci.yml`). CI config is often the most trustworthy source: it is
  the bar the maintainers already run.
- **Natural seams.** Places where a change moves in a fixed order: a
  schema or migration before the code that reads it, a shared type or
  contract before its consumers, a public API before an internal one. A
  repo with none gets a single-layer chain (Step 3). A workspace manifest
  (`pnpm-workspace.yaml`, `Cargo.toml`'s `[workspace]`, `go.work`) gives
  the package list and which packages depend on which; that is evidence
  for a seam candidate, not a seam. Without one, read the repo directly.
- **Shape.** Module or package boundaries, key entry points, and
  conventions actually visible in the files read above (naming,
  error-handling idiom, where tests sit). Skip it when the repo is too
  small or inconsistent to show a pattern. It becomes `adoption.md`'s
  "Repo shape" section (Step 4), calibration for new code and no
  architecture model.

  **Also observe the repo's `pattern`**, from the same evidence: a
  workspace manifest's declared package graph is the strongest signal. A
  one-way dependency direction toward a package nothing depends outward
  from is `hexagonal`; sequential, ordered stages with no domain/adapter
  shape is `layered`. **`none` unless the structure makes it
  unambiguous**; a declared package graph or an equally direct signal is
  the bar, not a directory named `domain`. When in doubt, `none`. It
  records what the repo is, never what it should become.
  `vertical-slice` is never a candidate, because this core's chain
  carries no `{module}`; a module-per-package repo still reads as
  `hexagonal`, `layered`, or `none`.

## Step 2 — propose the verify commands, confirm with the user

Candidate commands come only from what Step 1 found. Show each with its
source (`package.json` script name, Makefile target, CI job step) and get
explicit confirmation before writing anything.

This is the one step where a mistake is silent: a `verify` command that
checks nothing (a no-op script, a lint config that never fails, a test
command that runs zero tests, a `"test": "echo ok"` placeholder) still
exits 0, so `hedgehog verify` commits unchecked work. Read what a
candidate does, beyond its name, before proposing it.

When the repo has no test command, say so. A `verify` that is a typecheck
or lint alone is an honest, weaker gate.

## Step 3 — propose the layer chain

**Linear chain, no `{module}` anywhere.** The chain expresses, for a
batch of change-work, which seam moves first and what is re-verified
after. A repo with no natural seam gets one layer: scope `["**"]`, verify
the repo's full check. A repo with a real seam (a shared package others
depend on) gets that seam as an earlier layer, with `depends_on`
chaining the rest after it, the same pattern as `landing-page`'s linear
chain (`@skyf0xx/hedgehog-core-landing-page`'s `workspace/core.yaml`).
Workspace-manifest packages and dependency direction are candidate seams,
shown to the user with the manifest as their source and confirmed before
anything is written.

The loader requires every non-`exclusive`, non-`once` layer to carry
`{module}` once any layer does, which fights a repo not laid out
module-per-directory; a linear chain avoids it, so `{module}` stays out.

**End with a `join`-style tail layer**: `scope: ["**"]`, `exclusive:
true`, verify the repo's full check (typecheck and test, whatever Step 2
confirmed covers the whole repo), the same pattern as `full-stack-app`'s
`join`. It catches a change that passed its narrow layer's verify and
broke what that verify could not see.

Each layer's `commit` uses the repo's own conventional-commit style (read
a handful of recent commit subjects), or standard Conventional Commits.

**Write Step 1's observed `pattern` onto `core.yaml`.** A linear,
no-branching chain conformance-checks clean under `layered` and
`hexagonal` alike (`validateCore`), so the check cannot catch a wrong
choice between them; Step 1's "unambiguous evidence" bar does. Declare
only what the evidence showed: `hexagonal` needs the domain/adapter
package-graph signal, a plain sequential dependency short of that is
`layered`, and anything less clean is `none`. When the evidence does not
hold against the actual chain, downgrade the declaration (toward
`layered`, then `none`) and say why in `adoption.md`'s rationale. The
chain expresses change order and the pattern describes the repo, so where
they disagree the declaration yields.

## Step 4 — write `.hedgehog/adoption.md`

The rationale, like `core-design.md` on an authored core: the repo's own
commands and their source, why the layers are ordered as they are (or why
there is one), and what was left out (stack migration, legacy review),
named explicitly. The file is prose; `core.yaml` is the only file the
engine parses.

Add a **"Repo shape, as of adoption"** section from Step 1's Shape
bullet, headed with the date and git ref it was read at. Label it a
snapshot, refreshable only by re-running this skill (see "Adding the
first (or next) change-work"), never by hand edit.

Include the observed `pattern` in this section, as a fact with its
evidence: *"No enforced dependency direction observed (`pattern: none`):
`packages/` declares no dependency graph and imports run both ways
between `core/` and `api/`."* When Step 3 downgraded the declared value,
say what was observed and why `core.yaml` ended up more conservative. The
pattern observation refreshes with the section.

Only this section is refreshable. The rest of `adoption.md` (commands,
layer rationale, what was left out) is locked like `core.yaml`, written
once at Step 5 and changed only through the Correction Protocol path.

## Step 5 — Confirm & Lock

🔒 Show, in full:

- The commands Step 2 confirmed and where each came from.
- The layer chain in order: what each owns, its scope globs, verify
  command, and commit message.
- The tail `join` layer and what it catches that the earlier layers
  don't.
- The observed `pattern` as an observation, with its evidence when it is
  `layered` or `hexagonal`: *"Observed architecture: none. This repo has
  no enforced dependency direction. Hedgehog records this as a fact about
  the repo; it does not change it."*
- Plainly, in these words or equivalent: *"This adds Hedgehog's
  discipline to how change lands on this repo from here forward. It
  never touches your existing code and never converts your stack. Only
  new work goes through this build graph, and coverage will always be
  partial by design. `adoption.md` will also hold a dated snapshot of
  this repo's shape, refreshable on request, never build-graph state and
  never current past the date it was read."*

Wait for explicit go-ahead. On confirmation, write `.hedgehog/core.yaml`
(format enforced by `hedgehog core check`; field reference:
https://github.com/skyf0xx/hedgehog/blob/master/AUTHORING-CORES.md) and
`.hedgehog/adoption.md`, then check the file:

```bash
hedgehog core check .hedgehog/core.yaml
```

It exits 1 on a file that does not load and prints lint warnings
otherwise; `hedgehog core show` prints the layers as resolved.

Adoption writes nothing else beyond the instructions-file Hedgehog
section and the adopted-core record below. `{{PROJECT_NAME}}` and
`{{PROJECT_SUMMARY}}` describe a project Hedgehog is building, so they
stay untouched.

Record the adoption once, at first adoption: `npx @skyf0xx/hedgehog core
record-adopted` (or the locally installed `hedgehog` binary). It fetches
the `adopted` package, lands `layer-eng` and every skill this manifest
names, keeps a local copy of `CLAUDE.core.md` at
`.hedgehog/CLAUDE.core.md`, and merges that section into every host's
existing instructions file (a hand-written root `CLAUDE.md` included),
never creating an absent one. It marks the project's core record
`adopted` so `hedgehog update` refreshes this core's agents and skills
(adoption's `init` names no core). It is idempotent, and later
change-work passes do not re-run it.
