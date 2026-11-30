# Writer notes: Choosing HTTP methods and status codes for a REST API

## Departures from the plan
| Plan item | What the plan said | What the draft does | Why |
|---|---|---|---|
| Go further | Template has other sources and a community to test skills | Primary source plus two cited sources (MDN status codes, RFC 9110); no community link | The plan names no community URL and I may only link plan URLs |
| S6 check, item 2 | "a user trying to create an order for a product that does not exist at `/products/77`" | Asks about a client opening `/products/77` that does not exist (404); an aside notes 422 when the missing id is inside a POST body | The plan accepts 404 for a missing URL resource; this keeps one unambiguous answer |
| S6 check, three items | One three-item check | Three single-question checks (Check 1 of 3 to 3 of 3) sharing one solution reveal; the one-sentence justification is built into each option | The template's check script handles one question per block |
| Worked example table | Six operations | Table has five rows; the sixth operation (ship a cancelled order) appears as the 409 failure of the "Mark shipped" row and as step 6 | The sixth is a failure case of the PATCH, not a new method |
| S1 | K1 says GET is idempotent | Not stated in S1; first stated in S3 ("every safe method is idempotent") | The term idempotent is taught in S3 |
| S5 and S6 "where length comes from" | S5: state table plus 202 variant; S6: five traced requests plus M2 trace | Both present; S6 uses short traces to keep one concept | No departure beyond brevity; see budgets |

## Sections against their budgets
| Section | Planned words | Paragraphs written | Check present |
|---|---|---|---|
| Opening and warm-up | 250 | 4 plus warm-up | Recall question |
| S1 GET | 500 | about 6 | Yes, two |
| S2 POST | 600 | about 6 plus figure | Yes, two |
| S3 PUT | 700 | about 7 plus figure | Yes, two |
| S4 PATCH | 600 | about 6 | Yes, two |
| S5 DELETE | 550 | about 5 plus table | Yes, one |
| S6 4xx codes | 650 | about 7 plus table | Yes, three |
| Worked example and practice | 450 | table, flow figure, faded task | Yes |
| Summary and go further | 200 | 3 | Prompt present |

I could not count words; the whole lesson is probably 3,800 to 4,200 words, inside the 2,700 to 6,750 window but under the 4,500 plan. S5 and S6 are the likeliest to be short.
