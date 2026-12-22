---
name: hedgehog-adopt-elicit
description: Use when `hedgehog-adopt` is about to add an intent for a large or under-specified unit of change on an already-adopted repo — "add billing," "support multi-tenancy," anything whose scope isn't already obvious from how the user asked for it. Runs a short, targeted clarifying pass (a handful of questions, not a shelf) and returns goal/outcome text ready for `hedgehog intent add`. Invoked by `hedgehog-adopt`'s "Adding the first (or next) change-work" step; don't run standalone, and don't run for a clear, bounded request — that goes straight to `hedgehog intent add` without this skill.
---

# Hedgehog Adopt Elicit

A short clarifying pass for one oversized or ambiguous change request on
an adopted repo, run in the conversation already talking to the user,
since the answers are the point of asking. It is not `hedgehog-planning-
intake`'s BMAD shelf run small: that shelf elicits product drivers for a
project that doesn't exist yet, and here only the shape of this one
change is missing.

## When this runs

`hedgehog-adopt` calls this skill for one request at a time, right before
`hedgehog intent add`, when the scope isn't clear from how it was asked
("add billing", "support multi-tenancy"). A bounded request ("fix the
auth timeout bug") skips it.

## Ask, then fold the answers in

Ask three or four targeted questions:

- What is in scope for this change, in the user's terms.
- What is out of scope, where something is likely to be assumed in.
- Any constraint the user already knows (a compliance requirement, an
  existing table or endpoint to work with, a deadline that shapes a first
  cut).

Stop once the answers let a stranger build from the `--goal` and
`--outcome` without guessing. What `hedgehog-adopt`'s read of the repo
already settled (commands, seams, shape, stack, persistence, deployment
target) stays unasked.

Write the answers into the intent's `--goal`/`--outcome` text when
`hedgehog-adopt` calls `hedgehog intent add`. Nothing is archived or
locked, and no file is written. When the request is too large for one
intent, propose splitting it across several `hedgehog intent add` calls,
each a unit of change and no domain module.
