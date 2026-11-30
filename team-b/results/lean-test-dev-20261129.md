# Lean-test dev result ? November 29, 2026

The frozen candidate 767b994 completed the exact 30-task dev split with 6/30 resolved (20%). All five packaged agent files match the prepared candidate. The working tree was clean, with adapter-free Gemma on four L4 GPUs.

| Metric | Lean-test |
|---|---:|
| Resolved | 6/30 |
| Mean task time | 4.7618 min |
| Session timeouts | 5 |
| Empty patches | 0 |

Compared with lean-agent's author-reported 8/30 at 4.9 minutes per task, lean-test lost fastapi_14616 and rich_3278 and added no passes. The six passes are fastapi_14077, fastapi_14301, fastapi_14492, rich_3063, rich_3718 and rich_3905. Parent raw results were not independently recounted here.

Ten unresolved tasks have test exit code 2. Their specific test errors need inspection before assigning environment or patch-failure causes. A non-empty patch does not establish a correct implementation fix.

This single validation run provides no evidence of improvement. Preserve the candidate and share the outcome with Ashmitha before deciding on the remaining official submission slot. These results do not establish the causal effect of the changed test-selection instruction.

Elapsed run time was approximately 2.51 hours including startup and evaluation. Mean task time above uses duration_seconds, excluding startup.

Archive SHA-256 c6e32531bd992d14648f66a37509d3dc177e9f1a2bc2021becec4678683e4f0c.

The evaluated candidate remains frozen at 767b994. Parent comparison uses the task list in lean-agent README at e39e961. Lean-test is not promoted, and its official submission is deferred in favor of the team-requested original sample baseline.
