# Lesson 0001: review record

- Objective: O3, Explain context and memory in an agent: the context window, what is kept between steps and between sessions, and retrieval and notes as memory.
- Plan: drafts/0001-plan.md, 6 concept sections plus worked example, 9000 words budgeted (sums to 60 minutes); changes you made to the plan: none (RESOURCES.md updated from its sources)
- Writer: drafts/0001-writer-notes.md, 5 departures from the plan, 5 kept (note path under the student's folder; community link omitted as the plan gave no URL; worked-example steps 1-2 later reordered to match the token table; illustrative counts labelled; promises repeated); items you put back after the writer: none
- Passes: 2, ended at the cap of two passes; review rounds started: 2; findings in round 1: 49 (facts 9, pedagogy 16, alignment 8, quality 16), in round 2: 38 (facts 5, pedagogy 16, alignment 6, quality 11)
- Draft: drafts/0001-context-and-memory.html

## Pass 1

Fixed: "250 times" -> "100 times"; 640 -> 700 tokens; manual 200 pages -> about 375 pages (matches the 200k/500-page ratio); CNC check now states a 200k window; handler no longer crashes on a missing folder; added "student_id comes from the logged-in session"; S2 step 3 is now a real tool call (check_training); prompt caching/pricing added as an aside; utm parameter removed from links; header preview of "four sentences" removed; lead no longer promises training status as one of three places; S1 error detail moved to an aside; S2 and S4 and S5 checks replaced with new cases; Recall 2 replaced; "attention" jargon replaced; 1M-window misconception box added; "S1"-"S6" prefixes added to headings; worked-example steps 1-2 reordered; Figure 3 box widths, Figure 4 overflow fixed.

Declined: hint-first feedback in checks (LESSONS.md requires immediate feedback; each wrong option already opens with a guiding question or reason); splitting S1, S2, S5, S6 into more sections (would break the 60-minute plan and renumber every cross-reference; the extra material was moved into asides instead); community link in "Go further" (no URL was opened in this session).

## Pass 2

Fixed: handler now maps the first `view /memories` to the student's folder (facts F1); training-status wording reconciled in lead and Figure 4 caption, and Figure 4 now draws the training database (facts F2, quality F1); Case B "five full manuals" -> "many manual sections" (facts F3); stop_reason aside corrected to Claude 4.5+ behaviour and the check wording adjusted (facts F4); "Why this works" in S3 now uses the sourced "attention budget" mechanism (facts F5); Recall 2 now recalls the agent loop; "like a saved note" removed from S4; Figure 3 label size and position; check label unified; caching sentence moved to an aside.

Declined (low or structural, second pass): further section splits, merging the two S3 misconception boxes, table-of-contents/Figure 2 redesign, community link, moving just-in-time retrieval out of S6, trimming the S5 traversal walkthrough (it is the program-enforces-rules point the mission needs).
