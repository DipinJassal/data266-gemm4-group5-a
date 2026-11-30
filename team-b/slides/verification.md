# Testing, verification and edit timing

Naveen | Team B | One presentation slide | Updated November 30, 2026

**Question:** Can reproduction, early edits or targeted test selection improve patch correctness within the parent agent budget?

| Experiment | Resolved | Min/task | Empty patches |
|---|---:|---:|---:|
| Reproduce-first initial pilot | 1/2 | 4.085 | 0 (one scratch-only patch) |
| Reproduce-first R2 pilot | 1/2 | 4.565 | 1 |
| Edit-early dev (270 s budget) | 5/30 | 4.0665 | 6 |
| Lean-test dev (480 s budget) | 6/30 | 4.7618 | 0 |

- **Reproduce-first:** R2 removed scratch scripts without a resolution gain. Its solved task first edited source at 217.6/270 seconds; the failed task never edited.
- **Edit-early:** 18 session timeouts; no new passes over reported base 7/30. Only 6/30 edited implementation within five recorded tool requests. Not promoted.
- **Lean-test:** five session timeouts. Lost two passes against lean-agent's reported 8/30 and gained none. Not promoted.
- **Regression-check:** local before/after targeted-test design; Poushali coordination completed. Unevaluated and deferred.

**Takeaway:** The evaluated verification changes showed no demonstrated improvement. Edit-early traces show limited instruction compliance. Lean-test compliance remains unmeasured.

Speaker note: Pilots are four executions of the same two unique tasks, without a matched base pilot. Dev is validation used for selection; the base's 7/30 and pass list are team-reported. Do not compare pilot fractions directly with the dev score. Trace request ordinals are not identical to harness tool counts. Edit-early's source and evidence merged through PR #31; no official submission or performance gain is claimed. Lean-test used a separate 480-second parent budget. Its dev result was used for selection. The 20-execution retrieval-smoke analysis is complete and retained for group-only sharing. Original sample-baseline submission confirmed running by screenshot. Submission ID and score remain pending.

Lean-test evidence: [PR #39](https://github.com/DipinJassal/data266-gemm4-group5-a/pull/39).

Sources: [verification section](../report/sections/verification.md), [edit-early results](../results/edit-early-dev-20261125.md), [per-task evidence](../results/edit-early-dev-20261125.json), and [error analysis](../docs/error_analysis_b.md).
