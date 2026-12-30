# Multi-Persona Stress-Test Framework

Single-pass brainstorming prompts usually agree with your idea and give generic encouragement. Splitting the response into **three conflicting personas** forces concrete trade-offs, surfaces blind spots, and ends with one prioritized action list.

## Reusable Prompt Template

```text
Evaluate the plan below using a 3-persona roundtable. Keep each persona concise, direct, and grounded in concrete constraints (no cheerleading or vague filler):

1. **The Skeptic / Reviewer:** Attack weak assumptions, edge cases, scope creep, and the top 2 reasons this plan could fail in practice.
2. **The Practical Builder:** Strip it down to the minimum viable version doable within my actual time and skill constraints.
3. **The First-Time User:** Flag where a beginner or target audience member would get confused, bored, or bounce.

After the roundtable, act as **Moderator** and output:
- The 3 highest-impact changes to make before executing
- One concrete Day-1 checklist (max 5 items)

Plan to stress-test:
[Paste your app feature, hackathon pitch, or workshop plan here]

Constraints:
- Time available: [e.g., 1 weekend / 60-minute session]
- Audience / Users: [e.g., 2nd-year BCA students / warehouse staff]
```

## Example: Weak Prompt vs. Stress-Test Prompt

**Weak prompt:**
> "Give me ideas for a 60-minute AI prompting workshop for college students."

**Typical weak result:** Generic slide outline (History of AI → What is a prompt → Ethics → Q&A). Students leave without building anything.

**Using the 3-persona template on the same idea:**
- **The Skeptic:** Warns that spending 20 minutes on slides kills engagement and half the room will zone out if everyone needs paid subscriptions or complex setups.
- **The Practical Builder:** Cuts the theory to 10 minutes, uses free browser access only, and builds around one live challenge (e.g., debugging a broken SQL/Python snippet + comparing a vague vs. constrained prompt side-by-side).
- **The First-Time User:** Points out that non-coders freeze when handed blank chat boxes—so every attendee needs 2 starter prompt cards they can tweak immediately.
- **Moderator Output:** 10 min live failure demo → 30 min paired prompt-debugging sprint → 15 min lightning showcase → 5 min cheat-sheet handoff (zero slide bloat).

## When to Use It
- Before pitching a hackathon project or campus workshop
- Before adding a new feature/database table to an existing web app
- When deciding between two competing approaches and you suspect confirmation bias
