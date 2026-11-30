# Lesson 0001: review record

- Objective: O3, Explain context and memory in an agent: the context window, what is kept between steps and between sessions, and retrieval and notes as memory.
- Plan: drafts/0001-plan.md, 3 concept sections plus opening, worked example and summary, 1,500 words budgeted; changes you made to the plan: none
- Writer: drafts/0001-writer-notes.md, 6 departures from the plan, 6 kept (all minor additions or restatements: one bar figure, a warm-up question, the S3 cost arithmetic, a four-option S1 check); items you put back after the writer: none
- Passes: 2, ended at the cap of two passes; review rounds started: 2; findings in round 1: 29 (facts 4, pedagogy 9, alignment 6, quality 10), in round 2: 25 (facts 5, pedagogy 10, alignment 3, quality 7)
- Draft: drafts/0001-context-and-memory.html
- Note: the lesson reads longer than 1,500 words (estimated about 1,900, inside the 0.6 to 1.5 band of 900 to 2,250). Section times were restated to sum to 10.

## Pass 1

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 2 | The window fills | No window size or limit stated | https://platform.claude.com/docs/en/build-with-claude/context-windows | none -> aside giving the maximum size and a token definition |
| F2 | 5 | Why this works (S1, S3) | Cost claim lacked mechanism; caching | same | "costs money" -> cost follows tokens sent each call; caching sentence added then removed in pass 2 as too dense |
| F3 | 3 | Finding the right page | "180,000" not the like-for-like total | calculation | 180,000 -> explicit sum, about 185,500 |
| F4 | 3 | Worked example | Brackets labelled "running total" but are window size | calculation | label -> "Window size after each step", sums shown in pass 2 |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 2 | The window fills | Window, rot, overflow codes in one section | rot moved to S3 Why box; error aside cut to one line |
| F2 | 2 | A new session starts empty | Roster point sits between example and name | roster paragraph moved to an aside after the Why box |
| F3 | 2 | Finding the right page | Hybrid and failed-query handling too | hybrid dropped from text and check; vague query kept as one sentence |
| F4 | 6 | The window fills | Token and system prompt undefined | one-line gloss added |
| F5 | 5 | Whole lesson | About 2,300 words, table repeats code | table deleted; aside, misconception box cut |
| F6 | 4 | S2 and S3 checks | S3 check double-barrelled; S2 gives away answer | S3 check made single-question; S2 case reworded |
| F7 | 5 | Worked example | Totals shown without arithmetic | arithmetic added |
| F8 | 7,8 | Summary | Four bullets vs "three ideas"; "Monday" mismatch | three bullets; prompt now says "next week" |
| F9 | 10 | S2/S3 | No misconception box on big window | declined: S3 Why box and check already address it, and length was over |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 1 | S3, Summary | Retrieval not tied to memory | "memory's read side" sentence and summary line added |
| F2 | 1,4 | The window fills | Tokens and the limit not taught in main text | token gloss added; limit in aside |
| F3 | 2 | S1 aside | API error detail off-objective | cut to one line |
| F4 | 3 | Header, Summary | Opening blurred session gap with retrieval; "Monday" | opening reworded; prompt fixed |
| F5 | 8 | Several | Note-is-not-proof said five times | aside shortened; worked example step 5 shortened |
| F6 | 6 | Worked example | Note stores a booking as fact | note now says asked about acrylic; calendar stays the source |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | medium | 7 | Whole lesson | About 2,100 words | table, misconception box, aside text cut |
| F2 | medium | 5 | Figure 1 | Repeats the table | table deleted, figure kept |
| F3 | medium | 8 | S1 aside | Four ideas in one aside | cut to one line |
| F4 | medium | 8 | S2, S3 | Roster and extras crammed | roster shortened to aside |
| F5 | low | 6 | Worked example | "(S1)" labels point nowhere | labels removed |
| F6 | low | 6 | Worked example | "Running total" label clash | label fixed |
| F7 | low | 5 | Whole lesson | Only one figure | declined: length |
| F8 | low | 2 | Figure 1 | Inconsistent unit labels | bare numbers on all bars, unit in title and caption |
| F9 | low | 9 | Go further | No community line | declined: no community found in session (noted as a gap in RESOURCES.md) |
| F10 | low | 8 | Lead | Lead sentence long | reworded slightly, kept one sentence |

## Pass 2

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 3 | S1 vs S3 | 4,000 vs 1,200 tokens for the same search | calculation | trace and Figure 1 changed to +1,200; total 6,700 |
| F2 | 1,5 | Why this works (S1) | Bigger window does not itself cost more | https://platform.claude.com/docs/en/build-with-claude/context-windows | "bigger window costs more" -> cost follows tokens sent per call |
| F3 | 2,4 | S1 aside | Window management not named | same | aside now names clearing and summarising |
| F4 | 3 | S3 | 185,000 not reproducible | calculation | explicit sum shown |
| F5 | 2 | S3 | How search finds pages | none | declined: planned out of scope (later lesson) |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 5 | Whole lesson | Still long | partial: caching, size sentence, API detail cut or moved to aside |
| F2 | 2 | S1 | Caching, size, errors | caching removed; size moved to aside |
| F3 | 2 | S3 | Rot, light index, notes retrieval | notes-retrieval sentence removed; rot in plain words |
| F4 | 2 | S2 / worked example | Roster a second idea | aside cut to one sentence |
| F5 | 4 | S1, S3 checks | Right option stands out | S3 options equalised and reordered; S1 kept (declined: all four options have the same form) |
| F6 | 4 | S2 check | Near copy of text | shortened; placement decision added in Your turn |
| F7 | 6 | S1 | System prompt undefined | gloss added |
| F8 | 5 | S1, S2 | Name paragraphs crowded | contents list and size removed from S1 paragraph |
| F9 | 10 | Whole lesson | Misconception box | declined: length |
| F10 | 9 | Checks | Hint-first feedback | declined: checks give reasons on click; feedback format is for graded work |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 7 | Your turn | Practice repeats a trace, win is a decision | Your turn replaced with a W/N/R/T placement task |
| F2 | 4 | S1, S3 | Cached rate, system prompt terms | caching removed; gloss added; rot plain |
| F3 | 8 | S2, worked example | Roster rule repeated | shortened in four places |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | high | 7 | Whole lesson | About 2,040 words | trimmed; stays within 1.5x band; times restated |
| F2 | medium | 5 | Figure 1 | Repeats code numbers | declined: kept as the visual the learner prefers |
| F3 | medium | 5 | Whole lesson | Add a second figure | declined: length |
| F4 | medium | 8 | S1 boxes | Too many ideas | caching and size dropped from boxes |
| F5 | medium | 8 | S2 aside | Crammed | cut to one sentence |
| F6 | low | 9 | Go further | No community | declined: none found |
| F7 | low | 6 | Checks, code | Answer position, long lines | S3 answer moved to first, S2 option shortened; code lines shortened |
