# Prompt Lab

A compact collection of structured prompting workflows, student debugging templates, and real AI failure modes I actually use as a **BCA (AI)** student and builder.

Rather than dumping 100 generic "act as an expert" prompts, this repo documents a few reusable patterns that consistently improve reasoning, catch hidden bugs, and make LLMs useful for learning instead of just copy-pasting answers.

## What's Inside

| File | What It Solves |
| :--- | :--- |
| [multi-persona-stress-test.md](multi-persona-stress-test.md) | Stress-tests ideas, project architectures, or campus event plans using 3 competing viewpoints before committing |
| [failure-modes.md](failure-modes.md) | Real LLM mistakes caught in practice (blind math trust, spoiled solutions, hidden assumptions) and the exact constraint wording that fixed them |
| [student-templates/code-debugger.md](student-templates/code-debugger.md) | Socratic Python/SQL debugging helper that finds logic or syntax bugs without immediately spoiling the full answer |
| [student-templates/cs-viva-drill.md](student-templates/cs-viva-drill.md) | Progressive oral-exam / viva practice generator for Computer Networks, OS, SQL, and Python |
| [student-templates/note-compressor.md](student-templates/note-compressor.md) | Turns messy lecture notes into high-signal revision sheets that keep formulas, edge cases, and exam traps intact |

## Design Principles
1. **Force separation of roles:** Make the model critique its own plan from a skeptical angle instead of praising the first draft.
2. **Require explicit verification steps:** Never let an LLM jump straight to a final number, formula, or code fix without walking through the input constraints first.
3. **Keep prompts copy-pasteable:** Short placeholders, clear stop rules, and defined output formats so classmates can run them on any model (Grok, Gemini, ChatGPT, etc.) in seconds.

## Author
**Evin R Mathews** — 2nd-year BCA (AI), Jain (Deemed-to-be University), Kochi  
[LinkedIn](https://www.linkedin.com/in/evin-r-mathews-70b72538a)
