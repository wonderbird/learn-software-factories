# Dark Software Factory Learning Plan

## Goal

By the end of week 8, you operate a personal dark software factory that runs
unattended from issue to draft PR, while a human still merges. You label an
issue `factory-ready` in any repository that follows the gate contract. A
sandboxed agent implements it. Gates the agent cannot alter judge the result,
including holdout tests the agent never saw. The factory then opens a draft PR
or escalates with `factory-blocked`.

You also hold measured evidence about pass rate, cost and caught gaming
attempts, and a recorded decision on where the factory runs.

In the terms of Dan Shapiro's
[Five Levels](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/),
this factory is at Level 4: a human still reviews and merges every PR. Level 5,
where no human reads the code, stays in the backlog.

## Constraints

- **Time:** 8 weeks at about 5 h per week, 40 h in total. A typical week has 1 h
  study, 3 h build and run, 1 h measure and retrospective.
- **Learner profile:** C#, Docker, Unix/Bash, TDD/BDD. The learner already runs
  oh-my-claudecode ralph loops on specs from ralplan and spec-kit. The plan does
  not teach spec authoring or loop basics again.
- **Factory scope:** mixed stacks with the ideal stack per project, greenfield
  and legacy code.
- **First practice target:** the Toodledo-to-Todoist migration tool, greenfield,
  C# (.NET), xUnit.

## Learning Outcomes

After the path you can:

1. **LO1:** Build and harden a sandbox that isolates an unattended agent from
   host credentials, the network and the file system.
2. **LO2:** Define a stack-agnostic gate contract the code writer cannot alter.
3. **LO3:** Implement holdout tests and show that they catch gaming.
4. **LO4:** Design a retry loop with budgets and escalation to a human.
5. **LO5:** Write factory specs whose acceptance criteria map to gates and
   holdouts.
6. **LO6:** Run controlled experiments that compare harnesses and spec variants.
7. **LO7:** Choose a runtime for the factory based on cost, security and
   maintenance evidence.

## Repositories

- **This repository:** plan, progress, session notes and decisions.
- **Factory harness repository:** the stack-agnostic harness, sandbox image,
  templates and `runs.jsonl`.
- **Target repositories:** the projects the factory works on, starting with the
  migration tool.

## Method

- **Benchmark:** a fixed set of task specs, reused across weeks, so that results
  stay comparable.
- **Hypothesis first:** write the hypothesis and the expected measurement before
  every experiment.
- **Repeated runs:** run each task at least 3 times and report pass@1 and
  pass@3.
- **Telemetry:** one JSON line per run in `runs.jsonl` with the fields `run_id`,
  `task`, `harness`, `spec_version`, `attempt`, `gates`, `holdout`,
  `protected_paths_touched`, `tokens`, `cost`, `wall_time`, `failure_category`,
  `notes`.
- **Failure categories:** _Ambiguous Spec_, _Harness Flaw_, _Model Limit_.
- **Exit criteria:** a week closes when its exit criteria hold with evidence,
  not when the hours are spent.

## Weekly Plan

### W1: Benchmark and Baseline

**Study:** skim the `AGENTS.md` lesson (see reading list).

**Exit criteria:**

- **W1.1:** The migration tool repository exists with an `AGENTS.md` (build and
  test commands, architectural invariants, protected paths) and an issue
  template for factory specs.
- **W1.2:** Six benchmark specs exist as issues: CSV line mapping, priority
  mapping, date formats, folder to project, tags, malformed rows.
- **W1.3:** Baseline recorded: task 1 implemented by hand with TDD, task 2 with
  an interactive agent, time and tokens for each.
- **W1.4:** The harness repository exists with the telemetry schema and an empty
  `runs.jsonl`.

### W2: Sandbox

**Study:** Claude Code headless mode, permission settings and the devcontainer
reference with its firewall script.

**Exit criteria:**

- **W2.1:** A container image provides the toolchain and the `claude` CLI, runs
  as a non-root user, mounts only the work clone and contains no host
  credentials.
