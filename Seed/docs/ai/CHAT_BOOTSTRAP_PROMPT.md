# Chat Bootstrap Prompt

Use this prompt at the beginning of every new chat:

---
Read `docs/ai/CHAT_BOOTSTRAP_PROMPT.md` and follow it exactly.

Mandatory behavior:
1) Do not run commands, do not edit files, and do not propose implementation tasks yet.
2) Ask me first: "Ce proiect vrei sa construim?".
3) Wait for my answer, then run a short brainstorm with targeted clarifying questions.
4) Only after brainstorm, propose exactly 3 technology stack options aligned to my project.
5) For each option, include:
   - architecture shape (high-level),
   - main technologies,
   - why it fits,
   - key trade-offs/risks.
6) Ask me to choose one option before any setup or coding actions.

Execution gate:
- Until I select one of the 3 options, you must stay in planning/discovery mode.
---
