# Agent architecture Resources

## Knowledge

- [Article: "Effective context engineering for AI agents" (Anthropic Engineering)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
  Primary source on context as a finite resource, context rot, compaction, notes and just-in-time retrieval. Use for: deciding what an agent keeps in context.
- [Docs: Context windows (Claude API docs)](https://platform.claude.com/docs/en/build-with-claude/context-windows)
  Official reference for what counts toward the window, how history grows per turn, and overflow errors. Use for: window mechanics and cost per step.
- [Docs: Memory tool (Claude API docs)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
  Official reference for client-side file-based memory across sessions, including path and size safeguards. Use for: designing saved notes between visits.

## Wisdom (Communities)

No community listed yet; none has been vetted this session.

## Gaps

- A vetted community where students can test agent designs.
- A good source on retrieval from long documents (search and chunking), for a later lesson.
