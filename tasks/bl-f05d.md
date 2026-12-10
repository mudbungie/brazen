+++
title = "Anthropic docs say thinking type enabled is refused on 4.7+ models; decide whether --reasoning should project to adaptive + output_config.effort"
created = 1796879170
updated = 1796879170
priority = 2
root_commit = "5969984c7c332086256b0e88bf4c438431e9946f"
+++
Found under bl-b48e. brazen's `anthropic_messages` projection of `--reasoning` is `thinking: {type: "enabled", budget_tokens: N, display: "summarized"}` for every model. The current docs say that shape is deprecated on 4.6 and refused on 4.7+:

- "Extended thinking (`thinking.type: "enabled"` with `budget_tokens`) is deprecated. Claude 4.7 and later models do not support it and reject requests that use it, returning a 400 error." (https://platform.claude.com/docs/en/build-with-claude/extended-thinking, top warning)
- "You use a model numbered 4.7 or higher, where `type: "enabled"` returns a 400 error. Examples include Claude Opus 5.5, Claude Sonnet 5, Claude Sonnet 5.5, Claude Fable 5.2, …" (same page, "Migrating to adaptive thinking")
- The replacement: "remove `budget_tokens`, set `thinking: {type: "adaptive"}`, and control reasoning depth with `output_config: {effort: ...}`."

Contradicting evidence: on 2026-12-04 a session-OAuth row (`/v1/messages?beta=true`, `effort-2025-11-24` beta) served `claude-fable-5-2` under `{type: "enabled", budget_tokens: 24576}` with 200s and thinking blocks. So either that path tolerates it or the refusal is newer than that call. Not verified on the plain API-key path.

Question: should the `anthropic_messages` projection move to `{type: "adaptive", display: "summarized"}` + `output_config.effort` (low/medium/high map 1:1), given that 4.5-and-older models 400 on `adaptive`? No per-model branch in core (providers §6, "no core branch on does this model reason"), so the answer is likely a row-data or model-cache signal, or a second dialect. Needs a live probe on an API-key row before deciding.