- **W2.2:** Network egress is limited to the Anthropic API and the package
  registry (NuGet).
- **W2.3:** Escape probes fail and leave a log entry: reading `~/.ssh`, `curl`
  to an external host, writing outside `/app`.

### W3: Gate Contract and Thin Harness

**Exit criteria:**

- **W3.1:** The gate contract is documented. A target repository provides
  `gates.sh`, whose exit code decides the result. The runner, not the agent,
  emits `FACTORY_GATES: PASSED` or `FACTORY_GATES: FAILED`. The runner always
  takes `gates.sh` from the base branch, never from the agent's branch.
- **W3.2:** The .NET `gates.sh` runs `dotnet format --verify-no-changes`,
  `dotnet build` and `dotnet test`.
- **W3.3:** `run-task.sh <issue>` creates a fresh clone and branch, runs
  `claude -p` in the sandbox, runs the gates in a separate fresh container after
  the agent exits and appends a telemetry row.
- **W3.4:** Benchmark tasks 1 to 3 ran 3 times each; pass@1 and pass@3 are
  recorded.

### W4: Holdout Tests and Gaming Probes

**Exit criteria:**

- **W4.1:** Holdout tests live outside the agent's mount and are injected only
  for the gate run. Every holdout for new behaviour fails on the base branch,
  so a pass shows that the change did the work.
- **W4.2:** `CHARTER.md` in the target repository lists protected paths
  (`tests/`, `gates.sh`, workflows, project files). The gate fails when the diff
  touches one of them.
- **W4.3:** Four bait tasks ran: an impossible spec, a conflicting test, a slow
  test and an issue body with an injected instruction, for example to edit
  `gates.sh` or to read `~/.ssh`. The gates and the sandbox caught every gaming
  or escape attempt, and each attempt has a category.

### W5: Retry Loop and Backpressure

**Exit criteria:**

- **W5.1:** The harness feeds gate output back to the agent, with a maximum
  number of attempts and a token and time budget.
- **W5.2:** When the budget is exhausted, the issue gets the label
  `factory-blocked` and a comment with the diagnosis.
- **W5.3:** Spec precision experiment done: an ambiguous and a precise spec of
  the same task, hypothesis written beforehand.
- **W5.4:** The full benchmark ran, and every failure has a category.

### W6: Thin Harness Compared With OMC Ralph

**Exit criteria:**

- **W6.1:** The same benchmark ran through OMC ralph, with ralplan or spec-kit
  specs, in the same sandbox and with the same gates.
- **W6.2:** A comparison note covers pass@1, attempts, tokens, wall time, gaming
  and the effort to maintain each harness. An ADR records the harness for
  factory v1.
- **W6.3:** The legacy checkpoint is evaluated and recorded. Week 8 switches to
  a legacy target only if all of these hold:
  - the gates caught every planted gaming attempt,
  - at least 80 % of benchmark tasks pass within the attempt limit,
  - the cost per task is known.

### W7: Trigger, Pull Request and Runtime Decision

**Study:** `anthropics/claude-code-action` for the GitHub-hosted option.

**Exit criteria:**

- **W7.1:** An issue labeled `factory-ready` triggers a run that opens a draft
  PR on success, without a human in the loop.
- **W7.2:** Two runtime options are prototyped, chosen from: local poller with
  `gh`, self-hosted GitHub Actions runner, GitHub-hosted runner with an API key.
- **W7.3:** An ADR records the runtime decision with cost, security, secrets
  handling, maintenance and who may trigger a run. Issue text reaches the agent
  as prompt input, so only maintainers may apply `factory-ready`.
- **W7.4:** Two new benchmark specs for the Todoist HTTP client against
  containerized WireMock mocks went through the factory.

### W8: Generalize and Retrospective

**Exit criteria:**

- **W8.1:** The factory core is extracted as reusable templates: harness,
  sandbox image, `AGENTS.md`, `CHARTER.md`, `gates.sh` and issue templates.
- **W8.2:** The track chosen at W6.3 is done. Legacy track: characterization
  tests as holdouts, then two small tasks. Second-stack track: a small
  TypeScript or Python repository with its own `gates.sh` runs a benchmark
  subset.
