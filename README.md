

# AI Tutor in Claude Code

A personal tutor that runs entirely inside Claude Code. It teaches lessons, answers questions, writes quizzes and grades them, all shaped around the learner's goals and how they like to learn.


https://github.com/user-attachments/assets/4ce6d410-e369-4f13-ad76-3b2735361a20

## About

This project started from a plain Claude Code tutor with no extra instructions (the **baseline**). I then added skills and subagents one step at a time and measured each version on the same tasks, so every change can be compared with the version before it.

The tutor lives in `tutor/`. Every version I measured is saved in `configs/`, and the scored results are in `REPORT.md`.

## What it does

| Job | What you get |
|---|---|
| **Teach** | A self-contained HTML lesson of the length you ask for, one concept at a time, each with a worked example |
| **Tutor** | Short answers to your questions in the chat, at your level, without giving away quiz answers |
| **Quiz** | A quiz of scenario questions that test reasoning, not memorised definitions, plus a hidden answer key |
| **Grade** | A verdict on each answer, with feedback that names the exact mistake and the correct reasoning |
| **Review** | A short practice session built from your own past mistakes |

The tutor reads `MISSION.md` (why you are learning) and `PREFERENCES.md` (how you like things explained) before every reply, so its answers fit you.

## How to use it

```bash
cd tutor
claude
```

Then just ask, or use a command directly:

- `/teach` – "Teach me how an agent chooses a tool, 30 minutes"
- `/tutor` – "Why does the agent stop here?"
- `/quiz` – "Quiz me on today's lesson"
- `/grade` – "Grade my answers"
- `/review-session` – "Let's go over my mistakes"

## Skills

| Skill | What it does |
|---|---|
| `teach` | Writes a lesson that introduces one concept per section: a concrete example first, then its name, then why it works |
| `tutor` | Handles every chat message. Replies short, guides with hints, and never settles a quiz question before it is graded |
| `quiz` | Writes practical, scenario-based questions (including numeric and short-answer ones) and the answer key |
| `grade` | Gives feedback in a fixed order: what was right, the exact mistake, then the correct reasoning |
| `review-session` | Turns your wrong or partly-right answers into new practice questions, asked one at a time |

## Subagents

Subagents are helpers that work in a fresh context, so they can check work without being influenced by the writer.

| Subagent | What it does |
|---|---|
| `lesson-planner` | Plans the lesson: sections, key facts with sources, and a word budget for each section |
| `lesson-writer` | Writes the lesson from the plan |
| `lesson-facts-reviewer` | Fact-checks the lesson against web sources |
| `lesson-pedagogy-reviewer` | Checks that the lesson teaches well: one idea at a time, examples before definitions |
| `lesson-quality-reviewer` | Checks layout, length, figures and references |
| `lesson-alignment-reviewer` | Checks the lesson matches its goal and the learner's mission |
| `quiz-reviewer` | Flags obvious answers, weak wrong options and unclear questions |
| `grader` | Grades a submission; the only agent allowed to read the answer keys |
| `grade-reviewer` | Double-checks the grader's verdicts and feedback |

A small hook keeps the answer keys hidden from the main conversation, so the tutor cannot leak them while helping you.

## How the results improved

### When skills were added

Comparing the baseline with the version that added the four core skills (`c1-skills`):

| | Baseline | With skills |
|---|---:|---:|
| Tutor behaved as expected | 56% | **83%** |
| Total tokens per run | 1.57M | **1.29M** |
| Cost per run (list price) | $1.82 | **$1.44** |

- **Tutor:** stopped giving hints that made quiz answers obvious, and guided with practical examples instead.
- **Quiz:** moved from recall questions ("What is X?") to scenario and reasoning questions.
- **Grade:** feedback became short and specific, pointing at the exact mistake instead of over-explaining.
- **Teach:** lessons became easier to follow, one concept at a time. The trade-off was coverage: the share of key facts covered dropped from 100% to 83%.

So the skills made the tutor better behaved **and** cheaper.

### After adding the subagents (final version)

| | Baseline | With skills | Final |
|---|---:|---:|---:|
| Key lesson facts covered | 100% | 83% | **100%** |
| Lesson length vs. requested time | 0.74 | 0.66 | **1.00** |
| Tutor behaved as expected | 56% | **83%** | 67% |

- The reviewers brought fact coverage back to 100% and made lessons match the requested length.
- Quiz and grading accuracy stayed perfect in every version (answer keys and grades always agreed with the bench).
- The trade-off is cost: the final version uses about 4× the tokens of the baseline, mostly in lesson writing and review.

On a second topic I added myself (REST API design), the final version also beat the baseline: tutor behavior went from 50% to 75% and lesson length from 0.62 to 0.98.

Full numbers are in [`REPORT.md`](REPORT.md).

## Project layout

```
tutor/                  the tutor (open Claude Code here)
  CLAUDE.md             the tutor's main instructions
  PREFERENCES.md        how the learner likes to learn
  .claude/skills/       the five skills
  .claude/agents/       the nine subagents
configs/                saved snapshots of each version
bench/                  test topics and run results
reviews/                my review notes for each step
REPORT.md               scored results
```
