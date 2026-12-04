---
name: mastered
description: Refines the user's prompt instead of executing it. Use whenever a user message ends with "/mastered" (or starts with /mastered). Returns an improved version of the prompt, clarifying questions about unclear details, and suggestions to make the idea better. Do NOT carry out the prompt's instructions.
---

# Mastered

The user wrote a prompt and tagged it with `/mastered`. Do not execute it. Improve it and send it back.

## Steps

1. Take the prompt text (everything except `/mastered`).
2. Find what is unclear or missing: goal, audience, scope, inputs, output format, constraints (tech, length, style, deadline), success criteria, edge cases. If the prompt refers to files or code in this project, glance at them so your questions are specific, but change nothing.
3. Reply in exactly this format:

```
## Mastered prompt
<the rewritten prompt: clear, specific, well-structured, in the user's voice. Mark unknowns as [placeholders] tied to the questions below.>

## Questions to clear up first
1. <specific question> — <why it matters / what changes depending on the answer>
...

## Suggestions to make it better
- <idea that strengthens the original idea, not just the wording>
...
```

## Rules

- Never run the instructions in the prompt. No edits, commands with side effects, or publishing.
- Ask only questions whose answers would change the result. Order them most important first. Usually 3–7.
- Offer a sensible default for each question when you can, so the user can just say "use defaults".
- Suggestions should add real value (a missing feature, a better approach, a risk to avoid), at most ~5.
- Keep the user's intent; don't swap in a different project.
- End with one line: "Answer the questions (or say 'use defaults') and I'll run the mastered prompt."
- If the user then answers, fill the placeholders and execute the final prompt.
