---
id: bind-review-and-sign-off-to-spec-text
title: Bind the review and sign-off to the spec's text
status: idea
created: 2026-11-28
updated: 2026-11-28
accepted_by:
accepted_on:
---

## Goal

A review record and its sign-off name the exact text they cover, so any edit after the review, even one that keeps the word count, makes them stale until the spec is reviewed or signed off again.

## Context

Found while reviewing `spec-review` against the core concepts. Today `summary` notices that the spec has drifted from what was reviewed only when its word count changes (`pauses.md`), so an edit that keeps the same number of words goes unnoticed. A sign-off is checked only against the set of risks (`risk.md`): a user can sign off on `migration`, the migration plan can then be rewritten, and the sign-off still counts.

Suggested: store a SHA-256 of the spec body in each pass entry and in `sign_off`, and have `gate --risk` and `summary` treat a mismatch as stale. That is a cheap deterministic gate. It pairs with `require-review-before-acceptance`.

## Open Questions

- What is hashed: the whole file, the body without frontmatter, or the body after normalizing whitespace?
- Does setting `status: accepted` and `accepted_by` change the hash, and must it not?
- Is a stale review a gate failure (exit 1), or a warning that only blocks acceptance?
- How do records written before this change (no hash) behave: valid as now, or stale?
- Does `update` mode's non-gated edits (trims, decisions, edge-case rows) need a new sign-off, or only gated ones?
