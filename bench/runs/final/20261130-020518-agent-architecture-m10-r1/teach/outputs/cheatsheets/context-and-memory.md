# Context and memory in an agent: cheat sheet

| Idea | What it is | Lives where | Makerspace example |
|---|---|---|---|
| Context window | Everything the model is given on one call; finite, paid for per token on every call | In the call, rebuilt each step by the program | Manual page + calendar result appended during one request |
| Retrieval | Keep an index of titles and IDs; load one page with a tool only when needed | The manuals, written ahead and read-only | `get_manual_page("laser-cutter", "focus-calibration")` |
| Notes | The agent writes text outside the window and reads it back later | Files on disk, last between sessions | `notes/student_42.txt`: "last job: laser cutter, 3 mm acrylic" |

- Between steps, only what the program puts back is kept. Old tool results stay until cleared or summarized.
- A fuller window recalls worse (context rot, gradual) and cannot exceed its hard maximum.
- A note can be stale. Training status is checked by the program in the official record before booking.
- The calendar is where bookings are recorded; do not duplicate them in notes.

Sources: [Effective context engineering for AI agents](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents); [Context management](https://claude.com/blog/context-management).
