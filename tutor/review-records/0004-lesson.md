# Lesson 0004: review record

- Objective: O4, choose HTTP methods and status codes when designing a REST API
- Plan: drafts/0004-plan.md, 4 concept sections, 2250 words budgeted; changes you made to the plan: none
- Writer: drafts/0004-writer-notes.md, 3 departures from the plan, 3 kept (length over budget but inside the bench band; aside that this API's PUT only replaces an existing task; no community link because the plan gave no URL); items you put back after the writer: none
- Passes: 2, ended at the cap of two passes; review rounds started: 2; findings in round 1: 41, in round 2: 37
- Draft: drafts/0004-rest-methods-and-status-codes.html

## Pass 1

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 8 | Reading versus changing | POST quote attributed to RFC 9.3.3 is MDN wording | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods | citation RFC 9.3.3 -> MDN Methods |
| F2 | 3 | Telling the caller it worked | new id 8 looks like a count when 42 exists | calculation | `Location: /tasks/8` -> `/tasks/43` |
| F3 | 2, 4 | Repeated calls / what to fix | 404 on a retried DELETE vs 404 meaning wrong id never separated | https://www.rfc-editor.org/rfc/rfc9110.html | added aside: retry 404 means already gone; 204 again also allowed (citation corrected in pass 2) |
| F4 | 1 | Worked example | "order the server finds them" unsourced; lock rule new | consistency | ordering claim removed; lock marked "a new rule, for this example" |
| F5 | 2 | What to fix (PUT check) | PUT can create per RFC; 404 answer rests on a distant aside | https://www.rfc-editor.org/rfc/rfc9110.html | PUT-on-deleted check removed; RFC create-or-replace shown in S2 mix-up box |
| F6 | 4 | What to fix | retry rule had no cap or POST-after-500 case | lesson 0002 | added cap tied to turn cap, and "after 500 on POST check first" |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 5 | Whole lesson | ~25 min against 15 | cut to one check per concept section, removed second checks in S1-S4, trimmed name paragraphs into tables |
| F2 | 1 | Opening | inventory of a dozen terms before any example | inventory paragraph -> stand-in sentence plus three questions |
| F3 | 7 | S1 mix-up box | PUT discussed before it is shown | box moved to S2 |
| F4 | 10 | S1/S2 | "PUT creates" never shown by example | S2 box gave the caller-picked-id case (shortened again in pass 2) |
| F5 | 2 | S1 name | HEAD/OPTIONS/TRACE and five citations | safe defined in plain words; extra methods dropped |
| F6 | 4 | S1 checks | second check matchable; distractors absurd | second check removed; distractors now two plausible POSTs |
| F7 | 6, 7 | S2 traces | 204/404 used before taught | plain-word gloss plus "taught in the next two sections" |
| F8 | 3 | S2 why | restated the definition | why -> fixed target vs "add one more" mechanism |
| F9 | 5 | S2 name | seven statements in one paragraph | trimmed to definition and list; /add_row and PUT/DELETE re-definitions dropped |
| F10 | 10 | S2 | safe vs idempotent never separated | added "idempotent is not safe" line |
| F11 | 4 | S2 payments check | rewarded an unpractised technique; odd case | replaced with `create_ticket` timeout case |
| F12 | 2 | S3 | three codes plus Location plus record aside | declined split (length); codes in one table after all three traces; Location glossed in its trace |
| F13 | 4 | S3 checks | answerable by matching sentences | replaced both with one `rename_task` case needing the agent's next step |
| F14 | 2, 5 | S4 | wall of seven codes plus retry rule | definitions moved to a table with next moves; 410 removed |
| F15 | 3 | S4 why | explained classes, not why four codes | why -> four different next moves |
| F16 | 4 | S4 checks | PUT check unfair; 409/422 rule worded two ways | PUT check removed; one rule wording used in aside, check, solution |
| F17 | 2, 5 | Worked example | ordering, 401/403, allow-list crammed in | ordering removed; permission step shortened (moved out of the steps in pass 2) |
| F18 | 6 | S1-S3 | RFC jargon; header, query string unexplained | plain definitions; one-clause glosses for header and query string |
| F19 | 8, 9 | Summary | lists codes, no table; three asks in one prompt | summary -> table; "what are you building" moved to closing |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 3 | Opening/summary | "one question per call" only fits methods | -> three questions, one per decision |
| F2 | 3 | S4/summary | 410 taught but listed as left out | 410 removed from S4; left-out list cut |
| F3 | 7 | S4/practice | "retry" in the win barely taught | 500 retry rule with cap; practice asks next move incl. a 500 |
| F4 | 8 | S1-S3 | DELETE-404, 200-for-everything, PUT definition repeated | duplicates cut; PUT defined once |
| F5 | 2 | Warm-up | recall served no part | warm-up -> lesson 0003 recall on who sends the request |
| F6 | 5 | S3 | token cost only asserted | contrast paragraph made the cost concrete (labelled design reasoning) |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | high | 7 | Whole lesson | ~22 min vs 15; section times wrong | cuts as above; section times relabelled |
| F2 | medium | 8 | Header | 115-word inventory | cut to two sentences |
| F3 | medium | 8 | S2-S4 | walls of codes | S3 and S4 tables with "agent's next move" |
| F4 | medium | 8 | Summary | ten-item left-out list | -> one "Next" line |
| F5 | medium | 5 | Figure 1 | figure repeats the list | declined: kept both; list is the trace, figure the comparison, for a visual learner |
| F6 | medium | 9 | Go further | RFC huge; no section 15 pointer | "use its contents: 9.2, 9.3 for methods, 15 for codes"; anchors not added because unverified |
| F7 | low | 9 | Go further | status link is an index; no community | labelled as index; community declined (no URL found this session) |
| F8 | low | 3 | Figure 1 | uneven spacing | declined: no overlap; low |
| F9 | low | 5 | Figure 1 caption | colours unexplained | caption explains rows and colours |
| F10 | low | 6 | Checks | right answer never first; aside order | right answer first in S1 and S4; asides placed after Why boxes |

## Pass 2

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 8 | S2 aside | RFC 9.3.5 does not speak about repeats | https://www.rfc-editor.org/rfc/rfc9110.html | cites 9.2.2 "might differ"; 9.3.5 claim removed |
| F2 | 9 | S2 aside | 404 on retry only means gone if you already sent the DELETE | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/404 | "on the retry of a DELETE you already sent for that same id"; first-send 404 could be wrong id |
| F3 | 2, 4, 6 | S2 check / S4 | title lookup fragile; Idempotency-Key not named; no cap on timeouts | https://www.ietf.org/archive/id/draft-ietf-httpapi-idempotency-key-header-07.html | answer: find own request by a reference; Idempotency-Key named as a draft; cap applies |
| F4 | 3 | S3 check | due date field never defined | calculation | check -> "title and status" |
| F5 | 5 | Mission box / S3 | the model does not read the code; the tool code does | unverified | mission box and contrast reworded: tool code reads the code and decides or passes a short result |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 2 | S4 | five codes plus retry policy; split in two | partly: retry paragraph -> 500 table row plus aside; split declined (length, cap) |
| F2 | 2, 7 | S2 | too many side ideas | PUT create paragraph cut; one mix-up box; forward codes kept with gloss |
| F3 | 2 | S3 | three codes in one table; 204 aside | declined: table comes after all three traces; aside is a safety point |
| F4 | 5 | S3/S4 | mix-up boxes repeat paragraphs | S3 box deleted; S4 box merged into Why |
| F5 | 4 | S2 check | right answer stands out by wording | options reworded to one shape, right one moved to the middle |
| F6 | 4 | S1/S3/S4 checks | stems match section wording | declined at the cap: low-impact rewrite of three checks |
| F7 | 5 | Whole | ~20 min | further cuts above; declined more (inside the bench band) |
| F8 | 6 | S1 | "wrapper", "verb", "normalised" | "verb" -> "method"; "normalised" -> "tidy"; "wrapper" kept (declined: lesson 0003 context) |
| F9 | 2, 7 | Worked example step 5 | permission as a fifth step; misattributed | step removed; one note line, attribution corrected to validated calls |
| F10 | 8 | Summary | own-words prompt too narrow | -> explain a call from a tool you would build |
| F11 | 9 | Whole | no Python code though preferred | declined at the cap: adding code would lengthen an already long lesson; offer in chat |
| F12 | 10 | S2 | PUT with a partial body invites a wrong idea | PATCH aside: `{"status":"done"}` alone would wipe the title |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 8 | S2 | DELETE-404 made three times | aside merged into the box |
| F2 | 8 | S3/S4 | boxes restate paragraphs | S3 box deleted; S4 box merged into Why |
| F3 | 1 | S2/summary | PATCH never named | one-line PATCH aside; "not covered" line |
| F4 | 3 | S4/summary | 500 has no row; summary row wrong | 500 table row; summary "Server error" row |
| F5 | 3 | Worked example | step 5 misquotes lesson 0002 | reworded to "fully validated calls", moved out of the steps |
| F6 | 7 | Practice | 2 min unrealistic; step 3 doesn't commit | practice 3 min (S3 2 min); step 3 commits to 200 |
| F7 | 2 | S2 | creating-PUT detour | paragraph removed |
| F8 | 6 | S2 check / aside | title lookup unsafe; 404 reported as "I deleted it" | own-reference lookup; report "no longer exists" |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | medium | 7 | Whole | ~20 min vs 15 | trimmed boxes and paragraphs; still around 18-20 min, inside the 9-22.5 min band |
| F2 | medium | 8 | S2 box | three ideas | one mix-up |
| F3 | medium | 8 | S4 server paragraph | bundle of leftovers | -> table row plus short aside |
| F4 | medium | 9 | Go further | status index weak | declined: kept, labelled as index |
| F5 | medium | 5 | Figure 1 | duplicates list | declined, as pass 1 |
| F6 | low | 8 | S3 aside, step 5 | leftover ideas; S3 box repeats | step 5 moved; S3 box deleted; record aside kept (safety) |
| F7 | low | 3 | Figure spacing | tight gaps | declined (low, pass 2) |
| F8 | low | 4 | Figure colours | colour-only meaning | declined (low, pass 2); caption names the change |
| F9 | low | 6 | Header | dense lead | declined (low, pass 2) |
| F10 | low | 5 | Figure labels | "6 (204)" ambiguous | -> "6 · 204" (one-line) |
| F11 | low | 9 | Go further | no community | declined: no URL found this session |
| F12 | low | 6 | Checks | answer positions | S2 right answer moved to the middle |
