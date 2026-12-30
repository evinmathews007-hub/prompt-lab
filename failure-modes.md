# LLM Failure Modes & Prompt Fixes

Real issues caught while using AI tools for coursework, SQL/Python debugging, and business software prototyping—paired with the wording that reliably fixes them.

| Failure Mode | What Went Wrong | Exact Constraint Added |
| :--- | :--- | :--- |
| **1. Agreeing with a wrong premise** | Leading questions ("Is the total X?") pushed the model to say "Yes" before computing line items independently. | *"Recompute from the raw inputs step-by-step first. Do not state whether my answer is right or wrong until the final line."* |
| **2. Blindly trusting a spreadsheet subtotal** | Asking to explain a costing sheet missed that the printed "total" cell omitted one major material category entirely. | *"Audit every formula and reconcile subtotals against underlying line items before summarizing. Flag omitted rows, hardcoded leftovers, and unit mismatches."* |
| **3. Spoiling code during exam prep** | Asking "fix my Python/SQL code" dumped a finished solution I didn't actually internalize for viva/exams. | *"Give only a 1-line hint about the bug location or edge case first. Wait for my retry before showing the corrected code."* |
| **4. Missing invisible copy-paste bugs** | Snippets copied from chats or docs contained non-breaking spaces (`\u00a0`), causing indentation errors that looked visually identical to normal spaces. | *"Inspect for syntax, indentation, and hidden whitespace issues separately from logic errors."* |
| **5. Missing zero / boundary edge cases** | A mathematical shortcut formula for iterative digit summing (`1 + (n - 1) % 9`) broke when `n = 0` or negative inputs appeared. | *"Test every function mentally against `0`, negative numbers, single-element inputs, and empty collections before declaring it equivalent."* |
| **6. Bloat & generic filler** | Open-ended planning prompts returned long essays with buzzwords instead of usable steps or exact configurations. | *"Skip intros and closing summaries. Answer directly with a compact table or numbered checklist under 300 words."* |

## Quick Self-Check Rule
Whenever an AI answer touches **money, database permissions, or exam logic**, verify at least one boundary case yourself (or run it in Python/SQL) rather than accepting fluent prose as proof.
