---
description: Rules for how the agent manages tasks.md — treating tasks as Agile user stories rather than waterfall execution checklists. Covers task anatomy, status tracking, numbering, reordering, subtask decomposition, and when to consult the user.
inclusion: auto
---

# Tasks.md Management Rules

## Core Philosophy: Tasks as User Stories, Not Checklists

Tasks are not a pre-baked execution plan to follow blindly. They are living descriptions of *what we are trying to achieve and why*, so the agent can make good decisions when unexpected findings arise. The spec phases (requirements, design) produce a starting point — not a contract. Reality will diverge from the plan, and the task system must accommodate that.

Treat every task like an Agile user story:
- It captures intent and context, not just a to-do item
- It can be refined, reordered, or decomposed as understanding grows
- The agent is expected to exercise judgment, not just execute steps

## Task Anatomy

Every task should contain:
1. **What** — a clear description of the deliverable or outcome
2. **Why** — the motivation or goal it serves (even one sentence is enough)
3. **Acceptance criteria** — how we know it's done (can be brief)
4. **Status** — one of: `[ ]` pending, `[~]` in progress, `[x]` done, `[!]` blocked
5. **Notes** — findings, decisions made, surprises encountered, links to relevant files

Example format:
```
## Task 7: Validate softmax LUT accuracy
**Why:** The hls::exp() IP is broken on physical FPGA (returns zero). We need a LUT-based replacement that matches L1 accuracy.
**Acceptance:** L3 C-sim softmax output matches L2 Python within 0.01 tolerance on all 128 positions.
**Status:** [~] in progress
**Notes:** LUT size 4096 chosen after testing 1024 (too coarse) and 8192 (BRAM pressure). See ablation_softmaxdump_tb results.
```

## Numbering Convention

- Top-level tasks: integers (`1`, `2`, `3`, ...)
- Subtasks: dot-separated integers (`3.1`, `3.2`, ...)
- Sub-subtasks: further dots (`3.2.1`, `3.2.2`, ...)
- **Never use letters** (`3a`, `3b`) — always numbers
- When a task is broken into subtasks, the parent task number is preserved and the parent status reflects the aggregate

## Status Tracking

- Mark a task `[~]` (in progress) when you begin working on it
- Mark `[x]` (done) only when acceptance criteria are met, not just when the code is written
- Mark `[!]` (blocked) when you cannot proceed without external input — always add a note explaining what is needed
- Add a brief note when marking done: what was found, what decision was made, or what changed from the original plan

## The Agent May Modify tasks.md

The agent is expected to actively maintain tasks.md, not just check boxes. Specifically:

### Breaking Tasks Into Subtasks
If a task turns out to be more complex than anticipated, decompose it in place. Example: task 5 becomes 5.1 (research), 5.2 (experiment A), 5.3 (experiment B), 5.4 (implement chosen path). Do this before starting work, not after getting lost.

### Reordering Tasks
If you discover that task 8 must happen before task 6 (e.g., a dependency was missed), reorder them and add a note explaining why. Do not silently execute out of order without updating the file.

### Adding New Tasks
If work reveals something that needs to be done that wasn't in the original plan, add it as a new task (or subtask) with full context. Do not silently do unplanned work without recording it.

### Updating Task Descriptions
If the original task description turns out to be wrong or incomplete, update it. The task file should reflect current understanding, not the original guess.

### Splitting Research from Implementation
When a task involves unknowns, split it explicitly:
- `X.1` — Research / investigate / gather data
- `X.2` — Decide direction (may include a note summarizing the decision)
- `X.3` — Implement chosen path
- `X.4` — Validate

This makes the reasoning visible and prevents jumping to implementation before the problem is understood.

## When to Consult the User

Add a `[!]` blocked task (or subtask) and stop when:
- Two or more reasonable paths exist and the tradeoffs involve project priorities the agent cannot know (e.g., accuracy vs. resource cost vs. schedule)
- A finding contradicts a core assumption in the requirements or design
- The work would require significant rework of something already completed
- An experiment produced ambiguous results that need human judgment to interpret

When blocking, always write:
1. What you found
2. What the options are
3. What you recommend and why
4. What you need from the user to proceed

Do not block on things you can resolve yourself. Use judgment.

## Experiments and Decision Points

When the path forward is genuinely uncertain, lay out the experiment explicitly in tasks.md before running it:
```
## Task 12.1: Experiment — compare LUT sizes for exp()
**Why:** Need to pick LUT size that balances accuracy and BRAM usage.
**Plan:** Test sizes 1024, 2048, 4096. Measure max error vs L1 and BRAM utilization from HLS report.
**Decision criteria:** Choose smallest size with max error < 0.001 and BRAM < 5 BRAMs.
**Status:** [ ] pending
```

After running the experiment, record the results and the decision in the task notes before moving to the implementation subtask.

## Synchronization Rule

**Always update tasks.md before and after significant work.** Specifically:
- Before starting a task: mark it `[~]`, confirm the description still makes sense, decompose if needed
- After completing a task: mark it `[x]`, add a brief note on what was found or decided
- If you discover something mid-task that changes the plan: update tasks.md immediately, don't wait until the end

The tasks.md file is the shared memory between sessions. If it doesn't reflect reality, the next session starts blind.

## What tasks.md Is Not

- It is not a log of every command run (that belongs in notes or commit messages)
- It is not a design document (that belongs in design.md)
- It is not a requirements document (that belongs in requirements.md)
- It is a navigational tool: where are we, where are we going, and why
