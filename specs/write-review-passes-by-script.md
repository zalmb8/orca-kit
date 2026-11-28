---
id: write-review-passes-by-script
title: Write review passes by script
status: idea
created: 2026-11-28
updated: 2026-11-28
accepted_by:
accepted_on:
---

## Goal

A script writes the deterministic parts of a review pass into the record, so Claude no longer copies findings and counts by hand. The user's answers and sign-off stay written by hand, only on the user's yes.

## Context

Found while reviewing `spec-review` against "pair deterministic hard gates with advisory AI". Under the v0.3 rule that no script writes files, Claude hand-copies `merged.json` into the review record along with `open_blockers`, the risk and the pass snapshots. `record` checks the structure and the count, but `merged.json` lives in `$TMPDIR` and is lost after the session, so nothing can check that the copy was faithful: if Claude drops a blocker while copying, `record` passes as long as the count matches.

Suggested: loosen the rule so a script may write passes, for example `record --append-pass merged.json`, writing only the deterministic parts. `sign_off` and `questions` stay hand-written. This would also cut hand steps from a full review.

## Open Questions

- Which fields does the script write: the pass entry (`findings`, `open_blockers`, `words`, `gates`), the `risk` block, the snapshot, the fresh-review reset?
- Is it a new script or a mode of `record` or `gate`?
- Does the "scripts only read" rule and the tests that scan scripts for writes change, and how narrowly?
- Should `merged.json` be kept beside the record so a pass can be rechecked?
- Does Claude still run `record` after the script, or does the script validate as it writes?
