---
id: keep-reviewers-inside-their-context
title: Keep reviewers inside their allowed context
status: idea
created: 2026-11-28
updated: 2026-11-28
accepted_by:
accepted_on:
---

## Goal

A reviewer that reads outside its allowed context, above all an earlier pass's findings in `specs/reviews/`, is caught by a deterministic check instead of trusted to obey its prompt. Fresh reviewers then stay fresh.

## Context

Found while reviewing `spec-review` against "separate generator and evaluator". The architecture, security and blast-radius agents have Grep and Glob, and only the prompt stops them reading `specs/reviews/`, where earlier passes' findings live; one that reads it inherits those findings. The slicer and ambiguity agents have only Read but could still open other files. Tools alone can't enforce the limit.

Suggested: a check that no finding's `evidence` cites `specs/reviews/` (or another path outside its reviewer's context). It would catch a reviewer that quotes forbidden context, but not one that read it without quoting it.

## Open Questions

- Is the check part of the findings validator (rejecting the finding) or a merge note?
- Which paths are forbidden per reviewer, and where is that list kept: the agent file, `reviewers.md`, the validator?
- Should the review instead hide `specs/reviews/` from reviewers, for example by running them on a copy of the repo without it?
- What happens to a reviewer caught this way: its finding dropped, its reply re-run, or the user told?
