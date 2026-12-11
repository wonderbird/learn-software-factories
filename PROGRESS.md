# Progress

## Current Position

- **Week:** W1, in progress.
- **Next step:** refine and apply the parked proposal to revise `PLAN.md`
  and the tutor skill. Then W1.4: revise the telemetry field definitions and
  write the JSON Schema. See
  [sessions/2026-12-11-w1.md](sessions/2026-12-11-w1.md).

## Exit Criteria

Criteria are defined in [PLAN.md](PLAN.md). A criterion is done only with an
evidence link.

| ID | Status | Evidence |
| -- | ------ | -------- |
| W1.1 | open | |
| W1.2 | open | |
| W1.3 | open | |
| W1.4 | open | |
| W2.1 | open | |
| W2.2 | open | |
| W2.3 | open | |
| W3.1 | open | |
| W3.2 | open | |
| W3.3 | open | |
| W3.4 | open | |
| W4.1 | open | |
| W4.2 | open | |
| W4.3 | open | |
| W5.1 | open | |
| W5.2 | open | |
| W5.3 | open | |
| W5.4 | open | |
| W6.1 | open | |
| W6.2 | open | |
| W6.3 | open | |
| W7.1 | open | |
| W7.2 | open | |
| W7.3 | open | |
| W7.4 | open | |
| W8.1 | open | |
| W8.2 | open | |
| W8.3 | open | |
| W8.4 | open | |

## Open Decisions

| ID | Decision | Due | Record |
| -- | -------- | --- | ------ |
| D1 | Harness for factory v1: thin own harness or OMC ralph | W6.2 | |
| D2 | Runtime: local poller, self-hosted runner or GitHub-hosted runner | W7.3 | |
| D3 | Week 8 track: legacy target or second stack | W6.3 | |

## Baseline

| Task | Mode | Time | Tokens |
| ---- | ---- | ---- | ------ |
| 1 | by hand, TDD | | |
| 2 | interactive agent | | |

## Parked Ideas

### Revise PLAN.md and the tutor skill for directed preparation

Trigger: the first W1.4 attempt produced a telemetry field draft with eight
major findings. About half were information gaps: the field meanings are
defined only by later weeks (W3.4, W4.2, W5.1, W5.3, W6.1), and the tutor said
no reading was needed. The other half were reasoning errors worth making:
"not run" states, input and cache tokens, agent-written notes as untrusted
input. Refine together in the next session before any edit.

Proposed `PLAN.md` changes (own commit, learner approval required):

1. Add a "Prepare" line to every criterion: reading, prior knowledge, time.
2. Tag every criterion as design, build or measure, with a realistic time.
   Design criteria need a minimum session length.
3. Add a glossary that defines each telemetry field and failure category.
   It must also define pass@1 and pass@3, including whether a run that
   passes after a retry counts towards pass@1.
4. Grow the telemetry schema per week: W1.4 holds only the fields W3 needs;
   each later week adds the fields its criteria introduce.
5. Add "Common Pitfalls" per week, filled from real sessions, so the plan can
   be used to teach others.

Proposed tutor skill changes:

1. Choose criteria by readiness, not by available time. Say when the time is
   too short, and offer a reading-only or mechanical session instead.
2. Prepare, check, attempt: name the reading, ask one check question, then let
   the learner attempt the task.
3. Feedback protocol: an independent reviewer critiques each design artifact
   first. The tutor re-checks its claims, labels each finding as information
   gap or reasoning error, groups findings by root cause and works on one root
   cause at a time.
4. At close, the learner rates the session and names friction points; they
   become pitfalls or skill changes with learner approval.
5. Fading scaffolds: a worked example from another domain is allowed for
   concepts the learner has not met.
6. Hard cut: every session ends within the allocated time, including close.
7. Plan and skill revisions are reasoned out by a reviewer subagent on the
   most capable model tier with high effort. The skill names the requirement
   and a tier alias, not a pinned model version. Open question: the learner is
   not sure whether one subagent, several subagents or a team of teammates
   suits this work best. Decide in the refinement session.
8. Close reminder: the tutor reminds the learner of the close protocol before
   the allocated time runs out. The close reserves enough time for a
   reflection on the session, so the hard cut does not squeeze it out.

Friction points from the session on 2026-12-11, to fold into the proposal:

- Learning from feedback instead of documentation is slow and unsatisfying
  for the learner. The learner wants to learn a model from documentation
  first and then check it. Pre-W5 terms (run, attempt, repetition, pass@k)
  had no document to learn from, so the glossary comes first.
- The tutor must watch the clock. At session start it asks for the end time
  and checks the current time with `date` regularly. The learner stops at
  6:10 at the latest in morning sessions. Reminder (item 8) and hard cut
  (item 6) depend on this.
