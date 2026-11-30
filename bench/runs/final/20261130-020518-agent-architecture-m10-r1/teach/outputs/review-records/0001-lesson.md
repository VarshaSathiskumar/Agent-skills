# Lesson 0001: review record

- Objective: O3, Explain context and memory in an agent: the context window, what is kept between steps and between sessions, and retrieval and notes as memory.
- Plan: drafts/0001-plan.md, 3 concept sections plus opening, worked example and summary, 1500 words budgeted; changes you made to the plan: none
- Writer: drafts/0001-writer-notes.md, 3 departures from the plan, 3 kept; items you put back after the writer: none
- Passes: 2, ended at the cap of two passes; review rounds started: 2; findings in round 1: 36 (7 facts, 13 pedagogy, 7 alignment, 9 quality), in round 2: 21 (1 facts, 10 pedagogy, 5 alignment, 5 quality)
- Draft: drafts/0001-context-and-memory.html
- Note: the pass 1 revision rewrote the body in one Write (CSS and structure kept) rather than by single Edits, because findings touched nearly every section. Pass 2 used Edits.

## Pass 1

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 3 | Context window, check | Six pages x 3,000 tokens exceeds the 8,000 limit | calculation | check now says three pages; page size 2,000 tokens throughout |
| F2 | 3 | Context window / Retrieval | Page size 3,000 vs 800; 96,000-token manual vs 8,000 limit | calculation | one page size (2,000); manual 240,000 tokens, "far more than our toy window" |
| F3 | 2, 4 | Context window | Hard limit failure case missing | https://claude.com/blog/context-management | added "a call over the hard maximum cannot go through, so the program must clear or summarize" |
| F4 | 3 | Figure 1 | Limit line at 9,000 on the bar scale; step 4 gap | calculation | limit line moved to y=50; answer tokens (200) shown in step 4 |
| F5 | 5 | Context window | Cost mentioned with no number or source | none | declined as a full calculation (length); kept as a mechanism sentence tied to the budget |
| F6 | 7 | Retrieval / worked example | `PAGES` undefined; index missing from worked example | calculation | added `PAGES` stub; index added to worked step 1 |
| F7 | 8 | Context window | Compaction cited to a page that does not mention it | https://anthropic.com/engineering/effective-context-engineering-for-ai-agents | compaction wording dropped; summarizing/context rot cited to the engineering article |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 2, 5 | Context window | Seven ideas in one section | partly: "attention budget" and "compaction" removed, cost cut to one clause; split declined (length cap) |
| F2 | 1, 6 | Context window | Mechanisms named before "context window" | clearing/summarizing now after the name |
| F3 | 5, 9 | Whole lesson | About 16-18 minutes of text | body rewritten shorter (about 2,000 words incl. hidden answers) |
| F4 | 4 | Context window check | Options not all fixes, right one longest | all options are fixes, hint-first feedback |
| F5 | 4 | Retrieval check | Matches the section's own Option A/B | new case: index titles |
| F6 | 2, 4 | Notes | Verification check tested, not notes | check now tests the note concept; guard moved into worked example |
| F7 | 3 | Retrieval | Why box restated example | now gives the mechanism and the trade-off |
| F8 | 6 | Whole lesson | token, system prompt, session undefined | token glossed in step 1, session glossed in S3, "system prompt" removed |
| F9 | 7 | Worked example | Index in context disagrees | worked step 1 includes the index |
| F10 | 7, 8 | Worked example | Mixed counts, no trace, unfaded task | intro fixed, steps traced; fading declined (length) |
| F11 | 8 | Warm-up | Recalls repeat quiz 0001 items | now recall records 0001 and the loop's stop condition |
| F12 | 9 | All checks | Full explanation on a wrong click | wrong click gives a hint only |
| F13 | 10 | Context window / Retrieval | Misconceptions left to chance | the "bigger window" line was added and then cut again for length in pass 2; hard limit stated as "toy" |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 4 | Context window | Token never explained; "attention budget" jargon | token glossed, "attention budget" removed |
| F2 | 1 | Retrieval | Retrieval not framed as memory | added "It is memory too: a store it reads from" and the retrieval-versus-notes sentence |
| F3 | 3 | Worked example | Index and note-read missing; contradiction | worked example now includes the index and reads the note |
| F4 | 7 | Practice | Reasons not practised | reasons added to every step; "Your turn" asks for them |
| F5 | 2 | Notes | Memory tool detail unneeded | cut to one clause |
| F6 | 6 | Worked example | Booking saved in a note | calendar is the one place for bookings; saved item is a preference |
| F7 | 8 | Several | Repeated points | repeated "two kinds" sentence removed, Why box trimmed |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | high | 3, 5 | Figure 1 | Limit line contradicts bar scale | limit moved to y=50 (20 units per 1,000 tokens) |
| F2 | medium | 5 | Whole lesson | Only one figure | added Figure 2 (Monday to Thursday) |
| F3 | medium | 7 | Whole lesson | About 15.5 minutes of text | body shortened, labels recomputed to 10 |
| F4 | medium | 8 | Context window | Leftovers paragraph | split into definition and problems paragraphs |
| F5 | medium | 8 | Misconception box | Box carries too much | shortened |
| F6 | low | 3, 5 | Figure 1 | Fifth bar label and spacing | relabelled "Much later", spacing 100 |
| F7 | low | 6 | Worked example | Repeated sentence | replaced |
| F8 | low | 9 | Go further | Compaction citation | description matched to the page |
| F9 | low | 9 | Go further | No community link | declined: no community URL seen in the session; relabelled as "Try it" in pass 2 |

