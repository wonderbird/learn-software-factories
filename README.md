# Software Factory Learning Path

An 8-week, hands-on learning path for building a personal dark software factory:
an unattended, sandboxed agent loop that turns issues into verified draft pull
requests.

## Files

| Path | Purpose |
| ---- | ------- |
| [PLAN.md](PLAN.md) | Goal, learning outcomes, method, weekly exit criteria, reading list |
| [PROGRESS.md](PROGRESS.md) | Current position, status of each exit criterion with evidence, open decisions, baseline |
| `sessions/` | One note per session, named `YYYY-MM-DD-wN.md` |
| `decisions/` | Architecture decision records, for example harness and runtime choice |
| `docs/` | Project knowledge, for example the research on [entry media](docs/entry-media.md) |
| [.claude/skills/tutor/SKILL.md](.claude/skills/tutor/SKILL.md) | Tutor protocol for each session |

## Running a Session

1. Open Claude Code in this repository.
2. Run `/tutor` to start. The tutor reads the plan and progress, checks what you
   remember from the last session and agrees the session goal with you.
3. Work on the factory in the harness and target repositories.
4. Run `/tutor close` to end. The tutor checks the exit criteria against
   evidence, writes the session note, updates `PROGRESS.md` and commits.

## Conventions

- Git holds the history. Documents contain only the current state; no version
  numbers, change logs or "revised" copies.
- Factory code lives in the harness and target repositories, not here.
