# Lesson 0002: review record

- Objective: O2, explain how an agent decides when it is done
- Passes: 2, ended at the cap of two passes
- Draft: drafts/0002-how-an-agent-decides-it-is-done.html

## Pass 1

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 3 | Warm-up | "6 times before it answers" can be read as 7 calls | calculation | "goes round its loop 6 times" -> "makes 6 model calls in total, the last one being its answer" |
| F2 | 3 | Exit 2 | a nonexistent order would return not-found, not a timeout | internal | "order 9999 that does not exist" -> "order 812 while the database is down" |
| F3 | 1, 5 | Exit 2, Why this works | a turn cap bounds calls, not spend or time | https://code.claude.com/docs/en/agent-sdk/agent-loop | "hard upper bound on cost and time" -> "bounds how many times the model is called; bounds cost only roughly"; budget cap noted in an aside |
| F4 | 4, 6 | Exit 1 check; misconception | cancel_order runs with no permission check; capped run can leave side effects | https://code.claude.com/docs/en/agent-sdk/agent-loop | check switched to a read tool; permission aside added; misconception box adds "report what ran" (aside later moved in pass 2) |
| F5 | 2, 9 | Exit 1 aside; Summary | max_tokens/refusal also leave the loop; end_turn is not proof of correctness | https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works | aside rewritten: only end_turn is done, and end_turn means "believes", not "right"; summary table says "finished, not proven right" |
| F6 | 2, 4 | Exit 1 aside; whole lesson | no consequence for max_tokens; no mention of context window filling | https://code.claude.com/docs/en/agent-sdk/agent-loop | max_tokens: "reports the others as failures"; context window: declined in the body, named as a later lesson in Go further to keep the 10 minutes |
| F7 | 7 | Exit 1 code | tool output must go back as a tool_result block | https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works | comment "run each tool; wrap each output in a tool_result block" added; trace says "in a tool_result block" |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 2 | Exit 2 | four ideas: cap, for-else, budget cap, result subtype | for-else -> plain counter; max_budget_usd and error_max_turns moved to an aside |
| F2 | 4 | Exit 2 check | right option matched the box's wording; same shape as the trace | replaced with the edge case: text-only reply on the last allowed turn |
| F3 | 4 | Your turn | repeated the same capped-failure case | replaced with a cap-sizing task (cost ceiling vs false failures), with a hint |
| F4 | 5 | whole lesson | too long; name paragraphs crammed with quotes | second quote in each name paragraph cut; summary bullets -> two-row table |
| F5 | 1 | Exit 2 | order 9999 example muddled (not found vs timeout) | database down, timeout |
| F6 | 6 | Warm-up, Exit 2 | caching, turn, agent loop, Agent SDK not defined | "ignoring caching" -> "assuming every call re-sends everything"; turn defined; SDK glossed at first use |
| F7 | 10 | Exit 1 aside, Summary | "finished" vs "correct" never named | aside: end_turn means the model believes it is done; summary row says "not proven right" |
| F8 | 9 | checks | wrong-option feedback gave the full correction, not a hint first | wrong-option feedback now names the mistake and asks a guiding question |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 6 | Exit 1 check | cancel_order run on the model's say-so teaches an unsafe habit | check uses a read tool; permission point added as an aside (moved to Go further in pass 2) |
| F2 | 3 | Exit 1 aside, Figure 1, Summary | "no tool request = success" contradicts the max_tokens aside | caption reworded; summary specifies end_turn; aside says only end_turn is done |
| F3 | 7 | Worked example and practice | practice judged exit by turn count; edge case untested | worked example looks at the last reply first; edge case moved into the Exit 2 check |
| F4 | 5 | Worked example | research agent and a labelling exercise; cap choice not taught | worked example uses the order agent; Your turn is choosing a cap with token numbers |
| F5 | 8 | Exit 2, practice | "capped run is a failure" repeated four times | second Exit 2 check replaced; answers trimmed |
| F6 | 3 | Exit 2 | not-found vs timeout | database down, timeout |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | medium | 5 | Figure 1 | caption claims only one exit; cap has no figure | caption reworded to "in the loop as first written" (Figure 2 added in pass 2) |
| F2 | medium | 2 | Figure 1 | "no"/"yes" labels at 16 units | set to 18 |
| F3 | low | 3 | Figure 1 | box widths 170 vs 160 | all boxes 160, arrows and labels recentred |
| F6 | low | 9 | Go further | no community line | declined: no community URL was opened this session; RESOURCES.md keeps it as a gap |
| F7 | low | 7 | whole lesson | ~11.5 min vs 10 | trimmed name paragraphs; section times re-set to sum to 10 |
| F8 | low | 6 | code blocks | long lines scroll | trailing comments shortened |
| F9 | low | 6 | checks | unequal option lengths | options rewritten to similar lengths |
| F10 | low | 8 | Exit 1 aside | max_tokens aside hints at a third exit | declined to cut (a correct fact the facts reviewer asked for); rewritten to tie back to end_turn |

