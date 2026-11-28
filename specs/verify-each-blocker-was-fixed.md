---
id: verify-each-blocker-was-fixed
title: Verify each blocker was fixed
status: idea
created: 2026-11-28
updated: 2026-11-28
accepted_by:
accepted_on:
---

## Goal

The revision loop checks that each blocker handed back was actually fixed, not only that the count of open blockers fell. A blocker that disappears from a section the revision didn't touch is reported as not confirmed fixed, rather than counted as resolved.

## Context

Found while reviewing `spec-review` against "verify convergence, not just compliance". Reviewers start fresh every pass, so pass 2's reviewers can simply miss a blocker the author never touched. It then counts as fixed and shows up under "Resolved since pass 1" in `summary`.

`converge` already handles the reverse: a new blocker in an unchanged section is a `loop.late` note, not oscillation. The same section diff can catch a blocker that vanishes from a section the revision didn't change; the suggested name is `loop.unverified`. This guards against reviewer noise, the loop's main source of nondeterminism.

## Open Questions

- Does an unverified blocker stay open (count toward open blockers and the strict-decrease rule), or only get listed in the summary as "not confirmed fixed"?
- Should it stop the loop, carry to the next pass, or end as a question for the user?
- Is "the section changed" enough, or must the line or ref the blocker named have changed?
- How does it apply to an answered decision, or a `slicer.oversized` blocker after `keep`?
- Is a blocker that disappears after pass 3 reported the same way?
