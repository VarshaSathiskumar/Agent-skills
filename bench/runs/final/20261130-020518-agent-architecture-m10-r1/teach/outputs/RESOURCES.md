# Agent architecture Resources

## Knowledge

- [Article: "Effective context engineering for AI agents" (Anthropic Engineering)](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents)
  Primary source on the context window as a finite resource, context rot, just-in-time retrieval and note-taking outside the window. Use for: what to keep in context, what to load on demand, how long-running agents manage context.
- [Article: "Managing context on the Claude Developer Platform" (Claude blog)](https://claude.com/blog/context-management)
  Explains clearing old tool results and the memory tool, which stores notes in files that persist across conversations. Use for: how a full window is handled and how memory persists between sessions.

## Wisdom (Communities)

- None yet. The learner's university makerspace design team and its reviewers are the nearest community; ask about it later.

## Gaps

- No source yet for retrieval over long documents with search or embeddings (needed when an index of titles is not enough).
- No source yet on token counting and cost per request.
