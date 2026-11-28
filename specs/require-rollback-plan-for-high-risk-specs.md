---
id: require-rollback-plan-for-high-risk-specs
title: Require a rollback plan for high-risk specs
status: idea
created: 2026-11-28
updated: 2026-11-28
accepted_by:
accepted_on:
---

## Goal

A high-risk spec has to say how its change is reverted, checked by a deterministic gate, so a risky change is never accepted without a way back.

## Context

Found while reviewing `spec-review` against the hard-gate guidance, which names "rollback plan" as a required spec section. The spec template (`skills/spec/template-spec.md`) has no rollback or reversal section. The suggestion is to require one only when the risk step raises `migration`, `data-model` or `breaking-change`, which fits the risk step. The guidance's compliance checklists were judged not to apply to a personal plugin.

## Open Questions

- Which risks need it: only `migration`, `data-model` and `breaking-change`, or every high risk?
- Where does it live: a new template section, a line in Boundaries & Decision Log, or an AC with a `verify:` line?
- Is it a `spec-review` gate (with the risk tier) or a spec checker rule at `accepted`?
- What counts as a rollback plan for the gate: a heading, a labelled line, a non-empty statement, a verify command?
- Can a spec say "not reversible" with a reason, and does that need the sign-off to cover it?
