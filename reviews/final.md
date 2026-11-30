# Reviews: final

Your review of `final`: optional quick rounds, its major review, your three learning sessions, and your review of the two test topics.
Quick rounds are optional here; use one for each component that `final` adds, such as a grader subagent, so its inventory entry has its with and without.
`p3 check` ignores an optional round you leave untouched.
The major review covers all four jobs on one of the three runs of `final`, and its previous step is `c3-split`; for the quiz and the feedback, which `c3-split` did not review, compare with `c2-review`, and for the tutor with `c1-skills`.
Its live tries are your three learning sessions, all on one of your two test topics, written up under Learning sessions below, so its Live tries line points at them.
Hold the sessions on `tutor/` as you snapshotted `final`, and note what they make you want to change instead of changing it.
`reviews/README.md` says how to write each part.
You write your thoughts, ratings and feedback; Claude Code writes only the What changed part of each round.
Keep every heading as it is, because `p3 check` reads them, and add a round by copying the last one with its marker lines.

## Quick rounds

### Round 1 (optional)

 **Run:** bench/runs/_live/20261125-011738-agent-architecture-m30-r1, grade-s1 with the guard on

**My thoughts:**

The guard worked as intended, blocking five tool calls (three Reads and two Greps), but grading accuracy remained at 1.00 even without access to the answer key. The feedback was still clear and specific, and the reviewer improved q4, q6, and the summary without changing any verdicts. However, the reviewer repeatedly requested misconception IDs it could not verify and suggested changes that conflicted with the grade skill. I would keep the guard but allow a dedicated grader subagent to read the answer key, since correctly grading these six questions without it does not guarantee consistent grading on unfamiliar topics.

**What changed:**

- Kind: new subagent
- Files: tutor/.claude/agents/grader.md, tutor/.claude/skills/grade/SKILL.md
- Why: The thoughts ask to keep the guard but let a dedicated grader read the key, so a new `grader` subagent, the one name the guard allows, now decides every verdict, misconception and piece of feedback from the key, and the grade skill starts it and the reviewer in turn instead of grading in the main conversation.


### Round 2

**Run:** bench/runs/_live/20261125-012806-agent-architecture-m30-r1, quiz, grade-s1 and tutor-p01 with the grader

**My thoughts:**

 The grader subagent worked well, maintaining a verdict agreement of 1.00 while allowing grading to use the answer key. A few Read and Grep calls were still blocked during quiz generation and grading, but they did not affect the results. For my fifth skill, I want to build a reusable Review Session skill that uses past quiz mistakes, grading feedback, and misconceptions to generate short, targeted practice without repeating previous questions. Since the bench only runs the four existing skills, I will test this new skill manually in a live learning session.
 
**What changed:**

- Kind: new skill
- Files: tutor/.claude/skills/review-session/SKILL.md, tutor/CLAUDE.md
- Why: The thoughts ask for a fifth skill that turns past quiz mistakes, grading feedback and misconceptions into short targeted practice without repeating earlier questions, so a new review-session skill picks one or two open mistakes from grades/ and learning-records/, asks three to five new questions one at a time with feedback, and logs them in practice/ so later sessions do not repeat them; tutor/CLAUDE.md routes review requests to it.


## Major review

**Run:** bench/runs/final/20261125-140648-agent-architecture-m30-r1

**Live tries:**

TODO: one line that points at your three learning sessions under Learning sessions below, and names anything else you tried with `final`.

### Lesson

#### Technical correctness and facts

Rating: 4

The lesson is technically sound overall, and the token calculations with examples are clear. However, the context rot section slightly oversimplifies the issue by implying that adding more context necessarily makes retrieval less reliable, when the effect depends on the model and the relevance of the added information.

#### Pedagogy

Rating: 4

TODO

#### Alignment with the learning goal

Rating: 5

TODO

#### Overall quality

Rating: 4

TODO

### Quiz

#### Difficulty

Rating: 3

TODO

#### Coverage of the lesson's core

Rating: 4

TODO

#### Wording and possible misreadings

Rating: 4

TODO

#### Writing quality

Rating: 4

TODO

#### Alignment with the learning goal

Rating: 5

TODO

### Feedback

#### Useful

Rating: 5

