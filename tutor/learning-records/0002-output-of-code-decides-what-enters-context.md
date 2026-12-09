# With code execution, only what the code prints enters the model's context

Varsha identified, on the second attempt and without being told, that changing the snippet's last line to `print(content)` would put the whole 30,000-token CSV back in the model's context, because the printed output is the only thing that travels back to the model.
This is the core of the code-execution fix for O1's result cost, so the fixes lesson can start from it rather than introduce it.

**Evidence:** chat on 2026-11-15, after quiz 0001 was graded; the first attempt restated the mechanism instead of answering.
