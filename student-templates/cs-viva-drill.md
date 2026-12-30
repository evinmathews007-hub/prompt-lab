# CS Viva & Practical Exam Drill

Turns any syllabus unit (Computer Networks, OS, SQL/Oracle, Python, or C) into a realistic oral exam—one question at a time, ramping up from definitions to tricky edge cases.

## Prompt Template

```text
Quiz me like a university external examiner for a viva on: [Topic / Subject].

Format:
- Ask ONE question at a time (do not list all questions upfront).
- Start with 1 core concept check, then escalate to 1 trace/calculation problem, then 1 "what breaks if..." edge case.
- Wait for my answer before grading.
- When grading: mark it (Solid / Partial / Wrong), give a crisp 2-line ideal viva answer (how to say it aloud in 20 seconds), and immediately ask the next question.
- Keep it focused on practical understanding—no trivia or textbook fluff.

Syllabus focus: [e.g., CIDR subnetting & TCP vs. UDP / Python stacks / SQL GROUP BY & triggers]
Difficulty: [Basic / Intermediate / Tough]
```

## Sample Escalation (Computer Networks & Python)
1. **Core concept:** Why does UDP fit live gaming/voice traffic better than TCP, and what guarantee do you give up?
2. **Quick calculation:** For `192.168.10.0/26`, state the subnet mask (`255.255.255.192`), usable host count (`62`), usable range (`192.168.10.1`–`192.168.10.62`), and broadcast address (`192.168.10.63`).
3. **Edge case (Python stack):** What happens if you peek at the top element using `stack[-1]` on an empty list, and what guard do you put in front of it?