## Pass 2

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 7 | Exit 1 check | check used get_invoice, but the agent has only get_order | lesson's own code | check uses get_order(812) with "Let me look that up for you" |
| F2 | 1, 2, 7, 9 | Exit 1 code, aside, Summary | code broke on any non-tool_use reason, contradicting the aside; stop-reason list incomplete | https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons | code now breaks only on end_turn and raises on any other non-tool_use reason; aside cites the Stop reasons page; that page added to Go further |
| F3 | 2, 4 | Exit 2 | an uncapped loop ends only at the context limit, or compaction keeps it going | https://code.claude.com/docs/en/agent-sdk/agent-loop | declined: context-window behaviour is listed as a later lesson in Go further, to keep within 10 minutes and one concept per section |
| F4 | 5 | Warm-up | prompt caching makes repeated definitions much cheaper | https://platform.claude.com/docs/en/build-with-claude/prompt-caching | declined: the warm-up states its no-caching assumption explicitly, and the numbers count tokens read, not dollars; caching belongs to the cost lesson |
| F5 | 3, 7 | Worked example | the counter raises after turn 10's tool has run, not on the turn-10 reply | lesson's own code | "and the code raises" -> "that lookup runs, and on the next pass the counter reaches 11 and the code raises" |
| F7 | 8 | Go further | How tool use works does not list every stop reason | https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons | annotation narrowed to "the loop"; Stop reasons page added |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 2 | Exit 1 | two asides add two more ideas | permission aside moved to Go further; stop-reasons aside kept short (a correct fact) |
| F2 | 2 | Exit 2 | max_budget_usd and error_max_turns add names | max_budget_usd moved to Go further; error_max_turns kept in the aside as the SDK name of this same cap |
| F3 | 1 | Exit 1 | "agent loop" and "turn" defined before the example | definitions moved after the trace |
| F4 | 6 | asides | Agent SDK used before defined; refusal unexplained | SDK mention removed from Exit 1; refusal no longer named |
| F5 | 5 | whole lesson; misconception box | too long; box packs three ideas | box trimmed to one idea; "report what ran" left in the worked example; length about 11.6 min, inside the bench's fit range |
| F6 | 8, 4 | Worked example and practice | worked example reuses the Exit 2 scenario; Your turn is a different skill | declined: the worked example applies the classification steps to a traced run, and the cap-sizing task is the mission's cost-vs-reliability decision; the opening now promises it |
| F7 | 10 | Exit 1 aside | "finished means correct" shown in no example | declined (low priority, length): named in the aside and the summary; a result-checking hook is listed as a later lesson |
| F8 | 9 | Exit 2 | no figure for the cap | Figure 2 added: the capped loop with "Stop: done" and "Stop: failed" |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 1, 3, 6 | Exit 1 code, aside, Summary | code treats max_tokens/refusal as done | code fixed (break only on end_turn, raise otherwise); summary row says "ends with end_turn" |
| F2 | 3, 7 | Your turn | cap-choosing not promised in the opening | opening adds "and weigh a turn cap against its cost" |
| F3 | 2 | Exit 1 aside | permissions aside off-objective | moved to a one-line pointer in Go further |
| F4 | 8 | Exit 2, practice, Summary | "capped = failure" and "judge by last reply" repeated | second check's answer trimmed to one clause; misconception box trimmed |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | medium | 5 | Figure 1 / Exit 2 | no figure shows the two exits | Figure 2 added in Exit 2; Figure 1 caption points to the counter |
| F2 | medium | 8 | Exit 1 first aside | three ideas in one note | reduced to the stop-reason catch and the "believes, not right" sentence |
| F3 | medium | 8 | Exit 1 second aside | permissions is a different concept | moved to Go further |
| F4 | low | 8 | Exit 2 box and aside | each carries two ideas | box trimmed; max_budget_usd moved to Go further |
| F5 | low | 6 | Summary table | empty header cell | first header labelled "Exit"; table kept (learner asked for tables when comparing) |
| F6 | low | 6 | checks | correct option second in both | moved to first in the Exit 2 check |
| F7 | low | 9 | Go further | primary source long; no community | sections to read named; community declined, as in pass 1 |
