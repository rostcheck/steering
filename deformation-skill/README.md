# Deformation

**De**-cloud**Formation**: deploy to AWS with plain boto3, one idempotent function per element, and no CloudFormation, CDK or AgentCore CLI.

This directory holds the Kiro skill that teaches agents the pattern. The working implementation lives in the project it was built for, `finance-agent-world/deploy/`.

## Contents

- `deformation/SKILL.md`: the skill. It covers the counter-tenets, framework design, element contract, naming and state rules, command line, speed rules, AWS behaviors learned along the way, how to port a CDK stack, and how to prove an install works.

## Install

Kiro loads user-level skills from `~/.kiro/skills/<name>/SKILL.md`. Copy the skill there:

```
mkdir -p ~/.kiro/skills/deformation
cp deformation/SKILL.md ~/.kiro/skills/deformation/SKILL.md
```

After editing the skill here, copy it again.

## Why it exists

Measured on 2026-11-16, installing the FinSim simulator into us-west-2 (75 elements, including four Bedrock AgentCore runtimes and an AgentCore gateway):

| | Deformation | CDK / CloudFormation |
|---|---|---|
| Fresh install | 4.1 to 4.3 min | 27.5 min |
| Re-run with no changes | 6 s | full synth and stack update |
| One IAM statement, Lambda or dashboard file | 1 to 4 s | 1.5 to 5 min |
| One agent's code | 22 s | about 1 min per stack |
| Teardown | 3.5 to 6.6 min | 3.6 min |

Approximate improvement, as wall-time reduction:

| Operation | Time saved |
|---|---|
| Fresh install, as measured (27.5 to 4.3 min) | about 84% |
| Fresh install, excluding two failed CloudFormation creates caused by install bugs (about 18.7 to 4.3 min) | about 77% |
| Fresh install, CloudFormation portion only (9.2 to 4.3 min) | about 53% |
| One IAM statement | about 99% |
| One Lambda's code (including the tsc build) | about 89 to 97% |
| One dashboard file | about 98% |
| One AgentCore runtime's code | about 63% |
| Teardown | about 4%, not meaningful (bound by AWS resource deletion, see below) |

Short version: about 75 to 85% faster for a full install and about 90 to 99% faster for incremental changes. Teardown time is set by how long AWS takes to delete the slowest resources (AgentCore runtimes about 3.3 min, CloudFront distribution about 2.7 min), so it does not reflect the tool and is not a useful comparison.

These come from single runs on one machine. The incremental baselines are the 1.5 to 5 min range from the CloudFormation runs, not paired measurements. The fresh-install figure uses a warm Python dependency cache; a cold install was not measured.

Full data and method: `finance-agent-world/tools/workflow-timing/README.md` ("Direct deploy experiment") and the JSON files in `tools/workflow-timing/data/`.

## Counter-tenets in one line each

1. Imperative boto3 that an agent can read, not a declarative engine.
2. Run locally at API speed. The agent is the reconciliation loop.
3. Every element stands alone. No all-or-nothing stack.
4. On failure, fix and re-run one element. No rollback.
5. Re-ensure anything, any time, in any order. AWS is the state.
6. Change only what differs, and skip the rest.

## Caveats

- No changeset review: use `--plan`.
- Two install paths have to be maintained wherever CDK is still required (for example for publishing).
- Teardown is about the same as CloudFormation because AgentCore runtime and CloudFront deletes set the floor. Neither tool can shorten it.
