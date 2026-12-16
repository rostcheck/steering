---
name: deformation
description: Build or operate a "Deformation" deploy tool, a boto3-only installer that replaces CloudFormation, CDK and the AgentCore CLI with one idempotent ensure/remove function per element. Use when installs or updates through CDK or CloudFormation are too slow, when a stack failed or rolled back, when a project needs a fast dev deploy loop on AWS, or when asked to "deform" or directly deploy a stack.
---

# Deformation: deploying to AWS without CloudFormation

Deformation ("de-CloudFormation") is a deploy pattern for agent-driven development. It was proven on 2026-11-16 by installing the FinSim simulator (75 elements: Lambdas, DynamoDB, SQS, EventBridge, Step Functions, API Gateway, S3, CloudFront, four Bedrock AgentCore runtimes, an AgentCore gateway with Cedar policies). Measured against CDK on the same system:

| | Deformation | CDK / CloudFormation |
|---|---|---|
| Fresh install | 4.1 to 4.3 min | 27.5 min (9.2 of it CloudFormation, 8.8 failed creates and rollbacks) |
| Re-run, nothing changed | 6 s | always a full synth and stack update |
| One IAM statement, one Lambda, one dashboard file | 1 to 4 s | 1.5 to 5 min |
| One AgentCore agent's code | 22 s | about 1 min per CLI stack |
| Repair one element deleted by hand | 1 s (62 s for SQS: name cooldown) | rollback or full update |
| Teardown | 3.5 to 6.6 min (CloudFront disable time varies) | 3.6 min (both bound by AgentCore runtime and CloudFront deletes) |

Reference implementation: `finance-agent-world/deploy/` (about 3,500 lines of Python). Read its `deploy/lib/core.py` before writing a new one.

## Counter-tenets

| CloudFormation | Deformation |
|---|---|
| Declarative end state, an engine plans the steps | Imperative boto3 in plain Python that an agent can read and step through |
| A managed engine runs the deployment | Runs locally at API speed. The agent is the reconciliation loop |
| A stack succeeds or rolls back as one unit | Every element stands alone. A failure stops there, and what was created stays |
| Failure means rollback and start over | Failure means fix it and re-run that one element. Patching in place is normal |
| Change only through the stack, or drift | Re-ensure any element at any time, in any order. AWS is the source of truth |
| The engine decides what to update | Each element discovers, compares and changes only what differs, or skips |

## When to use it, and when not

- Use it for development and demo installs, fast update loops, and any project where CDK or CloudFormation time dominates the edit-deploy-check cycle.
- Keep CDK where a template is required (for example a published AWS solution). Then both paths have to be maintained. Port IAM statements from the synthesized template so the two stay comparable.
- Deformation skips the review a CloudFormation changeset gives. Use `--plan` as the review.

## Architecture

### Framework (`lib/core.py`, about 300 lines)

- `Ctx`: region, account, `plan` and `wait` flags, config, lazily created shared boto3 clients, and a thread-safe `cached(key, fn)` for lookups many elements share.
  - Client config: `retries={"mode": "adaptive", "max_attempts": 10}`, `max_pool_connections=50`, `connect_timeout=10`, `read_timeout=40`. The default 60 s read timeout once stalled a read-only run for a minute. Give long calls, such as a Lambda invoke that seeds data, their own client with a longer timeout.
- `Track`: collects one element's changes. Every write goes through `t.do(description, fn, create=False)`. In plan mode `fn` is skipped, so the same code is the plan. `t.note()` adds information that isn't a change. The status is derived from the changes: `unchanged`, `created`, `updated`, `would-create` or `would-update`.
- Registry: `@element("kind:name", deps=(...), slow=False)`, or `register(...)` in a loop for families (tables, queues, Lambdas). `@removes("kind:name")` attaches teardown.
- Runner: a thread-pool DAG. Slow elements start first, independent ones run in parallel, and dependencies are enforced only among the selected ids. After the first failure no new element starts, the running ones finish, and dependents are reported `skipped`. Teardown runs the reverse graph. Drop edges that only matter for create order (a role that merely names a resource), or teardown waits for nothing.
- Every run prints one line per element (status, seconds, changes), a summary with the slowest elements, the exact command to re-run failures, and writes timing JSON.

