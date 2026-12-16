---
description: How agents and workflows avoid wasted time. Approval prompts, shell command shape, workflow shape, measuring, and keeping the machine awake. Promoted from finance-agent-world on 2026-11-16.
inclusion: always
---
# Working without wasted time

Measured in finance-agent-world (13 workflows, 2026-11-14/15): 63 percent of all workflow time was spent waiting for a human to approve a command, up to 7 hours for one prompt. Model time was 10 percent. After these rules, the same kind of work ran with 0 prompts: an issue's code work went from 59m44s to 2m20s, its deploy-and-check from 38m39s to 11m03s. An approval prompt is a blocking defect.

Workspace steering may tighten these rules for a project (for example, extra allowed commands). Workspace rules win where they conflict.

## Shell commands: plain and boring

Nearly every prompted command was a compound line starting with `cd`, `export`, a variable assignment or a heredoc. Do not write those.

- One command per call. Never chain with `&&`, `;` or `||`. A pipe is allowed only into `head`, `tail`, `grep`, `wc`, `sort`, `uniq`.
- Never start a command with `cd`. Set the tool's working-directory parameter instead.
- Never start with environment assignments (`AWS_REGION=x cmd`, `export ...`). Pass flags such as `--region us-east-1`, or set the value inside a script.
- Start with a plain program: `python3`, `node`, `npx`, `npm`, `aws`, `git`, `ls`, `cat`, `grep`, `head`, `tail`, `wc`, `mkdir`, `cp`, `mv`, or a script path in the project.
- No heredocs, `for`/`while` loops, `$(...)`, `perl -pi`, `sed -i` or `awk` programs on the command line. Write a script with the file-write tool into the project's `tmp/` folder and run it.
- Edit source files with the file tools, never with shell text substitution.
- Keep scratch files inside the workspace (`tmp/`), not in `/tmp` or the home directory.
- Don't create virtual environments or install packages unless the task needs it; say why in one line.
- Never `sleep` longer than 60 seconds in one call. Poll for the condition you need, in a script with a timeout, and print progress.

If a command you need doesn't fit these rules, write it as a script first.

## Workflow shape

- A workflow must not take longer than doing the same task directly. Small and medium tasks: at most build, review, finish. Add plan, setup or report steps only when the task needs them.
- Put decisions, paths and the done check in the brief once. Don't make steps re-discover them.
- Live verification of the real system beats committed tests for agent-written code. Follow the project's testing steering.
- Deploy loops dominate once prompts are gone. Prefer deploy paths that change only what differs (see the `deformation` skill for AWS).

## Measure

- Measure every workflow and direct session with the timing tool. Reference implementation: `finance-agent-world/tools/workflow-timing/workflow_timing.py`. It reports model time, tool time by category, approval waits, pauses and machine sleep from the session transcripts in `~/.kiro/sessions`.
- Record findings and raw JSON with the project, not only in the conversation.
- For AWS installs, take CloudFormation durations from stack events (`cfn_timing.py`). AWS keeps them 90 days, even for deleted stacks.

## Keep the machine awake

A laptop on battery idle-sleeps even while an agent works. On 2026-11-16 an overnight workflow got 6 minutes of work done in 7.5 hours. The Mac slept, woke for 2 to 3 seconds every 15 minutes, and each wake ended in a network error and a retry. The timing showed it as 344 minutes of "model time" at 8.6 minutes per call.

- Before a long or overnight run, plug the machine in, with "Prevent automatic sleeping when the display is off" enabled. With the lid closed, the external display must stay connected (standby is fine, switched off may not be).
- If a run is unexpectedly slow, check `pmset -g log` for Sleep and DarkWake lines before blaming the model or the tools. `pmset` keeps only a few days of history, so save the intervals as data.
