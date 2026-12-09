# Lesson 0003: review record

- Objective: O3, explain how an agent decides which tool to call
- Plan: drafts/0003-plan.md, 2 sections, 750 words budgeted; changes you made to the plan: none
- Writer: drafts/0003-writer-notes.md, 5 departures from the plan, 4 kept (no community line, one figure, a merged "not covered" line, no break-even number); the fifth, a length of about 1,000 to 1,100 words, was not kept: I removed the table of contents before review, and the reviewers later counted about 1,580 words, so length was cut in both passes. Items you put back after the writer: none. The writer's report was cut off by a usage limit after both files were written; both were complete.
- Passes: 2, ended at the cap of two passes; review rounds started: 2; findings in round 1: 30, in round 2: 28
- Draft: drafts/0003-how-an-agent-chooses-a-tool.html
- After pass 2, I cut a few more words (meta line, warm-up answer, figure title, s2 trace wording, mix-up box, practice solution, footer) to answer quality F1 (high, length), with no change of content.
- Round 2's quality reviewer timed out once and was rerun on the same draft before any pass-2 revision.

## Pass 1

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 1 | S1 | "cannot request refund_order" and "invisible" overclaim; models can name unsent tools | https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works | "cannot"/"invisible" -> "nothing to match"; feedback says an unknown name fails the app's lookup and nothing runs |
| F2 | 3 | S2 | Word and token counts disagree (30 vs 25 words; "saved 80" is the total, not the saving) | calculation | Table removed; mix-up box gives about 70 extra tokens (then 55 in pass 2) |
| F3 | 2 | whole | Parameters and consolidation missing as fixes | https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools | Consolidation named in the closing "Later" line; declined a parameter sentence: too long for a 5-minute lesson |
| F4 | 2, 6 | S1, S2 | Prompt also steers the pick; read-only tools still need an ownership check | https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools, https://genai.owasp.org/llm08/ | Why box: "system prompt and the conversation can steer the pick too"; aside on checking the signed-in user owns the order |
| F5 | 3 | Worked example | "Dana's orders from March" has no id or year | calculation | -> "customer 552 in March 2026" |
| F6 | 5 | S2 | "much rarer" is a slogan; no break-even | calculation | Table removed; break-even "about 1 in 6" added in the mix-up box (moved to the worked example in pass 2) |
| F7 | 7 | S1 | tool_use block lacks id; tool_result carries it | https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works | Added "id": "toolu_01..." and "a tool_result carrying the same id" |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 5 | whole | About 2,000 words for 5 minutes | Table, input_examples paragraph, toc, long docs quotes and the long "not covered" paragraph cut; traces shortened |
| F2 | 2 | S1 | Three ideas in the naming paragraph (definition, request vs run, tool_choice) | tool_choice term removed; naming paragraph cut to two sentences; Why box third sentence dropped |
| F3 | 2 | S2 | Description, recipe and cost trade-off in one section; table before the name | Table and input_examples removed; cost kept only in the mix-up box |
| F4 | 5 | S1, S2 | Naming paragraphs pack 4 to 6 claims and 3 citations | Each cut to a definition plus one or two citations |
| F5 | 4 | S1 check | Right option echoes the Why box and is the only hedged one | Options rewritten to equal length and shape; Why box wording changed |
| F6 | 4 | S2 check | Right option repeats the recipe wording | Replaced with four candidate descriptions, each missing one part, the learner picks the complete one |
| F7 | 6 | whole | registry, input_examples, tool_choice and a list of 8 unglossed terms | registry -> "the app's own list of functions"; input_examples and tool_choice dropped; closing line cut to three items |
| F8 | 8 | Opening, practice | The win (rewrite two vague descriptions) is never practised | "Your turn" now gives a vague pair (get_order / get_invoice) to rewrite and price |
| F9 | 9 | checks | Feedback gives the answer, no guiding question first | Every wrong option's feedback opens with a guiding question |
| F10 | 7 | S1 | One-tool example shows no choice between tools | S1 example now has two tools (get_order, get_product); declined the full reorder to keep S1's request-vs-run point and the refund check |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 7, 3 | Opening, practice | Learner never rewrites a vague description | "Your turn" gives a vague pair to rewrite; "first time" removed from the win |
| F2 | 1 | Summary | Own-words prompt is about cost, not the pick | -> "how does the model choose between get_order and get_invoice, and why does a vague pair make it guess?" |
| F3 | 4, 2, 8 | S1 | Re-traces lesson 2's loop; figure | Steps 2 and 4 cut to a reference to lesson 2; figure kept (the learner prefers visuals) |
| F4 | 2, 4 | Warm-up | Recalls something already shown; wrong recall | Warm-up now recalls her own conclusion in record 0004; 30 s |
| F5 | 3 | Mission box | "Two ideas" but summary has three | Summary cut to two bullets; mission box reworded (pass 2: one mission sentence) |
| F6 | 8 | S2, worked example | 80-vs-400 trade-off stated six times | Table removed; trade-off in the mix-up box and the worked example's price step only |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | high | 7 | whole | About 1,580 words, about 10.5 min | Cuts as above |
| F2 | medium | 6 | code blocks | Lines too wide, scroll sideways | All code lines broken at about 45 characters |
| F3 | low | 6 | header | Table of contents missing | declined: removed on purpose for length |
| F4 | low | 1 | Figure 1 | Box text margin tight | Boxes widened to 170, arrows shortened |
| F5 | low | 5 | Figure 1 | Repeats the list | declined: list shortened instead (alignment F3) |
| F6 | medium | 8 | S1 naming paragraph | Three ideas, tool_choice untaught | tool_choice removed; two sentences |
| F7 | medium | 8 | Go further | About nine undefined terms in one paragraph | -> one line with three items |