### Element contract

```python
@element("queue:invocations", deps=("queue:invocations-dlq",))
def ensure_invocations(ctx, t):
    sqs = ctx.client("sqs")
    url = queue_url(sqs, NAME)                              # 1 discover by deterministic name
    want = {"VisibilityTimeout": "330", "RedrivePolicy": redrive(ctx)}
    if url is None:
        t.do(f"create queue {NAME}", lambda: create_queue(sqs, NAME, want), create=True)
        return
    have = sqs.get_queue_attributes(QueueUrl=url, AttributeNames=["All"])["Attributes"]
    diff = {k: v for k, v in want.items() if not same(have.get(k), v)}   # 2 compare
    if diff:                                                  # 3 apply only the difference
        t.do(f"set {sorted(diff)} on {NAME}", lambda: sqs.set_queue_attributes(QueueUrl=url, Attributes=diff))
    # 4 verify with a cheap read-back when not in plan mode

@removes("queue:invocations")
def remove_invocations(ctx, t):
    url = queue_url(ctx.client("sqs"), NAME)
    if url:                                                   # tolerate absence
        t.do(f"delete queue {NAME}", lambda: ctx.client("sqs").delete_queue(QueueUrl=url))
```

Rules:
- An element reads its inputs (ARNs, URLs, ids) from AWS by name, never from an earlier step in the same run. That's what makes "ensure just this one" work.
- Compare semantically: JSON policies parsed and normalized, header names case-insensitive (API Gateway stores CORS headers in lower case), code by hash (`CodeSha256`, object ETag) so unchanged code is never uploaded.
- An element is one thing, or a small group that only makes sense together (a Lambda with its role, policy and event source mapping, a queue and its dead-letter queue).

### State and naming

- No state file. Discover by deterministic names, plus tags (`created-by=<tool>`) where names aren't unique.
- Global names (IAM roles and policies, S3 buckets, CloudFront OAC) end in `-<region>`, so two regions never overwrite each other. Never write a name that belongs to another install.
- Keep regional resource names identical to the existing code's expectations, so application code doesn't change.
- A write guard in config: `allowed_write_regions`. `ensure`, `teardown` and `verify` refuse other regions. `--plan`, `list` and `sweep` are read only and work anywhere, so the live production install can be inspected safely.

### Command line

```
python3 deploy/deploy.py --region R                     full install or update (main flow)
python3 deploy/deploy.py --region R --plan              what would change, nothing written
python3 deploy/deploy.py --region R ensure lambda:tick queue:invocations   ids or whole kinds (lambda, table)
python3 deploy/deploy.py --region R list                every element: ok / missing / drift
python3 deploy/deploy.py --region R teardown all        or teardown <element>...
python3 deploy/deploy.py --region R sweep               what still exists under our names (read only)
python3 deploy/deploy.py --region R verify              live checks after an install
python3 deploy/deploy.py --region R --label NAME ...    keep the timing JSON as research data
```

One plain command per call, with no environment variables, so agents never trigger approval prompts.

## Speed rules

- Start slow elements first and make only their real consumers wait. CloudFront takes about 3 min to reach Deployed, but nothing except the final URL check needs it (`--wait` only when you need it). AgentCore runtimes are independent of each other.
- Handle IAM propagation with retries on the specific error messages, never fixed sleeps. Retry on all of these after a new or changed role:
  - Lambda CreateFunction: "The role defined for the function cannot be assumed by Lambda", and "KMS CreateGrant ... does not refer to a valid principal".
  - AgentCore gateway: "failed to perform AssumeRole on Gateway role", and "Access denied while calling GetPolicyEngine".
