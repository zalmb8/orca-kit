---
id: require-review-before-acceptance
title: Require a review before acceptance
status: idea
created: 2026-11-28
updated: 2026-11-28
accepted_by:
accepted_on:
---

## Goal

A spec can't be accepted, and so can't be built, until its spec review has finished and passed: the risk gate exits 0, with a current sign-off when the spec is high risk. The reviewed, human-approved spec becomes the real precondition for code generation, not a step someone may skip.

## Context

A review of `spec-review` against the "advisory vs. hard gates" guidance found this the biggest gap. `skills/spec/SKILL.md` never mentions spec-review: refine's "Accepting" steps only run `check --as accepted`. A high-risk spec with no sign-off, or with open blockers, can be accepted and built; the sign-off only blocks if someone runs `gate --risk`.

Options raised:
- refine's Accepting step runs `gate --risk` against the review record and needs exit 0;
- a `check --as accepted` rule that needs a review record that converged or was finished by the user (`finish`), plus a current sign-off when the spec is high risk;
- the future orchestration skill (`specs/orca-orchestration-skill.md`) owns the check, so `spec` stays unaware of spec-review.

Pairs with `bind-review-and-sign-off-to-spec-text`: without it, the record can't show it reviewed the spec being accepted.

## Open Questions

- Where is it enforced: refine's Accepting steps, the spec checker, or the orchestration skill?
- Does `spec` (or its checker) depend on `spec-review` being installed, and what happens when it isn't?
- Which review endings allow acceptance: only `converged`, or also `finish` with blockers open, and `open` decisions?
- Does `update` mode's re-acceptance need a fresh review too, and for which gated changes?
- How does a repo opt out, for a spec too small to be worth reviewing?