## Pass 2

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 1 | S1 Why box | "The model only ever sees text" is false (images, documents) | https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls | -> "The model knows only what it is sent" |
| F2 | 3 | Worked example | 30 words stated, 25 counted; token ratios inconsistent | calculation | -> "25 words, about 38 tokens", one ratio (1.5 tokens a word) used throughout; s2 -> about 55 tokens |
| F3 | 3 | S2 | Trace says name and phone, rewrite says name, email and phone | draft text | Trace -> "a name, email and phone" |
| F4 | 4, 5 | S2 | Rewrite shown as a guarantee | https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools | Added "A rewrite lowers the miss rate; it does not remove it, so compare a few runs before and after." Declined is_error and retry caps: lesson 2 covered caps, and there was no room |
| F5 | 2 | whole | Parallel tool calls, tool_choice auto, judgement vs match | https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools | "matches" -> "judges" in the summary; no-tool choice tied to end_turn. Declined parallel calls and tool_choice: out of scope at 5 minutes |
| F6 | 7 | S1 | order_id has no schema to come from | https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls | Definitions shown as get_order(order_id), get_product(product_id) |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 5, 9 | whole | Still about twice the length; repetition | "Show the answer" removed under both multiple-choice checks; mission box, mix-up box, "Later" line and footer cut; worked-example price rule moved |
| F2 | 2, 5 | S1 | Loop mechanics and permission aside crowd the pick | Step 3 cut to one clause; aside shortened to one sentence, kept because it is the safety habit facts F4 asked for; steer clause kept because it is the facts correction |
| F3 | 4 | S1 check | Right option shares "nothing to match" with the Why box | Why box -> "is not a choice it can make"; option -> "No refund tool was described" |
| F4 | 6 | S1 | input_schema named but unused | declined: the schema now shows as (order_id) in the example, which facts F6 asked for |
| F5 | 2, 5 | S2 | Break-even duplicates the worked example | Break-even moved out of the mix-up box into the worked example's price step |
| F6 | 4 | S2 check | Right option is the only complete one, last and longest | Right option moved to third; last distractor lengthened. Declined further rewrites: each distractor missing one part is the skill being tested |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 3 | header, times | Times add to 5.5; length over | Practice relabelled 1 min (now 5.0); cuts as above |
| F2 | 8, 2 | S2 check | find_files item drills the same skill a fourth time | declined: S2 needs its own check; reworked as a pick-the-complete-description item |
| F3 | 8 | S1 | "Model requests, app runs" made five times | Both "Show the answer" boxes removed; step 3 shortened |
| F4 | 1 | S1, summary | No-tool choice thin, not tied to lesson 2 | 2 + 2 line ties it to end_turn; summary bullet "requests one, or none" |
| F5 | 5 | S1 | MCP server supplies the definitions | Added "With MCP, the server supplies these fields, so you choose between its author's words." |
| F6 | 7 | Worked example, practice | Pricing method never stated | Price step states words × about 1.5 tokens and the break-even; solution shows (35 − 6) × 1.5 ≈ 45 |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | high | 7 | whole | About 1,109 visible words (about 1,270 with answers), over 1.5× | Cuts as above, plus the final trims listed at the top |
| F2 | medium | 5 | Figure 1 | Repeats the list | List step 3 shortened; figure kept for the learner's visual preference |
| F3 | medium | 6 | header | Table of contents missing | declined: length |
| F4 | low | 3 | Figure 1 | Arrows 5 units short, uneven spacing | declined (low, pass 2) |
| F5 | low | 4 | Figure 1 | Accent on model while caption names the app | declined (low, pass 2) |
| F6 | medium | 8 | Mix-up box, "Later" line | Box crams four things; three later topics | Box cut to the claim plus numbers; "Later" line cut to two items |
| F7 | low | 2 | Figure 1 | Small on a phone | Arrow label 1 -> "1 question + tools" (one-line change) |
| F8 | low | 9 | Go further | Say which part to read; no community | "its best-practices part on writing descriptions" added; no community link was found in this session |
| F9 | low | 5 | Worked example | Word counts off | Fixed with facts F2 |
| F10 | low | 6 | Mission box | Restates ideas, not the mission | -> "Every tool you add to an agent costs tokens and risks a wrong pick; today you see how to keep both in check." |
