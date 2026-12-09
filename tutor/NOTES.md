# Notes

## Objectives

- O1: explain where an agent's token cost comes from when it uses MCP (tool definitions loaded upfront; tool results passing through the context). Taught in `lessons/0001-why-mcp-eats-tokens.html` (5 minutes). Quizzed in `quizzes/0001.json` (3 items, written 2026-11-15); submission `s1` graded 3/3 in `grades/0001-s1.json`, with answers only and no reasoning shown. Met at this level; see `learning-records/0001-locates-both-mcp-token-costs.md`. None of M1 to M3 showed up.

- O2: explain how an agent decides when it is done (the model ends the loop with a reply that requests no tool, `end_turn`; the code ends it with a stopping condition such as a turn cap, which is a failure, not an answer). Taught in `lessons/0002-how-an-agent-decides-it-is-done.html` (10 minutes, requested 2026-11-16). Quizzed in `quizzes/0002.json` (2 items, written 2026-11-16: which exit ended a capped run, and the largest cap within a token budget); submission `s2` graded 2/2 in `grades/0002-s2.json`, with correct reasoning written for both. Met at this level; see `learning-records/0005-judges-agent-exit-by-last-reply-and-sizes-cap.md`. M4 and M5 did not show up. The grade summary left her an open question on a `max_tokens` reply; she answered it correctly in the chat (see `learning-records/0006-max-tokens-reply-is-not-a-finished-answer.md`), so M6 did not show up either. Follow-up asked: what goes wrong if the cut-off lands in the middle of a tool request. She answered correctly: the `max_tokens` branch catches it, a truncated `send_email` call may have missing or cut-off arguments, and code should run only fully validated tool calls. Raised on her own the idea of validating tool calls before running them, which leads into the planned lesson on permission checks for write tools. Asked next: what a complete, valid call could still need checked before it runs.

- O3: explain how an agent decides which tool to call (the model judges the request against the tool definitions it was sent and requests one or none, and the app runs it; a description that says what it returns, when to use it and when not makes the pick reliable, priced against the tokens a wrong pick wastes). Taught in `lessons/0003-how-an-agent-chooses-a-tool.html` (5 minutes, requested 2026-11-17). Quizzed in `quizzes/0003.json` (5 items, written 2026-11-24: which reply is valid when only some tools are sent, the daily token balance of a rewrite, which description change fixes a mis-pick, who runs a requested tool, and the token cost of one wrong pick). Targets M7 to M11. Submission `s3` graded 3/5 in `grades/0003-s3.json`: q1, q2, q5 correct; q3 wrong (M10), q4 wrong (M9). Not yet met: M9 (thinks the model runs the tool) is the first thing to work on, then M10; see `learning-records/0007-tool-choice-open-on-who-runs-and-where-overlap-sits.md`. M7, M8 and M11 did not show up. Left with her: trace a `get_forecast` call step by step, naming which side acts at each step.
  Review session on 2026-11-24 (`practice/0001-who-runs-the-tool-and-where-overlap-sits.md`): 4/4 right, M9 and M10 now corrected; see `learning-records/0008-model-requests-app-runs-and-overlap-fixed-at-its-source.md`. O3 met at this level.

- O4: choose HTTP methods and status codes when designing a REST API (method by effect on state and repeat-safety: safe, idempotent; success code by what the caller needs back: 200, 201 with Location, 204; error code by what the caller must change: 400, 422, 404, 409; 5xx resent only for idempotent methods, with a cap). Taught in `lessons/0004-rest-methods-and-status-codes.html` (15 minutes, requested 2026-11-25 with no length given). Lesson rule stated: 400 unreadable body, 422 a value not allowed on its own, 409 allowed values but conflicting state. Not yet quizzed. On 2026-11-27 she asked how to retry a timed-out POST without duplicates; answered with an idempotency key (one key per logical operation, reused on retry, server stores key and first response), and asked her where the key must be generated. She answered correctly that a new key per retry makes each retry look new, so it duplicates; see `learning-records/0009-idempotency-key-must-stay-the-same-across-retries.md`. Asked next: what happens when the model itself retries by requesting the tool again. Misconceptions the lesson targets (not yet given ids): DELETE is not idempotent because the repeat returns 404; 200 for everything with the error in the body; 400 for any bad request; POST is create and PUT is update.

## Misconceptions

- M1: MCP costs tokens only when a tool is called (definitions are billed on use, not per request).
- M2: a tool result can be filtered or skipped before the model takes it in (only the relevant part enters context).
- M3: data can pass from one tool to the next without going through the model.
- M4: the loop ending means the task succeeded (a run stopped by the turn cap counts as done).
- M5: the agent is done when its reply contains answer text (the loop reads the words, not whether a tool was requested).
- M6: any reply without a tool request is a finished answer (a cut-off `max_tokens` or a `refusal` reply counts as done).
- M7: shorter tool descriptions are always the cheaper design (counts the added tokens, not the wrong picks they prevent).
- M8: the model can request a function the app has, or one the system prompt mentions, even though it was never sent as a tool definition.
- M9: the model runs the tool itself (a `tool_use` reply already holds the result, or the model calls the API).
- M10: saying more about what a tool does is enough to stop an overlap, without saying when not to use it or fixing the tool it overlaps with.
- M11: the model must request a tool whenever tools are sent (answering in text is not an option).

## About the learner

- `MISSION.md` written on 2026-11-15 from her own answer: studying agentic AI and MCP to build practical agents (tool calling, RAG, multi-agent workflows), with an interest in tool communication, context management and token cost against reliability. No single concrete project named yet.
- Their first request was about MCP token use, and `PREFERENCES.md` names AI agents, backend systems, APIs and databases as the examples they relate to.
- The learner's name is Varsha (given with submission `s1`).
- Prior knowledge of tokens and context windows is assumed, not shown.
- Open question left with them after quiz 0001: what would have to sit between two tools so moved data never enters the model's context? Their answer leads into the fixes lesson.
  Answered "an orchestration layer should sit between the two tools instead of the model": the right shape, but not yet specific about what that layer is (code the model writes, run in an execution environment) or what the model still sees. Asked them who decides what the layer does.
  After seeing a three-line code-execution snippet, they restated correctly that the data stays out of the model and only a short status comes back, but did not answer the question asked (which one-line edit brings the 30,000 tokens back into context). Restating is not yet evidence; the question is still open with them.
  Then answered it correctly (`print(content)`, with the reason); see `learning-records/0002-output-of-code-decides-what-enters-context.md`. Then compared the two expensive versions correctly (read plus rewrite against read only); see `learning-records/0003-separates-read-cost-from-rewrite-cost.md`. Offered the fixes lesson and asked again what she is building, for `MISSION.md`.

- Predicted the reliability risk of on-demand tool loading unprompted; see `learning-records/0004-on-demand-tools-trade-tokens-for-discovery-risk.md`. She then answered that the lookup matches on the tool's name, description and metadata, that the developer controls those and the retrieval system controls what is returned, and concluded herself that clear descriptions matter for reliable discovery, not only for token cost.
- Session of 2026-11-15 ended at her request after quiz 0001 and this discussion. Nothing left open.

## Next

- Natural follow-up lesson: the fixes for O1's two costs (tool search for definitions, code execution or tighter tool output for results). She has already reasoned her way to the outline of both in the chat (learning records 0002 to 0004), so the lesson can move fast through the mechanisms and spend its time on the reliability side: writing tool names and descriptions that get found, and deciding what code should print back.
