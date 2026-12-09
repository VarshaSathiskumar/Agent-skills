# Judges which exit ended an agent run from the last reply, and sizes a turn cap to a token budget

Varsha traced a run whose final reply held answer text plus a tool request and explained, unprompted, that the tool request keeps `stop_reason` at `tool_use`, the tool runs, and the counter then ends the run as a failure. She also turned a 90,000-token budget at 12,000 tokens per call into a cap of 7, rounding 7.5 down and checking 84,000 against 96,000.
Later lessons can build on both exits of the agent loop; M4 and M5 did not show up, and M6 (a `max_tokens` reply is not a finished answer) is still untested.

**Evidence:** quiz 0002, submission s2, items q1 and q2, with reasoning written for both.
