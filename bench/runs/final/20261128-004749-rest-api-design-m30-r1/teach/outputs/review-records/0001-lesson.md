# Lesson 0001: review record

- Objective: O2, Choose appropriate HTTP methods and status codes for common REST API operations, explaining how each method behaves.
- Plan: drafts/0001-plan.md, 6 concept sections plus opening, worked example and summary, 4500 words budgeted; changes you made to the plan: none (checked: one concept, example and check per section; budget sums to 4500; every key fact K1-K13 is taught). Added the plan's sources to RESOURCES.md.
- Writer: drafts/0001-writer-notes.md, 6 departures from the plan, 6 kept; items you put back after the writer: none
- Passes: 2, ended at the cap of two passes; review rounds started: 2; findings in round 1: 41 (facts 7, pedagogy 14, alignment 7, quality 13), in round 2: 32 (facts 6, pedagogy 13, alignment 4, quality 9)
- Draft: drafts/0001-http-methods-status-codes.html
- Final: lessons/0001-http-methods-status-codes.html
- Not re-reviewed: the pass 2 revision was not read by a third round, as the cap requires.

## Pass 1

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 8 | 5 DELETE | MDN DELETE page does not say 404 on repeat or "client decision" | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/DELETE | MDN cited only for idempotent and 200/202/204; 404 and client decision moved to an uncited aside |
| F2 | 3 | Worked example | Cancel as DELETE then ship gives 404, not 409 | calculation | Cancel became PATCH status cancelled; added a purge DELETE row |
| F3 | 3 | Worked example | PATCH set-value row said "no by default" | calculation | now "yes here (sets a value)" and failure code added to step 4 |
| F4 | 5 | 5 DELETE | "safely read 404 as already gone" contradicts the caveat | calculation | reworded to "usually read as goal state holds", with the limit stated |
| F5 | 2 | 2 POST | Retry duplicate has no remedy; stale PUT needs If-Match | none fetched | declined for pass 1 (scope: later topic); stale-version check replaced by a plain state conflict |
| F6 | 6 | 4 PATCH | Handler lets client set any field | none | pass 1: handled in the PUT aside only; fixed fully in pass 2 |
| F7 | 7 | 3, 4 | PATCH on missing id raises KeyError; increment handler not shown | calculation | handler uses `.get` with 404; increment text says a different handler is used |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 2 | 6 | Five codes in one section | 405 and 401/403 moved to an aside; four traced codes kept; no split (time cap) |
| F2 | 4 | 6 | Checks repeat the section's cases | all three checks replaced with new cases (cut PUT body, PATCH on a missing order, cancel of a shipped order) |
| F3 | 6 | 6 | Version numbers and "semantically invalid" not introduced | version-number check removed; table wording dropped |
| F4 | 2 | 3 | PUT, idempotency and 201 in one section | PUT-creates-201 moved to an aside and its check replaced; not split |
| F5 | 4 | 3 | 201 check tests one stated fact | replaced with a new price-setting idempotency check |
| F6 | 2 | 4 | Increment trace is a second idea | shortened and moved after the PATCH name as its own paragraphs; kept because K7 needs it |
| F7 | 4 | 4 | Feedback calls PATCH non-idempotent "in general" | reworded to "depends on the body" |
| F8 | 2 | 5 | Auth sentence and 200/202 clutter the main line | both moved to asides |
| F9 | 4 | 5 | Check replays the example | replaced with a sign-out session case |
| F10 | 6 | 2 | "idempotent" used before it is taught | removed from the Why box |
| F11 | 2 | 1 | GET-body is an unshown extra | moved to an aside; second check replaced with a logout-link case |
| F12 | 8 | Worked example | Compressed list, not one traced operation | declined: the six rows each carry the four questions; time-box |
| F13 | 5 | Whole | Over budget | trimmed some text; sections 3 and 6 remain the longest; declined deleting "Show the answer" boxes |
| F14 | 9 | Opening, feedback | Overview too dense; hint before answer | overview cut to two sentences; generic hint added to wrong-answer feedback |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 3 | Opening | "four codes" lists five; handler promise broken | opening rewritten; "Most sections" used |
| F2 | 7 | Worked example | Cancel as DELETE contradicts 409 | same fix as facts F2 |
| F3 | 7 | Worked example | PATCH idempotent "no by default"; PUT failure "404 or 422" | row corrected; solution says 422 only |
| F4 | 6 | 3 | PUT handler trusts the body | aside added: allowed fields and caller check |
| F5 | 1 | 6, practice | 400 and 405 barely practised | added practice row 7 (400) and a 400 check; 405 stays a named aside |
| F6 | 2 | 1 | GET-body check is a side detail | replaced |
| F7 | 8 | 3, 5 | Same point stated several times | declined: the repetition is the planned recall; trimmed solution text |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | medium | 8 | Summary | Leftovers paragraph | cut to one aside |
| F2 | medium | 8 | Section 6 | One paragraph with four ideas | convention and 405 moved to an aside; 401/403 kept in that aside |
| F3 | medium | 6 | Section 6 checks | Labels and answers inconsistent | all labelled "Check yourself", each with an answer |
| F4 | low | 6 | Section 5 | Auth remark in the main line; one code block | aside added; request and handler split |
| F5 | medium | 3 | Figure 3 | No yes/no labels | labels added; caption covers the last "no" |
| F6 | low | 5 | Figures 1 and 2 | Figures repeat the prose | declined: the pair is the contrast; captions say what to compare |
| F7 | low | 4 | Figures 1 and 2 | Retry colour differs | Figure 2 uses the ok colour, and its meaning is in the caption |
| F8 | low | 3 | Figures 1 and 2 | Uneven spacing, dashed meaning unclear | caption explains dashes; spacing declined (low) |
| F9 | low | 7 | Section times | Times understate the words | labels changed |
| F10 | low | 8 | Opening | Wall of terms | cut |
| F11 | low | 9 | Go further | No community | declined: no vetted community URL found this session; recorded as a gap in RESOURCES.md |
| F12 | low | 9 | RFC link | Huge page | text says which parts to read |
| F13 | low | 6 | Section 2 | Long code line | wrapped |

