# An idempotency key must stay the same across retries

Asked how to retry a timed-out POST without duplicates, the learner was shown an idempotency key reused inside a retry loop. Asked what happens if a new key is made inside the loop, she answered correctly that each retry would look like a new request to the server and create a duplicate.
Later sessions can build on this; still open is where the key lives when the retry comes from the model issuing a new tool call rather than from a loop in the tool code.

**Evidence:** chat, 2026-11-27.
