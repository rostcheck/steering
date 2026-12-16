---
description: REQUIRED reading before writing or changing any code, script, config or deploy tooling. No fallback paths without the architect's explicit approval for that specific fallback. Code works or fails loudly.
inclusion: always
---
# No fallback paths without explicit approval (required for every agent and sub-agent)

Fallback code is an AI antipattern. It hides failures, makes behavior depend on which path happened to run, and turns a clear error into a wrong answer, an open door or a silent cost. The rule: **code works or breaks.** Only the user (the architect) can approve a fallback, and an approval covers only the one fallback they approved.

## What counts as a fallback

Any path that handles a failure, a missing value or a missing configuration by doing something other than failing with a clear error:

- `catch` / `except` that logs and continues, returns a default, or returns empty, null or false
- default values standing in for required input or config: `x ?? 'default'`, `x or ""`, `os.environ.get("X", "...")`, `process.env.X ?? ''`, "unknown" labels, placeholder strings, dummy IDs
- "if missing, skip" or "if not configured, allow": fail-open guards, auth or checks that turn off when their config is absent
- serving a stale or last-known-good value after a refresh failed
- trying A, then B, then C: parsers, endpoints, models, regions, credentials, data sources
- degraded or "best effort" modes, and flags that turn a feature off on error
- mock, stub or simulated modes standing in for a real dependency (also forbidden by the testing rule)
- errors swallowed in promises or background work: `.catch(() => {})`, `except: pass`, `try/finally` that drops the error

Not fallbacks:

- input validation that rejects with a clear error (4xx, raise)
- required config that raises when absent
- a bounded retry of the same operation on a transient error that then fails
- an idempotent "create if absent" step in deployment tooling (ensure/reconcile)
- a cache whose refresh failure is surfaced as an error, never hidden by serving the old value
- a default that is part of a documented contract the user approved (say so in the code)

## What to do instead

1. Make the failure explicit: raise, throw or return an error status whose message names the missing thing. Prefer failing at deploy or startup over failing at the first request.
2. If you think a fallback is needed, STOP and ask before writing it. One short paragraph: what fails, what the fallback does instead, what it could hide or open (access, cost, wrong data), and the no-fallback alternative. Wait for an explicit yes.
3. Mention a fallback in a plan or design by name, one item per fallback. "Yes, implement" for a plan that mentions one in passing is not approval; ask separately.
4. Record each approved fallback next to the code: `APPROVED FALLBACK (<who>, <date>): <why>`. A fallback without that comment is a defect.
5. If you find an existing fallback in code you are touching, tell the user. Do not extend it, and do not remove it unasked unless it is in the scope of your task.

## Before you report done

Review your own diff for the patterns above: `catch`, `except`, `||`, `??`, `or ''`, `.get(` with a default, `if not x: return`, `.catch(() =>`, `default`, `unknown`, placeholders. Every hit is either removed or listed to the user as a fallback needing approval. Say "no fallbacks added" only after doing this review.

## Delegation (orchestrator duty, no exceptions)

State verbatim in the prompt of EVERY agent and sub-agent you start (workflow briefs, step prompts, messages to running steps): "Read the no-fallbacks steering (~/.kiro/steering/no-fallbacks.md). Code works or breaks. Do not write a fallback path of any kind without the user's explicit approval for that specific fallback." Check sub-agent output against the list above before accepting it. If an agent added a fallback, reject the output and re-delegate.