## Pass 2

### lesson-facts-reviewer

| Finding | Check | Section | What the reviewer said | Source | What changed |
|---|---|---|---|---|---|
| F1 | 4 | 2 POST | Duplicate-POST failure with no remedy | https://docs.stripe.com/api/idempotent_requests | aside added with idempotency key, linked in the aside and Go further |
| F2 | 8 | 2 POST | "submits an entity..." is not on the POST page | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods | cited to the Methods page; POST page kept for the repeat clause |
| F3 | 6 | 4 PATCH | Mass-assignment | none | aside: fixed list of editable fields, and the server checks the caller before `plan` changes |
| F4 | 6 | Worked example | Who may mark shipped | none | clause added: staff only, checked from the session |
| F5 | 3 | 2 POST | `len+1` id reuse after a delete | calculation | code comment: teaching shortcut |
| F6 | 8 | 3 Why | RFC wording | https://www.rfc-editor.org/rfc/rfc9110.html | reworded to RFC 9110 section 3.1 wording |

### lesson-pedagogy-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 2 | 3 | Split PUT and idempotency | declined: second pass at the cap; moved the 201 side point into an aside in pass 1 |
| F2 | 2 | 6 | Split 4xx section | declined: same reason; the four cases each have a trace and check |
| F3 | 2 | 4 | Move the increment trace | declined: K7 needs it in the PATCH section |
| F4 | 2 | 2 | Location header in an aside | declined: one sentence; low impact |
| F5 | 4 | 1 | Keep one check | declined: the two checks test different cases |
| F6 | 4 | 2, 3, 5 | Checks match the example | declined: sections 3 and 5 checks use new resources; section 2 kept for the target-URL point |
| F7 | 4 | 2, 4 | Option lengths | declined: low |
| F8 | 5 | Whole | Over budget | declined deleting the answer boxes, which serve review; the lesson is within the 0.6 to 1.5 window |
| F9 | 5 | 3, 6 | Dense asides | declined: low |
| F10 | 6 | 2 | 202 and 204 not yet known | declined: the feedback explains them |
| F11 | 8 | Worked example | One traced operation | declined: same as pass 1 |
| F12 | 9 | Checks | Specific hint per option | declined: generic hint kept; per-option hints would rewrite every check |
| F13 | 10 | 3 | Misconception handling | declined: the aside and the mix-up box cover it |

### lesson-alignment-reviewer

| Finding | Check | Section | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 6 | 4 PATCH | Handler lets a client set `plan` | same aside as facts F3 |
| F2 | 7 | Practice | Justification not asked of the learner | practice prompt asks for the retry and idempotency justification; times rebalanced |
| F3 | 8 | 6 | Table repeats the four cases | table deleted |
| F4 | 8 | 3, 5 | Repeated idempotency point | declined: planned recall |

### lesson-quality-reviewer

| Finding | Severity | Check | Place | What the reviewer said | What changed |
|---|---|---|---|---|---|
| F1 | medium | 3 | Figures 1, 2 | Lost reply arrives at the client | dashed line stops short; label "never arrives"; caption explains |
| F2 | medium | 6 | Table of contents | Doubled numbers | list markers removed |
| F3 | medium | 8 | Section 3, 6 asides | Three ideas each | declined: the asides are separated by topic; low value |
| F4 | medium | 9 | Go further | Index page; cited pages missing | per-method pages and Stripe listed; community still missing |
| F5 | medium | 7 | Section times | Times understate | rebalanced to sum to 30 |
| F6 | low | 4 | Figures 1, 2 | Arrowhead colour | declined: low |
| F7 | medium | 5 | Tables | Tables repeat text | section 6 table deleted; worked-example table kept because it is the comparison |
| F8 | low | 9 | RFC anchor | No section anchor | declined: anchor not opened this session |
| F9 | low | 6 | Section 5 | Aside splits the sentence | declined: low |
