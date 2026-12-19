---
name: no-prose
description: Audit agent instructions, replace enforceable rules with checks and test the value of remaining prose. Use when the user requests no-prose.
---

# No prose

Use the named scope or default to the repository root. For an audit only, report proposed changes and leave files untouched.

## Classify and enforce

Inventory agent instructions, rules, skills and relevant specs. For multi-file changes record byte counts before and after. Classify each claim.

- Remove duplicate descriptions of behavior after confirming the source, type or check already enforces it.
- For recurring mistakes, prefer an API or type that prevents invalid states. Otherwise add a focused lint or test with an actionable failure. Demonstrate the failure on a real violation and the pass on valid input before removing the instruction.
- Keep concise judgment calls and move task-specific guidance to the relevant scope. Preserve operational, security and data-loss safeguards until an equivalent control is active and verified.

Stop if only required safeguards remain or there is no disputed prose. For an audit, describe the next useful comparison without running it.

## Test disputed guidance

1. Choose one or two real tasks with observable checks. Freeze the tasks, checks, exclusion rules, scoring scale and minimum useful improvement before running. Include an unrelated task if a rule may trigger too often.
2. Compare the original instructions, the proposed shorter version and a minimal baseline without optional skills. Keep mandatory safeguards in all three. Vary only the guidance under review. To attribute a result to one rule, remove just that rule in a separate comparison.
3. Prepare isolated copies of the same starting state with neutral names. Give each run only its own input and the same natural request. Hide the rubric, variants, history and other outputs. If inherited instructions or shared files prevent isolation, report that limit and keep uncertain guidance.
4. Run three fresh trials per task and version. In Codex use `spawn_agent` with `fork_turns: "none"` and the AGENTS.md default of `gpt-6.3-astra` at `medium` unless the user overrides it. Batch within available slots and use `wait_agent`. Keep the model and settings constant across versions.
5. Run objective checks first. For subjective criteria, give a fresh read-only judge anonymized outputs and one rubric. Reverse pair order on a second pass and count reversals as ties. Check whether length alone predicts the winner.
6. Inspect available run records for this task only. Flag missing runs, exposure to other versions and failures to load the assigned guidance. Include all assigned runs in the totals. Treat unverifiable blinding or differences within normal variation as inconclusive.

Report checks, medians, spread, failures, exclusions and byte changes. Keep disputed guidance when evidence is inconclusive. Prune only where the agreed threshold supports removal and no required check regresses. Rerun the checks on the final files.
