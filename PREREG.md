# Pre-registration: the length study

This file is for 598E students, for whom the length study is the required rider, and for 498E students who chose it as their stretch.
Everyone else can ignore it or delete it.

A pre-registration is a claim you write down, with the analysis that will judge it, before you can see the answer.
Its value is that the claim can be wrong in a way anyone can check, and that you cannot bend it afterwards to fit the numbers.
A clear "no difference as large as the one I cared about" scores as well as a confirmation, so you have no reason to hedge.

**Git history is how I will know the order.**
Fill in sections 1 to 4 and commit this file before the first of the eighteen length-study runs.
`uv run p3 check --final` reads `git log` and confirms that the commit came first.
After that commit, do not edit sections 1 to 4.
If something must change, add a dated entry in section 6 and leave the original as it was.
Section 5 you write at the end, after the runs and the comparisons.

Each section that needs your words ends with a marker line.
Replace that line with your answer; `uv run p3 check --final` fails while one is left.

The design is fixed: two configs, three lengths, three teach-only runs in each cell, on the shared topic.

| | 10 minutes | 30 minutes | 60 minutes |
|---|---|---|---|
| `c1-skills` | 3 runs | 3 runs | 3 runs |
| `final` | 3 runs | 3 runs | 3 runs |

```
uv run p3 bench --config c1-skills --only teach --minutes 10 --repeats 3
uv run p3 bench --config c1-skills --only teach --minutes 30 --repeats 3
uv run p3 bench --config c1-skills --only teach --minutes 60 --repeats 3
uv run p3 bench --config final --only teach --minutes 10 --repeats 3
uv run p3 bench --config final --only teach --minutes 30 --repeats 3
uv run p3 bench --config final --only teach --minutes 60 --repeats 3
```

After the runs, one blind comparison per length, each pairing only the study's teach-only runs at that length, three pairs each:

```
uv run p3 compare c1-skills final --job teach --teach-only --minutes 10
uv run p3 compare c1-skills final --job teach --teach-only --minutes 30
uv run p3 compare c1-skills final --job teach --teach-only --minutes 60
```

`--teach-only` matters at 30 minutes, where the ladder's full runs of `c1-skills` and `final` hold a 30-minute lesson too; it keeps them out, so every length is paired the same way.
These three sessions are your second blind comparison of the project, beside `c0-baseline` against `final`, and you make no other on top.
The numbers for every cell come from one command:

```
uv run p3 report --configs c1-skills,final --teach-only
```

---

## 1. Hypothesis

One or two sentences: as the requested length grows from 10 to 60 minutes, which config loses more quality, in which measure, and why you expect it.
For example: "The single-agent `c1-skills` loses more than `final` as lessons get longer, because one context writing a 60-minute lesson drifts from the plan, so its `teach_facts_correct` falls further from 10 to 60 minutes, and `final` wins more of the blind pairs at 60 minutes than at 10."
It should be something you could be wrong about.

I expect c1-skills to decline faster than final in teach_facts_correct as lesson length increases from 10 to 60 minutes. Since its 30-minute lesson already missed a key fact and crowded several sections, longer lessons may introduce more gaps, while the pipeline and reviewers in final should help maintain factual accuracy and structure.

---

## 2. The smallest difference that matters

Choose one primary measure now, so you cannot pick the better one afterwards, and say how large a difference in it would matter to a learner, and why that size.
Call it Δ (delta).

Know what three runs per cell can show before you choose.
There are three blind teach pairs at each length, and even 3 of 3 for one config has a two-sided sign-test p-value of 0.25, so no single length can settle a preference on its own.
Across all three lengths there are nine pairs: 8 of 9 gives a p-value of about 0.04, and 7 of 9 about 0.18.
An objective measure, such as `teach_facts_correct` or the judge's level fit, gives three numbers per cell, and you can see a difference only when it is larger than the spread between the three runs.
So choose a Δ that is large enough to matter and large enough for three runs to see.


My primary measure is `teach_facts_correct`, with Δ = 0.17, representing one missing fact out of six. I chose this threshold because missing even one key fact can affect the learner's understanding. Previous runs showed consistent scores within each configuration, suggesting this difference may be detectable across three runs, provided the run-to-run variation remains smaller than Δ.

