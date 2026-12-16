---
description: REQUIRED reading before writing any code, check or test. No test suites, no regression runs; the human tests. No mocks or simulation modes ever.
inclusion: always
---

# Testing Rules (required for every agent and sub-agent)

AI agents are good at writing code and poor at perceiving a running system. The human finds in seconds what an agent
needs millions of tokens to approximate. Models write code very accurately; unit tests in model-driven development
are almost useless, and regression tests are worse. Agents deliver features. The human is the integration test.

## Hard rules

1. **No test suites.** Do not create, keep or maintain unit tests, regression tests, end-to-end suites, snapshot tests,
   property tests or test libraries. Maintaining a regression library is not your role and is not acceptable practice here.
2. **No regression runs.** Never run a test suite. Never re-run something that already worked. Never "run everything
   once more to be sure."
3. **Delivered features are verified by the human using the system.** Do not try to replace them.
4. **A check during development is allowed only with a valid reason:** something you cannot judge by reading your own
   code (for example a real AWS call whose permissions, packaging or wiring can only be proven by calling it; a file
   format that must load; a gesture or layout you cannot place without seeing it). Then:
   - Write the smallest throwaway check that answers that one question.
   - Run it ONCE. When it shows the thing works, stop. Never run it again for that thing.
   - Check it in (so the work is traceable), then DELETE it and check in the deletion as a separate commit.
   - You may recover a check from git history if you need it again. It does not live in the tree.
4b. **Console-error check before delivery (required for anything that runs in a browser, and it is NOT a test).**
   Reading text errors is not sensory perception, and the human should never be the one to find a boot crash.
   Before delivering: build, run the app once in your own isolated browser instance and port (never the human's),
   load each major screen once, and capture the console (errors, uncaught exceptions, validation errors, failed
   requests). No screenshots, no assertions, no committed test files; a throwaway script, checked in and then
   deleted per rule 4. Fix errors from our code, deliver, and shut everything down.
5. **When a check fails, fix the code and move on.** Do not loop test, fix, test, fix. Fix from reading the code and the
   failure message. If you need a second look at something visual or audible, ask the human for a 3-second look.
6. **Do not ask the human for verdicts you can avoid asking.** Batch the ones you must ask (one message, a list, links
   to what to look at). Never block on them; keep working on other items.
7. **No sensory-perception work as a substitute for delivery.** No frame strips, contact sheets, audio captures,
   loudness measurements, per-beat screenshot sweeps or similar unless the human asked for a specific one.

## No mocks, no simulation modes (unchanged)

Do not use mocks, stubs, fakes or simulation modes for AWS services or anything else. They test your assumptions, not
reality.
- No `vi.mock()`, `vi.fn()`, `vi.spyOn()` on service clients
- No `simulationMode` flags that return fake responses
- No `{} as any` passed as service clients
- No placeholder or no-op implementations that skip real API calls
- No `console.log` stand-ins for real service interactions

If a throwaway check (rule 4) touches an AWS service, it calls the real service. Agents are checked against real
Bedrock AgentCore, not a stand-in. Bedrock models do NOT require approval; do not tell users to "request model access."
A new Lambda or API endpoint may get ONE deployed smoke invocation (rule 4 applies: run once, then delete it).

## Delegation (orchestrator duty, no exceptions)

The orchestrator MUST, in the prompt of EVERY agent and sub-agent it starts (workflow briefs, step prompts, messages to
running steps), state explicitly and verbatim: "Read the testing steering before doing anything: the workspace file
.kiro/steering/testing.md if it exists, otherwise ~/.kiro/steering/testing.md. It forbids test suites and regression
runs. The human tests." Do not rely on the steering being auto-loaded; agents have ignored it. Also summarize rules 1 to 5
in the brief. If an agent produces or keeps tests, reject the output and re-delegate with this instruction.

## Shell and script execution

- NEVER write inline Python or multi-line scripts directly in shell commands. Escaping issues cause hangs and silent failures.
- Write scripts to files (for example `scripts/my-script.py`) and run them: `python3 scripts/my-script.py`.
- Same for Node: write a `.ts` or `.js` file and run it with `npx ts-node` or `node`.
- For quick AWS checks, prefer `aws` CLI one-liners over inline Python or Node.
