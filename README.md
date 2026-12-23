# Claude Handoff Protocol

> A working discipline for AI coding agents that solves the two failure modes nobody else is solving: **long-context amnesia** and **cross-session handoff**.

Most "AI SOP" projects standardize *workflows*. This one standardizes **memory and role boundaries** — the things that actually break when you work with an agent for more than 30 turns.

---

## The 60-second demo

1. You're deep in a Claude session. Context is filling up.
2. The Agent **proactively** says: *"Context is approaching the boundary — I'll generate a handoff doc."*
3. It writes `handoff.md`: current phase, completed tasks, in-progress subtask, full backlog, open decisions.
4. You open a new chat, paste the doc, say *"resume."*
5. New Agent: *"We're in Phase 2, Task 4. Backlog has 3 items. Next action is X."* — **zero re-explanation.**

That moment is the whole point of this project.

---

## What you get

- **[`PROTOCOL.md`](./PROTOCOL.md)** — the rules the Agent agrees to follow (10 sections, ~5 min read)
- **[`templates/roadmap.md`](./templates/roadmap.md)** — current state of the project, refreshed every task
- **[`templates/backlog.md`](./templates/backlog.md)** — things we promised not to forget
- **[`templates/handoff.md`](./templates/handoff.md)** — the cross-session escape hatch
- **[`.claude/skills/handoff-protocol/`](./.claude/skills/handoff-protocol/)** — drops the protocol into Claude Code automatically
- **[`examples/`](./examples/)** — real (sanitized) handoff documents from production projects

---

## How it differs from existing projects

| | strands-agents/agent-sop | astroicers/AI-SOP-Protocol | **Claude Handoff Protocol** |
|---|---|---|---|
| Object | reusable task workflows | general AI protocol | **collaboration discipline + long-term memory** |
| Core artifact | parameterized SOP templates | spec | **roadmap + backlog + handoff trio** |
| Pain solved | workflow reuse | behavior standardization | **amnesia + handoff + role boundaries** |
| Target user | workflow authors | protocol designers | **heavy vibe-coders & staff engineers** |

If you've ever been 40 turns into a Claude Code session and watched the agent forget which file it just edited — this is for you.

---

## The triangular setup this protocol assumes

- **You** — product owner, decision-maker, real-world tester
- **The Agent** (Claude / Cursor / Codex in chat) — staff engineer, architect, reviewer, **project memory keeper**
- **The Implementer** (Claude Code / similar) — executes code changes, never makes architecture decisions alone

The Agent's most important job is not writing code. It is **never forgetting where the project is.**

---

## Quick start

```bash
git clone https://github.com/adrianhihi/claude-handoff-protocol.git
cd your-project
cp -r path/to/claude-handoff-protocol/templates ./.agent
cp -r path/to/claude-handoff-protocol/.claude ./
```

Then in your first message to the Agent:

> "Read `PROTOCOL.md` and `.claude/skills/handoff-protocol/SKILL.md`. Confirm in one sentence you'll follow them, then wait for my instruction."

That's it. The Agent will start maintaining `roadmap.md` / `backlog.md` automatically and will offer `handoff.md` when context fills up.

---

## Contributing

The most valuable contributions, in order:

1. **Real handoff docs in `examples/`** (sanitized) — proof the protocol works in production
2. **Failure mode reports** as issues — *"I followed the protocol and the agent still forgot X"* — these are gold
3. **Adapters** for Cursor / Codex / Aider in `adapters/`
4. **Translations** of `PROTOCOL.md`

See [`CONTRIBUTING.md`](./CONTRIBUTING.md).

---

## Roadmap

- [x] v0.1 — Protocol + templates + Claude Code skill
- [ ] v0.2 — Cursor adapter + first community examples
- [ ] v0.3 — CLI (`handoff init`, `handoff snapshot`)
- [ ] v0.4 — Auto-trigger heuristics for context-boundary detection
- [ ] v0.5 — Multi-agent handoff (Claude → Codex → Cursor in same project)

---

## Why this exists

I'm a heavy Claude Code user. After enough sessions where the agent forgot critical decisions mid-project, or where I had to re-explain the entire context to a fresh chat, I built this discipline as my own working protocol.

Then I realized everyone I know who lives in AI coding tools has built some version of this for themselves — badly, privately, and without the cross-session piece.

This is the version I trust. It's the one I use every day.

— Adrian Bai

---

## License

MIT — see [`LICENSE`](./LICENSE).