---

## 3. The measures

Name each measure you will report, and how you will compute it.
At least these:

- **Your primary measure** from section 2, per cell, as the mean and the range of the three runs.
- **The blind comparison** of `c1-skills` against `final` at each length, one session per length, never across lengths, and `final`'s share of the non-tie picks at each.
- **Length accuracy:** `teach_length_ratio` per cell, the lesson's estimated reading time against the minutes requested.
  It is a rough estimate at 150 words a minute, and a "60-minute" lesson that is really 35 confounds every other measure, so say now what you will do with a cell whose lessons miss their length.
- **Cost against length:** tokens per minute of lesson for each config, and whether `final`'s overhead grows in step with length or faster.
  Say whether you divide by the minutes requested or by the estimated minutes.

I will use `teach_facts_correct` as my primary measure, reporting the mean and range across three runs per cell. For blind comparisons, I will calculate `final`'s share of non-tie picks against `c1-skills` at each lesson length. I will report `teach_length_ratio` for each cell, flagging lessons outside the bench's accepted range of 0.6 to 1.5 without excluding them from the analysis. For cost efficiency, I will divide total tokens by estimated reading minutes rather than requested minutes, so shorter lessons do not appear artificially cost-efficient.

---

## 4. The analysis, and what each result will mean

The comparison is the change from 10 to 60 minutes in your primary measure, for each config, read against the spread of the three runs.
Write the rule now.
This is the default rule, and you can tighten it, but do not loosen it after you see your numbers.

| The result | I will say |
|---|---|
| the two configs' changes differ by Δ or more in the direction I predicted, and the three runs' ranges at 60 minutes do not overlap | supported |
| they differ by Δ or more in the other direction, and the ranges at 60 minutes do not overlap | contradicted: the opposite holds on these runs |
| they differ by less than Δ | no difference as large as Δ on these runs, with the ranges reported |
| anything else | inconclusive with three runs per cell, and I say so |

Then name the threats to validity you will report (lecture 22): blinding failures (your could-tell share at each length), judge bias toward longer outputs (lecture 24), the rough length estimate, and three runs per cell.
Say which one worries you most for your hypothesis.

I will keep the default analysis rule without loosening or modifying it. The main threats to validity are blinding failures, judge bias toward longer outputs, approximate reading-time estimates, and having only three runs per cell. I am most concerned about judge bias toward longer outputs because final may achieve higher factual coverage simply by producing longer lessons, rather than because its pipeline and reviewers are more effective.

---

## 5. Outcome (write this after the fact)

What did each measure show, cell by cell?
Which row of the table in section 4 is it?
Did the lessons meet their lengths, and what did the cost per minute of lesson do?
What would you do next, and what would you want a reader to take from this?

## 5. Outcome

At 10 minutes, factual coverage was 0.72 (0.67–0.83) for `c1-skills` and 1.00 for `final`. At 60 minutes, both achieved 1.00. `final` won 2/2 non-tie blind comparisons at each length.

From 10 to 60 minutes, factual coverage improved by 0.28 for `c1-skills` and remained unchanged for `final`. This exceeded Δ = 0.17 in the opposite direction from my prediction, but the 60-minute ranges overlapped. Therefore, the result falls under the inconclusive row of my pre-registered rule.

At 10 minutes, length ratios were 0.91 for `c1-skills` and 1.17 for `final`, both within the accepted range. At 60 minutes, they were 0.49 and 0.78, meaning `c1-skills` fell short. Token cost per estimated reading minute decreased from approximately 42k to 16k for `c1-skills` and from 204k to 104k for `final`.

Next, I would reduce `final`'s review overhead while preserving its factual coverage and lesson quality. The results favor `final` in blind preferences and length adherence, but do not establish that it handles longer lessons better in factual accuracy. The missing 30-minute teach-only comparison and fewer runs than planned limit the conclusions.

---

## 6. Amendments

Dated entries only, one per change, each saying what changed and why.
Leave this section as it is if nothing changed.
