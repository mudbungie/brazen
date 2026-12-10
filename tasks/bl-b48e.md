+++
title = "Thinking arrives empty from claude-session-direct: ten thinking_delta events with no text and one signature per step — find out whether the provider can be asked for readable (summarized) thinking, and ask for it"
created = 1796444213
updated = 1796879279
claimant = "Bagpipes-brazen"
priority = 2
root_commit = "5969984c7c332086256b0e88bf4c438431e9946f"
+++
Seen 2026-12-04 on yog conversation dev/HollowPliers, model claude-fable-5-2, litany request `reasoning: high`. Every model step's response.json has a thinking block (`content_start … kind: thinking`), about ten `{"delta":{"thinking_delta":""}}` events and one `signature_delta`; the committed entry stores `{"type":"thinking","text":"","signature":null}`. So the model reasons and the seat has nothing to paint. Operator, verbatim: "There should be thinking."

Find out: (1) is the empty text what the provider sends, or is brazen dropping it — capture the raw provider stream for one call; (2) if the provider omits it by default, does its API take a request field for summarized/visible thinking on this model — read the current API docs, do not answer from memory — and send it; (3) the stored signature is null though a signature_delta arrived: is that a defect for replaying thinking on later turns? File the litany half separately if the fix is there. Seats: lernie bl-8b6a paints a live 'waiting on the model' line for the gap meanwhile.

---

Findings: (1) empty text is the provider's: brazen sent thinking {type:enabled,budget_tokens:24576} with no display (local capture against a 127.0.0.1 listener, built-in anthropic row, fake key); Claude 5+ default display is omitted per https://platform.claude.com/docs/en/build-with-claude/thinking 'Controlling thinking display'. (2) fixed: the typed thinking object now carries display:summarized (encode and count_tokens, one helper thinking_value). (3) signature: brazen emits signature_delta (bl-61a9); litany's staging sink drops it -> litany bl-f81b. A null signature makes brazen omit the block on replay, so the model loses prior reasoning inside tool-use turns; no 400. Follow-up bl-f05d: docs say type enabled is refused on 4.7+.
