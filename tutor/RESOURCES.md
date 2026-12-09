# AI Agents and MCP Resources

## Knowledge

- [Article: "Code execution with MCP" (Anthropic Engineering)](https://www.anthropic.com/engineering/code-execution-with-mcp)
  Names the two token costs of MCP, tool definitions loaded upfront and intermediate tool results passing through the model, with the Drive-to-Salesforce transcript example. Use for: why MCP is expensive, and code execution as a fix.
- [Article: "Advanced tool use" (Anthropic Engineering)](https://www.anthropic.com/engineering/advanced-tool-use)
  Measured numbers: 58 tools across five servers at about 55K tokens, and what the Tool Search Tool saves. Use for: concrete token figures, tool search, programmatic tool calling.
- [Docs: "Scale to many tools with tool search" (Claude Code Agent SDK)](https://code.claude.com/docs/en/agent-sdk/tool-search)
  How deferred tool loading works and how `ENABLE_TOOL_SEARCH` configures it. Use for: a lesson on fixing the definition cost.
- [Docs: "How the agent loop works" (Claude Agent SDK)](https://code.claude.com/docs/en/agent-sdk/agent-loop)
  Turns, how the loop ends (a reply with no tool calls), `max_turns` and `max_budget_usd`, and the result subtypes such as `error_max_turns`. Use for: when an agent is done, turn and budget caps.
- [Docs: "How tool use works" (Claude docs)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works)
  The client-side agentic loop keyed on `stop_reason`, and the server-side loop's `pause_turn`. Use for: the loop's mechanics.
- [Docs: "Stop reasons" (Claude docs)](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)
  Every `stop_reason` value and what an application should do for each (named by the lesson reviewer; not yet read in full by the tutor). Use for: handling `max_tokens`, `refusal` and other non-final stops.
- [Article: "Building effective agents" (Anthropic)](https://www.anthropic.com/research/building-effective-agents)
  When to use an agent rather than a workflow, and "stopping conditions (such as a maximum number of iterations)". Use for: why agents need a cap.

- [Docs: "Define tools" (Claude docs)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools)
  A tool's `name`, `description` and `input_schema`; descriptions as "by far the most important factor in tool performance", with good and poor examples; `tool_choice` `auto`, `any`, `tool` and `none`. Use for: how the model chooses a tool, writing descriptions.
- [Article: "Writing effective tools for agents" (Anthropic Engineering)](https://www.anthropic.com/engineering/writing-tools-for-agents)
  Overlapping or vague tools confuse agents; choosing, namespacing and describing tools, and evaluating them. Use for: tool design for reliable selection.

- [Standard: RFC 9110, "HTTP Semantics" (IETF)](https://www.rfc-editor.org/rfc/rfc9110.html)
  The standard that defines HTTP methods, safe and idempotent (9.2), each method (9.3) and every status code (15). Use for: the authoritative answer on what a method or code means.
- [Docs: "HTTP request methods" (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
  Readable summary of GET, POST, PUT, DELETE, PATCH and the rest, with which are safe and idempotent. Use for: choosing a method.
- [Docs: "Idempotent" (MDN glossary)](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent)
  Idempotence is about server state, not the response; the DELETE-then-404 example. Use for: whether a call is safe to retry.
- [Docs: "HTTP response status codes" (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
  Every status code by class, with its own page for 201, 204, 404, 409 and 422. Use for: choosing a status code.

## Gaps

- No community listed yet; the learner has not been asked whether they want one.
