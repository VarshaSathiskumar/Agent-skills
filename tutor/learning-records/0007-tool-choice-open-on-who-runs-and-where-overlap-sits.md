# Knows the model picks only from sent tools and prices a wrong pick; who runs a tool and where an overlap sits are still open

Varsha explained that the model cannot request a function never sent as a tool definition, and worked out both the daily token balance of a description rewrite and the cost of one wrong pick call by call.
Two misconceptions showed up: she picked the option where the model's next turn runs the tool itself (M9), and she fixed a mis-pick by adding detail to the right tool instead of narrowing the tool that wrongly fits (M10).
The next work on O3 is M9 first (the model only requests; the app runs the tool and returns a tool_result), then M10.

**Evidence:** quiz 0003, submission s3: q1, q2 and q5 correct (reason written for q1); q3 wrong with M10; q4 wrong with M9 (letters only for q3 and q4).
