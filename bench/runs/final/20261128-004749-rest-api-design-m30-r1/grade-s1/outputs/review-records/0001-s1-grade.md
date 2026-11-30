# Grades for quiz 0001, submission s1: review record

- Graded by: the grader subagent
- Passes: 2, ended at the cap of two passes
- Drafts: drafts/0001-s1-grades-v1.json to drafts/0001-s1-grades-v3.json
- Verdicts changed by the review: q3 (partial to wrong)

## Pass 1

| Finding | Check | Item | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 1 | q3 | `/orders` does not scope to user 15, so `partial` is too generous | Fixed: q3 is now `wrong`, misconception null; credit for the plural noun stays in the feedback |
| F2 | 6 | q3 | The "Try first" question was answered in the next sentence | Fixed: with q3 now `wrong`, the question is removed and the full URI appears only in the correction |
| F3 | 5 | q1 | No "Try first:" question on a wrong item | Declined: the grader gives a `wrong` item no question; the next step in the summary carries it |
| F4 | 5 | q2 | No "Try first:" question on a correct item | Declined: the grader gives a `correct` item no question |
| F5 | 9 | summary | Several ideas, an off-quiz example, too long, q3 gap omitted | Fixed: one idea, the quiz's own `/users/15/orders` example, one next step, shorter |

## Pass 2

| Finding | Check | Item | What the reviewer said | What changed |
|---|---|---|---|---|
| F1 | 5 | q1 | No guiding "Try first:" question before the correction | Declined: a `wrong` item gets no question under the grader's rules |
| F2 | 5 | q3 | Full answer follows immediately, no chance to self-correct | Declined: same reason as F1 |
| F3 | 5 | q2 | A correct item needs a follow-up question | Declined: a `correct` item gets no question |
| F4 | 7 | q1 | The same point is made twice | Fixed: the point is made once and the repeated closing clause dropped |

## Kept unchanged

q2 (verdict and feedback unchanged across all drafts); q1's verdict and misconception (only its wording changed in pass 2).
