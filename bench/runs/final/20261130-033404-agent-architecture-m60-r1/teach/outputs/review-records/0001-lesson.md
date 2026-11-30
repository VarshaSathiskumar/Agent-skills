# Lesson 0001: review record

- Objective: O3, Explain context and memory in an agent: the context window, what is kept between steps and between sessions, and retrieval and notes as memory.
- Plan: drafts/0001-plan.md, 6 concept sections plus opening, worked example and summary, 9,000 words budgeted; changes you made to the plan: none (sums and key-fact coverage checked; plan sources added to RESOURCES.md)
- Writer: drafts/0001-writer-notes.md, 6 departures from the plan, 6 kept; items you put back after the writer: none. One invalid `type="true"` button attribute was fixed by me; the memory tool command names the writer flagged were later confirmed by the facts reviewer (C11) against the memory tool page.
- Passes: 2, ended at the cap of two passes; review rounds started: 2; findings in round 1: 43 (facts 5, pedagogy 19, alignment 6, quality 13), in round 2: 29 (facts 7, pedagogy 8, alignment 5, quality 9)
- Draft: drafts/0001-context-and-memory.html

## Pass 1

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 3, 7 | 2. Between steps | Loop code ends at call 3, but trace had a call 4 and total 5,565 | context-windows page, draft's own loop | four calls -> three calls, total 3,865, Figure 3 redrawn with three bars and stray labels removed |
| F2 | 3 | Worked example, Your turn | Four tool definitions kept at 450 tokens | calculation from section 1 | 450 -> about 600; all call totals recomputed (8,450) |
| F3 | 3 | 3 and 6, worked example | 150k manual vs 40 manuals totalling 1M | calculation | bandsaw manual stated as the longest; total later set to 600,000 |
| F4 | 6 | 4. Trimming | Summary dropping training taught as the protection | memory-tool page | added: a summary is a hint, the program's records check is the guard |
| F5 | 2 | 4 and 5 | Notes as the remedy for lossy compaction missing | memory-tool page "Using with compaction"; Anthropic Engineering article | added a short paragraph with citation in section 4 |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 2, 5 | 5 | Section holds four ideas plus handler code | handler moved into a collapsed optional box; the section kept whole (not split into two sections) to keep the promised "six ideas"; the note-versus-permission part got its own h3 |
| F2 | 2 | 3 | Retry code, stop reason, attention budget | retry code deleted; stop-reason cut to one sentence |
| F3 | 2, 5 | 4 | Compaction and clearing taught together | clearing moved to its own h3 with its own example and "Why this works" box |
| F4 | 2 | 6 | Tool-description, hybrid, Claude Code aside | Claude Code aside deleted; hybrid shortened to one sentence; tool-description line kept short because the "settings" failure needs its fix |
| F5 | 2 | 2 | Caching aside and repeated "two ways" line | caching aside deleted; "two ways" line kept in bold only in section 5 |
| F6 | 3 | 5 | Subsection lacked a "Why this works" | box added |
| F7 | 4 | 1 | Second check repeats the table | new numbers with a tool result |
| F8 | 4 | 3 | Second check repeats the example | new case: 400 error with a 140k manual |
| F9 | 4 | 5, 6 | Checks answerable by matching | section 5 second check changed to a missing-note case; section 6 checks use new items; latency check replaced |
| F10 | 4 | 2, 5 | Right option stands out | wrong options given numbers or splits of equal specificity |
| F11 | 5 | 2 | Code and trace disagree | fixed with facts F1 |
| F12 | 6 | 1, 6 | Terms used undefined | one-line glosses added; "pre-computed retrieval" reworded |
| F13 | 7 | opening | Win named a place the big picture did not | added the "not memory" parenthetical and a records row in the worked example table |
| F14 | 7 | worked example | Out-of-order steps, no placement table | placement table added; step labels name the idea; order kept (it follows the request's timeline) |
| F15 | 1 | 1 | Token defined twice | informal definition shortened to a gloss |
| F16 | 8 | Warm-up | Recall 2 gave away quiz 0001 material | replaced with a loop-description question |
| F17 | 9 | all checks | No hint before explanation | script now nudges on the first wrong click and explains on a second click |
| F18 | 9 | 2, 5 | Repetition | caching aside and duplicate line removed; other repetition declined: the plan promised the permission point be restated at each use |
| F19 | 10 | 6 | No misconception box on citations | box added |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 3 | 1, 2, worked example | Tool definitions 450 vs four | same fix as facts F2 |
| F2 | 2 | 4 | Training example teaches the summary as protection | same fix as facts F4 |
| F3 | 7 | Your turn | No cost question, unneeded search | request changed to need the search; step 7 (cost) and step 8 (placement table, trimming) added |
| F4 | 2 | 3, 5 | Retry code and handler off-objective | retry code removed; handler collapsed as optional |
| F5 | 8 | many | Same point repeated | partly: duplicates removed, planned restatements kept |
| F6 | 1 | 6 | Retrieval not framed as memory | two sentences added contrasting notes and manuals |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | medium | 1 | Figure 3 | Duplicate 765 and dead elements | removed |
| F2 | medium | 3 | Figure 4 | Labels floating from arrows | repositioned |
| F3 | low | 3 | Figures 1 and 4 | Arrows not touching edges | endpoints set on the box edges |
| F4 | medium | 1 | Figure 1 | Label touching box edge | box widened |
| F5 | medium | 5 | Figure 4 | Caption mentions a program not drawn | labels "program writes" and "program reads" added |
| F6 | medium | 5 | Figure 2 | Repeats the table | declined: the bars show scale, the table the sums |
| F7 | low | 3 | Figure 4 | Dashed box unexplained | caption explains it |
| F8 | low | 5 | Figure 1 | Redundant bold sentence | declined: it is the promise the plan requires |
| F9 | medium | 8 | 3 and summary | Crams | stop_reason sentence shortened; summary bullet split |
| F10 | low | 6 | Worked example order | Order differs from taught | declined: steps labelled by idea number |
| F11 | low | 6 | Lead | Too long | win rewritten |
| F12 | low | 7 | Length | About 0.89 of request | no change needed |
| F13 | low | 9 | Go further | No community | declined: no community URL was opened this session; the page now says so |

## Pass 2

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 3 | 3, 6, worked example | 40 manuals at 1,000,000 plus overhead exceed a 1M window | context-windows page | manuals total set to 600,000 everywhere; cost $15 -> $9 |
| F2 | 7, 9 | 2 | "Forgotten append" story is not what the real API does | handle-tool-calls page | story rewritten (a later call lacking the result), code marked simplified with citation |
| F3 | 2, 5 | 2, worked example | Prompt caching not mentioned | pricing page | one parenthetical sentence in the worked example; full teaching declined as out of scope |
| F4 | 3 | 4 | Summary of about 28 words shown as 90 words | calculation | "about 30 words", 45 tokens, total 1,195 |
| F5 | 3 | 6 | 765 + 900 omits the 200-token index | calculation | recomputed as 965 + 900 plus search request and answer |
| F6 | 4, 2 | 3 | Output hitting the limit not covered | context-windows page | one sentence added on `model_context_window_exceeded` |
| F7 | 7 | 5 | Returned text simplified | memory-tool page | parenthetical note added |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 2, 5, 9 | 4 | Too many ideas | "Two safeguards" split into two short paragraphs and "structured note-taking" term dropped; split into separate sections declined (no third pass; the planned six-idea structure and times kept, time raised to 9 min) |
| F2 | 2, 5, 9 | 5 | Still dense | declined: no third pass; handler already collapsed and the section time raised to 9 min |
| F3 | 2, 7 | 4 | Training idea used before section 5 | second check changed to a deadline case; the training example in the main trace kept with the forward pointer |
| F4 | 2, 5 | 6 | Extra ideas after the name | declined as a one-line fix is not enough; the content is short and the plan asked for the hybrid |
| F5 | 4 | 4, 6 | Checks answerable by matching | section 4 second check replaced; the first checks kept |
| F6 | 4 | 3, 5 | Right answer in position 3 often | declined: positions already vary in most sections |
| F7 | 6 | 2 | "Billed" not defined | sentence added: you pay per input token on every call |
| F8 | 7, 8 | opening | Win names four places | lead reworded: three places plus "not memory" |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 3 | lead, summary | Four places versus three | reworded so three places plus one exception, in lead, figure caption, summary |
| F2 | 3 | 3 | "Next section" does not catch the error | sentence reworded to "shrink before the limit" |
| F3 | 2 | 5 | Handler off-objective | declined: already optional and collapsed; one-line cost |
| F4 | 7 | Your turn | No placement or trimming task | step 8 added |
| F5 | 8 | 2, 5 | Duplicate bold line | section 2 line reduced to a pointer |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | medium | 1 | Figure 4 | Labels nearly touch | repositioned |
| F2 | medium | 6 | code blocks | Long lines scroll | section 2 comments moved above the lines; section 1 left (wrapped by scroll) |
| F3 | medium | 3 | Figure 1 | Records system not shown | caption now says permissions are not memory; fourth box declined |
| F4 | medium | 5 | Figures 2 and 3 | Repeat the tables | declined: Figure 3 shows the growth, Figure 2 the scale |
| F5 | medium | 7 | Sections 4 and 5 | Times understated | headings changed to 9 min |
| F6 | low | 1 | Figure 4 | Text near box edge | shortened to "kept in the program's storage" |
| F7 | low | 2 | Figure 2 | Value labels far from bars | value labels moved next to the bars |
| F8 | medium | 8 | Sections 4 and 6 | Crams | section 4 split into two paragraphs; section 6 paragraph left |
| F9 | low | 9 | Go further | No community | declined: none opened this session; page says so, and the two docs links are labelled API documentation |
