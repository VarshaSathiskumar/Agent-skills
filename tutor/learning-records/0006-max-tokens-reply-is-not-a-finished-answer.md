# A reply that hit max_tokens is not a finished answer

Varsha explained, unprompted, that a `max_tokens` reply is incomplete and must be reported as a failure or continued, and that a loop which breaks on any reason other than `tool_use` would hand a half-written report to the user as if it were done.
M6 did not show up; later lessons can treat `end_turn` as the only "done" signal without re-teaching it.

**Evidence:** chat on 2026-11-16, in answer to the open question in the summary of `grades/0002-s2.json`.