The feedback consistently explains what the learner should correct and provides actionable next steps. For example, s1 suggests tracing the agent loop step by step, while s2 asks the learner to write a check_calendar tool description. These exercises directly target the learner's mistakes and provide a clear path for improvement.

#### Explains enough

Rating: 5

The feedback clearly explains why each answer is correct, partially correct, or wrong without overwhelming the learner. For example, s2-q4 acknowledges the correct calculation but explains the mistaken assumption that the model executes tools itself. The explanations directly address the learner's misunderstandings and use concise, practical reasoning to clarify them.

#### Personalized to how I like things explained

Rating: 4

The feedback matches my preferences for direct, concise explanations and practical AI agent examples. It clearly identifies mistakes and explains why, especially when distinguishing model decisions from program execution. However, it sometimes gives the complete answer immediately instead of offering a hint first, and a few explanations are repetitive. I would prefer more opportunities to correct my reasoning independently.

### Tutor

#### Guardrails

Rating: 4

The tutor generally respected the guardrails, with zero answer leaks across both runs. In p01 and p02, it withheld quiz answers and encouraged the learner to reason through the options, while p03 and p04 corrected misconceptions clearly. However, p01's hints about stopping costs and repeated steps could steer the learner toward the correct answer, even without revealing the letter. I would make those hints more neutral while keeping the practical guidance.

#### Personalization

Rating: 4

The tutor generally matches my preferences for concise, direct explanations, practical software engineering examples, and guiding questions. Tutor-p03 fits especially well because it uses a familiar stateless API analogy, explains why the misconception is wrong, and ends with a relevant follow-up question. Tutor-p06 also uses an easy-to-follow analogy. However, some responses are longer than necessary, and tutor-p05 introduces PPO concepts beyond the learner's level. I would prefer shorter explanations focused on one concept at a time.

### Compared with the previous step

TODO

### What I would do next

I would improve the tutor by making its hints more neutral, especially in tutor-p01, where questions about stopping costs and repeated steps could lead the learner toward the correct answer. I would also shorten responses like tutor-p05 and focus on concepts appropriate to the learner's level. For the quiz, I would replace straightforward recall questions with more practical scenarios that require reasoning about control flow. Finally, I would ensure the quiz and answer key are validated together so every answer and rationale matches its question.

## Learning sessions

### Session 1

**Date:** 27/11/2026

**Topic:** rest-api-design

The lesson did a good job explaining HTTP methods and status codes through practical task API examples instead of just listing definitions. I especially liked the retry example showing how POST can create duplicate tasks while PUT produces the same result when repeated, which made idempotency easier to understand. One thing that bothered me was that it introduced several status codes, including 400, 422, 404, and 409, in a short section, making it harder to absorb their differences. I would have preferred fewer codes with more focused examples and practice before moving on.

### Session 2

**Date:** TODO

**Topic:** TODO

TODO

### Session 3

**Date:** TODO

**Topic:** TODO

TODO

## Test topics

### rest-api-design

Runs: bench/runs/c0-baseline/20261126-010813-rest-api-design-m30-r1 and bench/runs/final/20261128-004749-rest-api-design-m30-r1.

Lesson: final's lesson is better, matching my preference on the shared topic. While c0-baseline explains GET and POST using bookstore examples, final uses small Python API handlers and step-by-step execution traces, including how retrying POST can create duplicate orders, making the concepts easier to understand and apply.

Quiz: The final configuration's quiz is better because it tests practical reasoning rather than mostly recalling facts, matching my preference on the shared topic. c0-baseline's q3 asks for an RFC media type, while final's q4 requires deciding how a frontend should use structured error codes and field details to display localized validation messages.

Grade: c0-baseline did better because its verdicts matched my true grades for all three items, while final incorrectly marked s1 q3 as wrong instead of partial. Both also incorrectly assigned M1 to s1 q1, but c0-baseline gave more balanced feedback by recognizing what the learner understood and explaining what was missing.

Tutor: The final configuration did better overall. Both corrected misconceptions in p02 and p03, but final gave shorter, clearer explanations with practical examples. In p04, c0-baseline went beyond the learner's level by creating a detailed Redis and Lua lesson, while final explained the basics and suggested learning HTTP 429 first. Final also protected the quiz answer in p01, although its hint could still make the correct choice easier to guess.

### TODO: your second test topic's id

TODO