## Pass 2

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 3 | Retrieval | "A few hundred tokens" for 120 titles is too low | calculation | "about 1,000 tokens of titles, sent on every call" |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 1 | Context window | Token and system prompt defined before the trace | system prompt removed; token glossed inside step 1 |
| F2 | 2 | Context window | Five ideas; split in two | declined: the lesson is at its length cap, and splitting needs a new example and check |
| F3 | 5, 9 | Whole lesson | Still long | "bigger window" sentence cut, reasoning in details trimmed; rest declined |
| F4 | 4 | Checks | Right option is longest | declined: lengths close; positions varied in S3 check |
| F5 | 4 | Notes check | Matches the Thursday example | declined: position moved to option C only |
| F6 | 2 | Notes | Official-record point in S3 | kept as one box, rewritten as a warning about a bad habit; also in the worked example |
| F7 | 6 | Retrieval, worked example | "identifiers", "source of truth" | replaced with plain words |
| F8 | 7, 8 | Notes | Save-versus-not-save never taught before the worked example | partly: the Monday note is now a preference, the worked example shows the contrast; no extra example |
| F9 | 8 | Worked example | Not a faded task | declined (length) |
| F10 | 10 | Notes | Stale note had no example | added "a certification can lapse while the note still says done" |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 3 | Lead, worked example | Three decisions promised, four done | worked example says "three decisions, one guard"; "Your turn" matches |
| F2 | 3 | Mission box, Retrieval | "Two kinds" then three ideas | mission box reframed: window plus two stores outside it |
| F3 | 5, 6 | Notes | Training status stored in a note shown as the example | Monday note is now a job record; box warns against saving training status as permission |
| F4 | 7 | Practice | Too little time for the decisions | declined: section minutes stay at 10 total |
| F5 | 8 | Several | The permission point made four times | "Your turn" solution shortened; summary line kept as the one-line recall |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | medium | 7 | Whole lesson | About 13 minutes of text | trims in S1, S2 and the solution; rest declined |
| F2 | medium | 8 | S1, S2, S3 paragraphs | Leftover paragraphs | "bigger window" removed; others declined |
| F3 | low | 3 | Figure 2 | Floating labels | labels moved to y=60, dashed link added under Monday |
| F4 | low | 5 | Figure 1 | 7,000 bar unexplained | caption says "after a few more pages and results" |
| F5 | low | 9 | Go further | No community link | relabelled "Try it" |
