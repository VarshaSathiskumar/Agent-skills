# Separates the read cost from the rewrite cost of data moved between tools

Varsha compared direct tool calls with a code-execution snippet that prints the whole file, and explained unprompted that the printed version is still cheaper: the model reads the 30,000 tokens as input but no longer generates them as output for the next tool.
Later lessons can treat "input in" and "output out" as two separate costs she already tells apart.

**Evidence:** chat on 2026-11-15, after quiz 0001 was graded.