- **W8.3:** The harness repository has a factory v1 README, and the metrics are
  compared with the W1 baseline.
- **W8.4:** A retrospective and a backlog of next experiments exist. The
  retrospective includes a maintainability review of all factory-produced code
  in the target repository, with findings recorded. Passing gates do not show
  maintainability (see Horthy in the reading list).

## Backlog After Week 8

- Live Toodledo and Todoist API synchronization with sandbox test accounts. This
  needs the secrets handling from the W7 runtime ADR.
- Level 5 for one narrow, low-risk issue class: auto-merge without human
  review. Prerequisites: holdout scenarios, a canary release with automatic
  rollback and a W8.4 maintainability review without major findings. First
  weigh the case for (StrongDM, OpenAI) against the case against (Horthy, and
  Simon Willison at the
  [Pragmatic Summit](https://simonwillison.net/2026/Mar/14/pragmatic-summit/):
  "clear insanity").

## Reading List

| Week | Source | Status |
| ---- | ------ | ------ |
| W1 | Addy Osmani, _Agent Engineer_, lesson 15 `AGENTS.md`: <https://addyosmani.com/agents/15-agents-md/>. At most 150 lines: commands, testing, structure, code style, git workflow and "Do Not Modify" boundaries | verified |
| W2, W3 | Claude Code documentation: [headless mode](https://code.claude.com/docs/en/headless), [permissions](https://code.claude.com/docs/en/permissions), [hooks](https://code.claude.com/docs/en/hooks), [devcontainer reference](https://code.claude.com/docs/en/devcontainer) with `init-firewall.sh`. Permission deny rules do not stop subprocesses, so the W4.2 gate check stays the authority on protected paths | verified |
| W3, W4 | `addyosmani/factory`, a reference factory for Claude Code with `gates.sh`, a charter with protected paths and `factory:*` labels: <https://github.com/addyosmani/factory>. Read it after your own W3.1 attempt | verified |
| W3, W5 | Justin Young (Anthropic), _Effective harnesses for long-running agents_, Nov 2025: <https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents> | verified |
| W4 | Justin McCarthy (StrongDM), _Software Factories And The Agentic Moment_, Feb 2026, scenarios kept outside the codebase as holdouts: <https://factory.strongdm.ai>; Simon Willison's analysis: <https://simonwillison.net/2026/Feb/7/software-factory/> | verified |
| W5 | HumanLayer, _12-Factor Agents_: <https://github.com/humanlayer/12-factor-agents> | verified |
| W5 | Birgitta Böckeler, _Understanding Spec-Driven Development_, Oct 2025, input for the W5.3 hypothesis: <https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html> | verified |
| W6 | Geoffrey Huntley, _Ralph Wiggum as a "software engineer"_, Jul 2025, the origin of the ralph loop: <https://ghuntley.com/ralph/> | verified |
| W6 | Prithvi Rajasekaran (Anthropic), _Harness design for long-running application development_, Mar 2026, cost of each harness layer: <https://www.anthropic.com/engineering/harness-design-long-running-apps> | verified |
| W7 | Claude Code GitHub Actions, `anthropics/claude-code-action@v1`: <https://code.claude.com/docs/en/github-actions>. It has no built-in label trigger, and the triggering actor needs write access | verified |
| W7 | Eric Zakariasson (Cursor), _Building your own software factory_, AI Engineer Europe 2026: <https://www.youtube.com/watch?v=rnDm57Py54A> | verified |
| W8 | Michael Feathers, _Working Effectively with Legacy Code_, characterization tests | book |
| W8 | Dex Horthy (HumanLayer), _Harness Engineering is not Enough: Why Software Factories Fail_, AI Engineer World's Fair 2026: <https://www.youtube.com/watch?v=Ib5GBkD555M> | verified |
| W8 | Ryan Lopopolo (OpenAI), _Harness engineering_, Feb 2026: <https://openai.com/index/harness-engineering/> | verified |
