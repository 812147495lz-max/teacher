# Teacher — Exam Tutor Handover

A skill for writing exam-preparation task books that another AI can execute, and for auditing or repairing the question-bank library behind them.

## Use it on your phone first

The daily teaching entry is a short rule pasted into a phone chat app (Gemini, ChatGPT or similar subscription) — do not assume the app auto-installs a GitHub skill, and persistence depends on the app's actual permissions.

1. Publish a course short rule from `references/mobile.md`, filling in exam name, target date, verification counts and the mock pass line. That short rule is the single live daily rule; question chunks and progress tables carry data only.
2. Open a new chat, paste the short rule plus your latest resume card (or let it read the latest snapshot and increments from shared storage).
3. Resume later with one line: 按手机私教规则和最新续接卡继续。只说上次停在哪、今天有几项到期，然后直接出题。没有成功存档就明确告诉我。
4. If the tutor drifts into teach-first or per-question confirmation, correct with: 回到题先行。保留已答结果，跳过旧页眉里的讲解和确认要求。只补我错的边界，组末再停。

## Core model

- Advance by **knowledge point, not by question**: a map split into core points first, candidate points after, each with a stable ID.
- **Test-first by group of 4**: each point tested before any teaching. Core first pass = two independent correct answers today (basic + changed-constraint counter-example, letters only fine); third verification next-day mixed earns delayed pass. Candidate first pass = one today, retested next day. Then targeted reinforcement only for failed points.
- Three evidence tiers reported separately — first pass, delayed pass, integrated pass — so delayed verification never makes progress look stalled. Guessed or hinted correct never counts.
- Learner-controlled pacing at group boundaries only, one new term at a time taught directly without analogy piles, cheap x/y/z confidence marks.
- State outside the chat: latest snapshot plus increments, three-tier saving by verified executor capability, breakpoint footers for fragmented sessions. The task book stores no live progress.
- Mock papers drawn by question ID and rewritten, never copy-pasted; answers physically separated; no feedback before submission; pass line as concrete counts per paper and per domain.
- Executor quota economy: slim daily short rule, small question chunks with data-only headers, fast model for routine work.

`SKILL.md` is the method. `references/templates.md` holds reusable templates, `references/mobile.md` the phone entry texts, `references/acceptance.md` anonymous regression scenarios.

## Install

This is a standard Agent Skill (`SKILL.md` with YAML frontmatter plus `references/`). Clone it into your agent's skills directory, for example:

```bash
git clone https://github.com/812147495lz-max/teacher ~/.claude/skills/teacher
```

Adjust the target path for your agent (Claude Code, Codex, Gemini CLI and other Agent Skills compatible tools).
