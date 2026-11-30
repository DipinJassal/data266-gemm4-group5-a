# budget-fit-2: budget-fit + 40 tool calls + two pre-submit checks

**Status:** dev **5/30** (run by Ishan), below the gate. Not submitted.

**What changed vs `variants/budget-fit`:**
- `eval_config.yaml`: `max_tool_calls` 28 -> **40** (8 min, 240 s, 80 turns unchanged).
- `prompts/system.md`: names in the issue must appear in the source exactly; before `submit_patch`, one `git grep` for those names and one `compile()` syntax check; call plan stretched to 40.

**Why:** in the budget-fit dev run (6/30) 13 of 30 tasks used all 28 calls, and one failure was a syntax error in the agent's own patch (fastapi_13713, duplicate argument). `compile()` is used because `ast.parse` does not catch that error and `py_compile` writes `.pyc` files.

**Limits of the evidence:** several failures call names the patch lacks (may_v1, endpoint_ctx, CellSpan, httpx.Stream), but those names do not appear in the issue text, so the name check cannot help them. Of that group only fastapi_14262 (`scope`) is named in the issue. Expected gain is small.

**Dev gate (set before the run):** resolved >= 7/30 and mean time per task <= 5.5 min (~120 hidden tasks inside 12 h).

## Dev-set caveat
The 40-call cap and the `compile()` check came from looking at budget-fit's dev failures. The team guide says not to iterate on dev, so any dev score of this variant is optimistic; only a Kaggle score is a real result.

## Results
**Dev (30 tasks, run by Ishan):** **5/30**, mean 5.3 min per task. budget-fit scored 6/30 at 4.8 min and base 7/30.

**Gate:** missed on resolved tasks (5 < 7). Time passed (5.3 min per task, limit 5.5), but with little margin. The extra 12 tool calls and the two pre-submit checks made runs slower without adding passes, so the change was not submitted to Kaggle; budget-fit stays the submitted version.

**Evidence:** result as reported by Ishan in the Team B experiment summary. The raw run folder is not in the repo; Ishan can add the run id and an experiment-log row.

Not submitted to Kaggle. `harness/validate.py` OK and `run_kaggle.py --dry-run` structural checks pass.
