# Practice 0001: the model only requests a tool, and an overlap is fixed on the tool that wrongly fits

- Targets: M9 (the model runs the tool itself), from grades/0003-s3.json q4; M10 (adding detail to the right tool is enough to stop an overlap), from grades/0003-s3.json q3
- Lesson to reread: lessons/0003-how-an-agent-chooses-a-tool.html, "The model picks from the definitions it was sent" (M9) and "A good description makes the pick reliable" (M10)

## P1
- Tests: M9, plainest case: whether the model holds a result after asking for a tool
- Question: A currency agent's model replies with `stop_reason` `tool_use`: tool `get_exchange_rate`, input `{"from": "USD", "to": "INR"}`. At that moment, does the model know today's USD to INR rate? And whose code has to act next for it to know?
- Answer: No. It only has its own request; your app's code must call the exchange-rate API and send the rate back as a `tool_result`, and only then can the model use it.
- Learner: "No, the model has only requested a tool call and does not yet know today's exchange rate. The agent's host application (the harness) must execute get_exchange_rate and send the tool result back to the model in the next API call." Right.

## P2
- Tests: M9, the app's dispatch decides whether anything runs
- Question: A helpdesk agent sends the model a `close_ticket(id)` definition, but the app's runner is `TOOLS = {"get_ticket": get_ticket}` with no `close_ticket` function. The model replies with a `tool_use` for `close_ticket`, input `{"id": 81}`. Does ticket 81 get closed? One line on why.
- Answer: No. The model only asked; nothing runs unless the app finds and calls a function for that name, and here there is none (the app should return an error as the `tool_result`).
- Learner: "No, ticket 81 does not get closed because the model only requests the tool call, and the runner has no registered close_ticket function to execute it." Right.

## P3
- Tests: M10, plain case: adding detail to the right tool while the wrong one still fits
- Question: An admin agent has `list_users(filter)`: "Lists users matching a filter; returns ids, names and roles." and `get_permissions(user_id)`: "Returns the permission set for one user. Use for access questions." Asked "Can user 412 delete repos?", runs keep calling `list_users`. A teammate adds to `get_permissions`: "Covers all 40 permission types across every org." Does that fix the pick? If not, what would you change, and on which tool?
- Answer: Probably not: `list_users` still says it returns roles, which looks like an answer to an access question. Narrow `list_users` instead, such as "Returns who users are; not what they may do (use get_permissions)."
- Learner: "No. Adding coverage details to get_permissions does not resolve tool-selection ambiguity. Update list_users with an explicit exclusion: 'Do not use for permission or access questions; use get_permissions instead.'" Right; did not name what in list_users causes the overlap ("roles").

## P4
- Tests: M10, closer to her project: locating the overlap when the wrongly fitting tool's text is not yours to edit
- Question: Your agent uses a third-party MCP server's `search_docs`: "Searches all company documents.", which you cannot edit, beside your own `get_runbook(service)`: "Returns the runbook steps for one service." Asked "How do I restart the payment service?", it keeps calling `search_docs`. Where does the overlap come from, and what can you change to fix the pick?
- Answer: From `search_docs`, whose "all company documents" covers runbooks too. Since you cannot edit it, draw the boundary from your side: say in `get_runbook` (or the system prompt) that it is the tool for how-to-operate questions about a service, instead of `search_docs`; or stop sending `search_docs` if the agent does not need it.
- Learner: Named search_docs' broad description as the source of the overlap and, since it cannot be edited, rewrote get_runbook: "Returns operational instructions for a specific service. Use this instead of search_docs for service restart, recovery, and troubleshooting procedures." Right.
