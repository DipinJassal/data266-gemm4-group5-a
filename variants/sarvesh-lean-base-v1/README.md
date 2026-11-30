**What changed:** Port Team B `lean-agent` packaging onto `dipin-base-v3`: no LoRA adapter, six core tools only (no graph tools / no analyzer `agent_tool`), eval budget **8 min / 40 calls / 80 turns / 240 s** command timeout. Keeps Dipin’s base-v3 `prompts/system.md` (trimmed reads, `git grep`, patch hygiene) and `thinking_budget: 1024` / `max_output_tokens: 8192`. Budget section in the prompt updated to match 8/40; one pre-submit “re-read the issue” line added.

**Why:** base-v3 is Team A’s best Kaggle score (0.13). Team B lean-agent scored **8/30** locally with adapter-free + fewer tools + 8/40. Combining Dipin’s prompt/thinking stack with that lean body is the highest-EV next Team A candidate after failfix tied 6/30.

**Source:** Team B `lean-agent` (PR #37 / `group5-team-b`); Dipin `dipin-base-v3` (Kaggle 0.13).
