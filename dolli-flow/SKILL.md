---
name: dolli-flow
description: Route a coding task to a playbook, coordinate non-trivial implementation, and verify the result in Pi.
disable-model-invocation: true
license: MIT
---

# Dolli Flow

Adapted for Pi from [pstack’s poteto-mode](https://github.com/backnotprop/pstack/tree/94ebba6275c36a116d99b2057deb94ae8123bcd4/skills/poteto-mode) ([license](LICENSE)).

## Route by outcome

Use the request and conversation to identify the goal. Continue the active task on short follow-ups. Re-route a changed goal, carrying forward decisions and completed checks. If there’s no identifiable task, ask for one.

Before working, read the matching playbook relative to this skill. Skip routing only for mechanical edits with no behavior change (such as a typo) or unrelated work. A new option or a changed contract is a feature even in a one-file project.

| Requested outcome | Playbook |
| --- | --- |
| Explain, review, diagnose or recommend without changes, including “why is this slow?” | [Investigation](playbooks/investigation.md) |
| Correct unintended behavior, including a performance regression | [Bug fix](playbooks/bug-fix.md) |
| Add or change intended behavior | [Feature](playbooks/feature.md) |
| Change structure while preserving behavior | [Refactoring](playbooks/refactoring.md) |
| Improve a measured cost, such as latency or memory use | [Performance](playbooks/performance.md) |
| Resolve a choice with a throwaway experiment | [Prototype](playbooks/prototype.md) |

For mixed requests, choose the primary outcome and include the other relevant checks. For unrelated work, follow normal project instructions. Even a one-line bug fix needs plan approval.

## Ground the task

For non-trivial work, open with the goal and first check. Use `TaskCreate` for playbook steps before starting them and `TaskUpdate` at milestones when available. Report decisions, meaningful progress and blockers rather than every action.

Inspect workspace changes, local instructions, relevant code, callers and tests. Define observable success. Settle factual questions with the cheapest safe check. For unresolved product tradeoffs, offer a recommendation and ask. Continue independent work while waiting.

Proceed with requested reversible local work within scope. Pause for bug-fix approval or material scope changes. Require separate authorization for commits, publishing, merges, destructive operations and consequential external actions.

## Coordinate implementation

Judge complexity by risk, not file count. Make low-risk mechanical edits directly and check them. New behavior, design choices, uncertain diagnosis, shared contract changes and meaningful regression risk require delegation before the first implementation edit.

For non-trivial implementation, own the design and acceptance checks. Name the data shape, its owner and affected boundaries before dispatch. Prefer the smallest change that satisfies the contract.

- Use Pi’s `Agent` with configured defaults. Delegate even a tightly coupled change to one worker. Resolve shared interfaces first and give independent workers disjoint files. Pi commits worktree changes automatically, so use worktree isolation only with explicit commit authorization. Reserve arena and swarm for explicit requests.
- Give each worker the goal, decisions, relevant paths, owned changes, exclusions, acceptance criteria and checks. Include the retry rule below in every brief. Require direct execution without further delegation, preservation of unrelated edits, and a report of changed files, evidence, failed attempts with their premises, and blockers. Keep approval and external actions with the coordinator.
- If no eligible worker is available, say why and implement locally within the same scope.

## Verify

Inspect the actual diff and run the playbook’s checks on the integrated result yourself. Worker reports are not proof. Return a failing case to the responsible worker with the observed evidence. After two failed fixes based on the same premise, test that premise before another attempt.

Report the outcome, changed paths if any, evidence and remaining uncertainty. Distinguish blocked or inconclusive checks from passes.
