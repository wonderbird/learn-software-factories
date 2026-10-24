---
tags:
  - literature
aliases:
  - "202610232151"
---
# Quelle

Recherche mit Google Gemini (auto) am 2026-10-23

# Dark Software Factory: Architecture & Learning Study Plan

## 1. Executive Summary & Premises

This document outlines a lean, empirical study plan for mastering the **Dark Software Factory** design pattern. The primary objective is to shift focus from writing application logic directly to building and tuning an autonomous, sandboxed execution machine that ingests requirements, writes code, validates changes through strict deterministic oracles, and prepares verified branches or pull requests.

### Core Premises & Constraints

- **Architect Profile:** Extensive background in C#, Docker, Unix/Bash, TDD/BDD, and 3 years of hands-on experience with agentic coding.

- **Operating Model:** Lean, hypothesis-driven, progressive autonomy (single isolated worker loops with independent split verification gates rather than chaotic multi-agent swarms).

- **Primary Tech Stack:** C# (.NET Core), xUnit, Docker, Bash Shell, and Unix-based sandbox environments.

- **Target Domain (The Product Idea):** A modular **Toodledo-to-Todoist CLI migration and synchronization tool**, starting with offline CSV file transformation and incrementally expanding to full API integrations.

- **Execution Machine:** Sandbox VM running headless CLI agents (`claude-code`), GitHub Repositories, GitHub Actions, and automated validation oracles.

## 2. Factory Prerequisites & Architecture Setup

### Runtime & Execution Harness

- **Environment:** Ephemeral Docker container running inside a Linux micro-VM or local sandbox.

- **Execution Engine:** Headless CLI runner executing against restricted directory volumes (`/app`).

- **Repository Layout Conventions:**

```
├── .claude/                # Agent runtime configuration & permissions
├── .github/                # Issues templates & CI/CD workflows
│   ├── ISSUE_TEMPLATE/     # Structured factory issue specs
│   └── workflows/          # GitHub Action factory runner
├── docs/
│   └── CHARTER.md          # Operating rules, file scope locks, and token budgets
├── src/                    # C# .NET Core Console Project
├── tests/                  # Unit, Integration, and Holdout test suites
├── AGENTS.md               # Root context briefing file for the agent worker
└── gates.sh                # Deterministic verdict gate script
```

## 3. The 4-Phase Learning & Experimentation Roadmap

### Phase 1: Baseline Setup & The Context Briefing (`AGENTS.md`)

- **Goal:** Create an environment where an unguided agent can orient itself instantly without human conversational coaching.

- **Action:** Draft `AGENTS.md` specifying build commands (`dotnet build`), test commands (`dotnet test`), architectural invariants, and prohibited paths (e.g., locking down workflow configurations and core project definitions).

- **Study & Research:** Read Addy Osmani's _Agent Engineer_ curriculum (specifically Part 3 covering `AGENTS.md` contexts) and literature on agent harness boundaries.

### Phase 2: Building the Deterministic Gate (`gates.sh`) & Split Verifier

- **Goal:** Enforce the core factory rule: _The code writer never grades its own homework._

- **Action:**

    1. Write a local `gates.sh` script that executes `dotnet format --verify-no-changes`, `dotnet build`, and `dotnet test`.
    2. Implement a **Holdout Test Suite** (integration tests hidden or read-only from the generation loop) that catches over-fitting or gaming behavior.
    3. Append a mandatory, machine-readable verdict string (e.g., `FACTORY_GATES: PASSED`) as an un-gameable check.

- **Study & Research:** Audit reference implementations such as `addyosmani/factory` to review how gate scripts and back-pressure rules handle failure paths.

### Phase 3: Incremental Application Slices (Empirical Study Runs)

| **Run ID**  | **Feature Target**        | **Factory Task Definition**                                                     | **Verification Method**                                                |
| ----------- | ------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Run 1.0** | **CSV Parsing & Mapping** | Transform 1 Toodledo CSV export line into 1 Todoist-compatible CSV line.        | `dotnet test` (Unit test verifying exact input/output schema mapping). |
| **Run 2.0** | **WireMock Integration**  | Implement Todoist HTTP API Client interfaces against local containerized mocks. | Integration test assertions against simulated HTTP responses.          |
| **Run 3.0** | **E2E Smoke Testing**     | Live Toodledo & Todoist API synchronization using sandbox test accounts.        | Holdout acceptance test suite executed inside the sandbox VM.          |
### Phase 4: CI/CD Automation & Unattended Workflows

- **Goal:** Connect GitHub Issues labeled `factory-ready` directly to the sandbox container and GitHub Action pipeline.

- **Action:** Build a GitHub Action workflow that checks out an isolated branch, runs the headless CLI agent loop, validates against `gates.sh`, and automatically opens a draft PR upon success.

- **Study & Research:** Analyze patterns for managing progressive autonomy levels and safety limits in automated workflows.

## 4. Telemetry & Empirical Evaluation Sheet

Track the following operational metrics across every factory run to evaluate harness stability and agent performance:

- **Pass @ 1 Rate:** Did the agent produce code that passed all validation gates on the first execution run?

- **Gaming / Regression Counter:** Did the agent attempt to edit test files, alter `gates.sh`, or bypass formatting linters?

- **Context Budget & Token Cost:** Total API token consumption relative to actual engineering time saved.
- 
- **Verification Failure Analysis:** Categorize failures systematically as _Ambiguous Spec_, _Harness Flaw_, or _Model Reasoning Limits_.

## 5. Primary Reference Library

1. **Addy Osmani:** _Agent Engineer Course_ (`[addyosmani.com/agents](https://addyosmani.com/agents)`) — A practical curriculum covering agent fundamentals, tool design, and context configuration.

2. **Addy Osmani:** _Agent Harness Engineering & Software Factories_ (Blog & reference architectures on GitHub).

3. **Dex Horthy (HumanLayer):** _Harness Engineering Is Not Enough_ — Conceptual foundations on sandbox boundaries and preventing infinite agent loops.
