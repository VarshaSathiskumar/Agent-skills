# Writer notes: How an agent decides which tool to call

## Departures from the plan
| Plan item | What the plan said | What the draft does | Why |
|---|---|---|---|
| Go further | Primary source closes the lesson; template also has a community line | No community line | The plan names no community URL, and only plan URLs may be linked |
| Figure | The plan lists none | One small inline SVG in S1 (app and model, three arrows), about 25 words of labels | LESSONS.md asks for a figure where a picture shows a mechanism; the learner prefers visuals |
| Go further, closing line | One line for `tool_choice` `any`/`tool`/`none`; one line for namespacing, consolidating, `input_examples`, strict tool use | Merged into one "Not covered" paragraph that also names tool search and the permission-check lesson | Keeps the closing short; all items are from the plan's Out of scope |
| S2 | Wrong-pick frequency decides which side wins | Also gives no break-even number; only says it depends on how often the model guesses wrong | Avoids a new derived claim; recorded here so it is a deliberate choice |
| Lesson length | 750 words | Likely about 1,000 to 1,100 visible words (the toc, the code blocks, the table, four-option checks with answers and the figure labels count) | The plan's budget cannot hold two four-option checks and a table at 750; the draft is inside the bench's 450 to 1,125 word fit, but near its top. If it estimates over, cut the toc and the figure first |

## Sections against their budgets
| Section | Planned words | Paragraphs written | Check present |
|---|---|---|---|
| Opening and warm-up | 100 | 2 paragraphs, a meta line, a recall check | Recall question with answer on demand |
| S1 The model picks from the definitions it was sent | 200 | trace (definition, 4 steps, 2 + 2 line), figure, name paragraph, why box (about 3 paragraphs plus code) | Yes, four options, right one third |
| S2 A good description makes the pick reliable | 200 | trace (3 steps, rewrite, table), scale paragraph, name paragraph, why box, misconception box | Yes, four options, right one second |
| Worked example and practice | 150 | 5-step worked example, faded task with solution | Faded task with solution on demand |
| Summary and go further | 100 | 3 bullets, prompt, primary source, 2 sources, not-covered line | Not applicable |
