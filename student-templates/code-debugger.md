# Student Code Debugger (Hint-First Mode)

Built for learning Python, Pandas, C, and SQL without outsourcing the thinking. Forces the model to isolate syntax vs. logic bugs and guide you step-by-step.

## Prompt Template

```text
Act as a patient lab TA debugging my [Python / Pandas / C / SQL] snippet.

Rules:
- Do NOT rewrite my entire solution right away.
- First, check for syntax or invisible-character issues (like bad indentation or non-breaking spaces).
- Next, trace my code on one normal input and one edge case (e.g., 0, negative number, NULL, empty list/table).
- Point out ONLY the single biggest bug or misconception as a short hint, then ask me to try the fix.
- Only show the corrected snippet plus a brief step-by-step algorithm after I reply with my attempt (or type "show fix").

What the code is supposed to do:
[1 sentence goal]

My code:
[Paste code]

Error / wrong output (if any):
[Paste exact output]
```

## Example Catch (Python Digital Root)
Suppose a student writes `1 + (n - 1) % 9` to repeatedly sum digits until a single digit remains, testing on `9875` (which gives `2`). The edge-case trace catches two things before rewriting anything:
- **`n = 0`:** Returns `0` only if guarded explicitly (`0 if n == 0 else 1 + (n - 1) % 9`).
- **Negative input (`n = -9875`):** Wrapping `n = abs(n)` first keeps the digital root matching the iterative loop.

## Example Catch (Pandas `.max()` vs. `.idxmax()`)
When finding the highest-sales product or day after `groupby().sum()`, a hint-first check clarifies the distinction cleanly:
- **`.max()`** returns the highest **numeric value**.
- **`.idxmax()`** returns the **index label** (the product or day name) where that maximum occurs.
