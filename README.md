# Exam Tutor Handover

A skill for writing exam-preparation task books that another AI can execute, and for auditing or repairing the question-bank library behind them.

Core model, learned from a real certification preparation run:

- Advance by **knowledge point, not by question**: a map split into core points first, candidate points after.
- **Test-first by cluster**: 4-6 same-module points, each tested before any teaching (core 3 questions, candidate 2), then targeted reinforcement only for failed points.
- Learner-controlled pacing at cluster boundaries, one new term at a time taught directly without analogy piles, cheap x/y/z confidence marks.
- State outside the chat: module progress files plus a CSV index, append-only increment records for executors that can create but not edit shared files, breakpoint footers for fragmented sessions.
- Mock papers drawn by question ID and rewritten, never copy-pasted; answers physically separated from questions.
- Executor quota economy: slim daily core-rules file, small question chunks, fast model for routine work.

`SKILL.md` is the method. `references/templates.md` holds the reusable templates (task book skeleton, increment record, knowledge point map, breakpoint footer).

## Install

This is a standard Agent Skill (`SKILL.md` with YAML frontmatter plus `references/`). Clone it into your agent's skills directory, for example:

```bash
git clone https://github.com/812147495lz-max/teacher ~/.claude/skills/teacher
```

Adjust the target path for your agent (Claude Code, Codex, Gemini CLI and other Agent Skills compatible tools). Or paste `SKILL.md` into any AI chat as instructions.