- Parallel writes to one shared resource policy conflict. For example, five EventBridge rules adding permissions to one Lambda give `ResourceConflictException`. Use a per-resource lock plus a conflict retry.
- Package Lambda code once (shared zip) and upload per function only when the hash differs. Upload static sites to S3 directly, only changed files, then one CloudFront invalidation.

## AWS behaviors learned the hard way

- **SQS:** a deleted queue's name can't be reused for 60 s (`QueueDeletedRecently`). The element waits it out.
- **EventBridge:** `events:ListRules` is not authorized against bus or rule ARNs. Grant it on `*`. CDK stacks often carry this bug silently.
- **AgentCore runtimes:**
  - Create one from a code zip in S3 with `bedrock-agentcore-control` `create_agent_runtime`. A new zip means a new runtime version. Wait for READY, which takes about 25 s.
  - Delete takes about 3.3 min.
  - The entry point `["opentelemetry-instrument", "main.py"]` gives ADOT spans.
- **AgentCore observability parity:** the AgentCore CLI's only non-CloudFormation step that matters is enabling Transaction Search, with four calls:
  - Application Signals `start_discovery`
  - a CloudWatch Logs resource policy for X-Ray
  - `xray update_trace_segment_destination(Destination="CloudWatchLogs")`
  - `xray update_indexing_rule` for Default
  The CLI's CDK constructs create only the role and the runtime. Treat Transaction Search as shared account state, and make its `remove_` a no-op that says so.
- **AgentCore gateway policies:** create the `permit` policies and let them reach ACTIVE before creating the `forbid` policies. Otherwise forbids fail as "Overly Restrictive". After deleting a policy, wait for the delete before re-creating it (`ConflictException`).
- **CloudFront:** teardown needs disable, wait until deployed, then delete. That took 164 s in one run and 390 s in another. Run it in parallel with everything else.
- **AgentCore gateway tracing is off by default.** A gateway made through the API writes no `AgentCore.Gateway.*` or `AgentCore.Policy.*` spans. The console toggle creates three CloudWatch Logs objects: `put_delivery_source(logType="TRACES", resourceArn=<gateway arn>)`, `put_delivery_destination(deliveryDestinationType="XRAY")` and `create_delivery`. Create them as their own element after the gateway, re-create the source if the gateway is recreated (new ARN), and delete the delivery, then source, then destination on teardown. We missed this in the first parity pass because it only compared runtimes.
- **Observability check:** invoke a runtime without a trace header and look for `POST /invocations` and `chat <model id>` spans in `aws/spans`. An inherited `Sampled=0` header from a Lambda suppresses all spans.
- **Log groups:** CloudFormation keeps them on delete, and so should teardown. List them in the sweep as retained.

## Porting from CDK or CloudFormation

1. `npx cdk synth`, read only, then build an inventory: every resource mapped to an element id, with counts per type. Write it down (`INVENTORY.md`) and check the live counts against it after the first install.
2. Port IAM statements from the synthesized template as static data. One role per Lambda, one inline policy. The tool never imports CDK.
3. Fold the post-deploy setup scripts into elements. Missing setup steps are the usual reason fresh installs come up partly broken.
4. If the existing checks read stack exports, teach them to resolve by name too, without removing any check.

## Proving it works

- Run the protocol on a non-production region:
  1. Fresh install.
  2. No-op re-run (all `unchanged`).
  3. Single-element changes, timed.
  4. Out-of-order repair of a resource deleted by hand.
  5. Teardown plus an independent leftover check.
  6. Reinstall.
- After each install, run the project's deployment check and a live run. Count real outcomes in the data, and scan all runtime and Lambda log groups for AccessDenied and 5xx from the start of the install, not only during the live run.
- Keep the timing JSON (`--label`). Compare it with the CDK baseline from CloudFormation stack events, which AWS keeps 90 days even for deleted stacks.

## Working conventions

- Long runs: keep the machine plugged in and awake. A laptop on battery idle-sleeps, and an overnight workflow got 6 minutes of work done in 7.5 hours.
- A failure is a normal event: read the error, fix the element or the resource, re-run that element, and record the fix and how long it took.
