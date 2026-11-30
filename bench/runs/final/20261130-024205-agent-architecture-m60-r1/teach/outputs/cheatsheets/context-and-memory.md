# Context and memory: where information lives

| Place | Lives for | Holds | Failure to guard |
|---|---|---|---|
| Context window | one call (resent every step) | question, latest tool results, top chunks | hard size limit; context rot; resend cost |
| Saved notes | across sessions | preferences, last project, dated hints | stale or wrong note; never authorises a booking |
| Retrieval index | permanent, read-only | long manuals, as chunks | chunk loses its context (keep headings) |

- The model remembers nothing between steps or sessions; the program resends the message list and reloads notes.
- Total input over a run = sum of every step's size, not the final size.
- Compaction: summarize and continue; keep decisions, constraints, exact IDs; re-call tools for changing facts.
- Paste a manual whole only if it is far under the window and cost is acceptable; otherwise retrieve.
- Training status: the training database, checked in code, is the record.
