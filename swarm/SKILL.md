---
name: swarm
description: Execute parallel software engineering work and consolidate verified results.
disable-model-invocation: true
---

# Swarm

Adapted from [pstack swarm](https://github.com/backnotprop/pstack/blob/main/skills/swarm/SKILL.md) (MIT) for Pi with `pi-subagents` and `pi-tasks`.

Explicit invocation authorizes multi-agent orchestration for the requested task, within its existing permissions and safety boundaries. Use for ordinary development, research, and defensive review; keep exploit development and offensive operations out of delegated work.

## 1. Frame

Create tasks for Frame, Fan out, Aggregate, and Report. State the deliverable, observable acceptance criteria, and smallest useful number of workers. Identify slices, dependencies, and shared files before dispatch.

Choose a shape:

- **Partition:** independent slices with one consolidated result.
- **Race:** independent attempts on the same brief. Declare first pass, rank all, or best-of and the judging criteria before dispatch.
- **Pipeline:** dependent stages within each slice, independent slices progressing concurrently.
- **Verified swarm:** independent evidence checks after each slice completes; use when changing code or validating consequential findings.

Frame is complete when each required slice or race arm has an owner, scope, and acceptance check.

## 2. Fan out

Use `Agent` for a simple fan-out; dispatch independent agents in one message. Use `SubagentWorkflow` for deterministic multi-stage work, with `pipeline()` for independent chains and `parallel()` when aggregation genuinely requires all results. Follow the tools' current schemas. Use background completion notifications rather than polling.

Select the existing agent type by responsibility: `explorer` for read-only inspection, `researcher` for external sources, `worker` for implementation, `verifier` for independent checks, and `general` for other bounded tasks. Use `advisor` only when explicitly requested by the user. Leave models and reasoning at their configured defaults unless the task requires an override; declare model-race arms before dispatch.

Each brief stands alone: include the original goal, slice, relevant paths, allowed changes, dependencies, expected artifact, verification method, and report format. For commit checks pin exact SHAs; for measurements specify sample count, sample definition, and order. Keep scope and tool permissions appropriate to the assigned work.

Use separate worktrees for concurrent writers; for non-Git work use disjoint output paths or serialize writes. Establish a common starting revision and keep shared edits with the main agent. A read-only verifier must inspect the actual artifact or branch produced by its worker, not the original checkout by mistake. Run executable acceptance checks in the appropriate tree; use workflow gates where practical.

Require each result to include slice ID, `PASS`, `ISSUES`, or `BLOCKED`, concrete evidence, changed paths and branch/ref if applicable, checks performed, and remaining gaps. For workflows use structured output when aggregating results programmatically.

Fan out is complete when every required arm has a terminal result or recorded dropout.

## 3. Aggregate

Account for every required slice. Retry a missing or invalid result once if practical, then record the gap. A gap is not a pass. Deduplicate findings and apply the declared race rule. Inspect evidence rather than trusting worker summaries.

For implementation, integrate accepted branches in dependency order into the intended checkout, preserving unrelated changes. Inspect diffs, resolve conflicts within scope, and run combined acceptance checks. Verify non-trivial integrated changes with a fresh `verifier` (no inherited context) against the original request and final artifact. Keep blocked branches available for recovery. Do not push, publish, or merge remotely merely because a swarm ran.

Aggregate is complete when each slice is accounted for, accepted edits are integrated when requested, and combined verification has passed or its failures are explicitly recorded.

## 4. Report

Return one concise report with slice/arm, outcome, evidence, and gaps. Include the race selection rule and winner when applicable, integrated changes and test results for implementation, and any unresolved blockers. Report success only for demonstrated outcomes; distinguish implemented, verified, and blocked work.
