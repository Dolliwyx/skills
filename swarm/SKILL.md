---
name: swarm
description: Divide work among parallel agents or race independent attempts and return one verified result. Use when the user requests a swarm.
---

# Swarm

## Divide the work

State the deliverable and how to verify it. Choose the smallest useful team.

- Partition independent tasks by scope. Give each writable file one owner. Keep shared edits with the parent.
- For a pipeline, start each stage when its inputs are ready. Run independent stages concurrently.
- For a race, give workers the same brief and separate output locations. Declare the selection rule before dispatch (first verified pass, rank all, or combine the strongest parts).

## Dispatch

Use native `spawn_agent` with `fork_turns: "none"`. Follow the user's AGENTS.md default of `gpt-6.3-astra` at `medium` unless the user overrides it. Check the available slots and run excess work in batches. Use `wait_agent` for pending results.

Give each worker a self-contained brief with the goal, relevant constraints, inputs, allowed paths, dependencies, acceptance check and expected output. Keep workers from delegating further. For commit comparisons include exact SHAs. For measurements define a sample, count and order.

Workers share the checkout. Use disjoint paths or return proposed patches for the parent to apply. Keep race attempts independent. Ask for a slice ID, PASS, ISSUES or BLOCKED, changed paths, evidence, checks and gaps. Include all confirmed issues.

## Integrate and verify

Account for every slice. Retry a missing or invalid result once when practical. Record unresolved gaps. Inspect the artifacts, deduplicate findings and apply the declared selection rule. Integrate accepted changes in dependency order, preserve unrelated edits and run the combined checks. For nontrivial changes, have a fresh read-only worker verify the integrated result against the request.

Return one concise report covering outcomes, evidence, gaps, any race decision and the final verification result.
