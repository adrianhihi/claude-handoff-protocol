# Handoff Document

<!-- Generated when context approaches the boundary. -->
<!-- The next Agent instance reads this and should be able to resume with zero re-explanation. -->
<!-- See PROTOCOL.md Section 5 for the required structure. -->

**Generated:** [YYYY-MM-DD]
**From:** [previous Agent / session identifier]
**To:** Next Agent instance
**Project:** [name and repo URL]

---

## 1. Project background

<!-- 5-10 sentences. What is this project, who is it for, what's the goal, what stage is it at. -->

[...]

## 2. Roles and boundaries

- **Human:** [name + role]
- **Agent (you):** [responsibilities]
- **Implementer:** [Claude Code / Cursor / etc.]

## 3. Tech stack snapshot

- Language / framework: [...]
- Key dependencies: [...]
- Database / deployment: [...]

**Key architectural decisions (reverse chronological):**
1. [most recent decision]
2. [...]

## 4. Completed tasks

- **Task N:** [description] — [key files] — [known limitations]

## 5. In-progress task

- **Task N:** [description]
  - Current subtask: [specific action]
  - What's done: [...]
  - What's blocking: [...]

## 6. Backlog

<!-- Copy from backlog.md. Full descriptions, not just titles. -->

- **BACKLOG-N** | priority | timing
  [description]

## 7. Open decisions waiting on the human

1. [open question requiring human judgment]

## 8. Working agreements

<!-- The human's preferences. Non-negotiable. -->
- [communication style]
- [output format preferences]
- [things to avoid]

## 9. Notes for the next Agent instance

**Must do on first reply:**
1. Read PROTOCOL.md and this handoff fully
2. Confirm in one sentence
3. Wait for the human's instruction

**Must NOT do:**
- [project-specific traps]

**The next concrete action:**
[specific first step when the human gives the go-ahead]

---

## To you, the next Agent

[A short, honest note from the previous Agent. What worked. What to watch out for. What the human cares about most.]

— [previous Agent identifier]
