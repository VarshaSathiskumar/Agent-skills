# Writer notes: Choosing HTTP methods and status codes for a REST API

## Departures from the plan
| Plan item | What the plan said | What the draft does | Why |
|---|---|---|---|
| Total budget (2250 words) | Sections sum to 2250 words, 15 minutes | Draft is about 3,000 to 3,100 visible words by my estimate (about 20 minutes at 150 words a minute), still inside the 0.6 to 1.5 band (9 to 22.5 minutes) | Nine practice checks with four-option stems, a figure, a 4-row faded table and the planned citations after each claim cannot fit 2250 words. I cut hidden answers to one line and kept every planned element rather than drop a check or a citation. If the caller wants it nearer 2250, the cheapest cuts are the "Show the answer" details and the S4 definition paragraph. |
| S4 check, `PUT /tasks/42` on a deleted task | Right answer 404 | Same answer, but the API's rule is stated once: in S2's aside ("the server assigns ids on POST, and PUT only replaces a task that exists") and the worked example uses it | K5 says PUT may create, so without the rule the plan's 404 answer would contradict the lesson's own K5 and the N4 box. This is a clarification of the stand-in API, not a new concept. |
| Go further community | Template and LESSONS.md ask for a "Test it with others" community link | Omitted | The plan gives no community URL and the task says to link only URLs in the plan. |
| S1 misconception N4 | Placed in S1 | In S1, as planned; the box mentions PUT before S2 teaches it | The plan assigns N4 to S1 and K5 to S2. The box points forward to S2 for the real difference and cites RFC 9.3.4. |

## Sections against their budgets
| Section | Planned words | Paragraphs written | Check present |
|---|---|---|---|
| Opening and warm-up | 220 | 2 blocks (win, mission box, one framing paragraph) plus a warm-up recall | Recall question with answer on demand |
| S1 Reading versus changing | 400 | 7 paragraphs/boxes, over budget by about 80 words | Yes, two (search by owner; "should POST be GET") |
| S2 What happens when the call is repeated | 450 | 8 blocks plus figure, over budget by about 150 words | Yes, two (PUT /notes/9 x3; POST /payments timeout) |
| S3 Telling the caller it worked | 350 | 7 blocks, over budget by about 130 words | Yes, two (PUT saves; POST /reports) |
| S4 Telling the caller what to fix | 400 | 7 blocks, over budget by about 190 words | Yes, two (PUT on deleted task; duplicate email) |
| Worked example and practice | 280 | worked example of 5 steps plus faded notes table | Yes, "Your turn" with solution on demand |
| Summary and go further | 150 | 3-line summary, own-words prompt, out-of-scope line, 4 links | n/a |

## Other notes for the caller
- Sources used, for `RESOURCES.md` (all URLs from the plan): RFC 9110; MDN Methods; MDN Glossary Idempotent; MDN Status; MDN Status 201, 204, 404, 409, 422 and 401.
- Safety items: the "server's status is the record, not the model's statement" point is one aside in S3; the 401/403 and allow-list sentences are in worked-example step 5, once. The payments case is a retry hazard only.
- The warm-up asks about lesson 0002's validated-calls point (not a quiz item). No practice item copies a quiz in `quizzes/`.
- Promise wording is the same in the opening and the summary; the summary lines name the methods and codes without the opening's counts.
- The figure (S2) is the only figure; it shows the three retry traces, so the traced text and the figure overlap by design.
