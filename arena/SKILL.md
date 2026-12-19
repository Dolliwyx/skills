---
name: arena
description: Compare independent solutions to the same task and combine their strongest parts into one verified artifact. Use when the user requests an arena.
---

# Arena

## Frame the comparison

Define one deliverable and three to six observable criteria. Keep the scoring rubric private. Give each candidate the same task, user constraints and starting material, including relevant uncommitted changes.

Use native `spawn_agent` with `fork_turns: "none"` for every candidate and judge. Follow the user's AGENTS.md default of `gpt-6.3-astra` at `medium` unless the user overrides it. Include applicable instructions in each brief and prohibit further delegation.

## Generate independent solutions

Default to three candidates. Launch as many as available slots permit, then use `wait_agent` and batch the rest. Ask each for an artifact and a brief rationale. Keep other attempts out of its context.

Native agents share the checkout. Have each return text or a patch, or provide separate temporary copies of the same input with exclusive write paths. Leave the original untouched until selection. Inspect each output. Replace a missing candidate if needed to obtain two usable results. If fewer than two remain, report that comparison was unavailable.

## Judge and select

Randomize labels and strip author, model and run identifiers. Give a fresh read-only judge the task, rubric and anonymized artifacts. Ask for evidence and a score per criterion plus a recommended base. This provides an independent context with the same default model.

Read and score each artifact yourself before consulting the verdict. Resolve disagreements against the evidence. If judging fails, disclose it and use your own scores. Break ties in favor of simpler maintenance and smaller interfaces.

## Synthesize and verify

Start from the strongest base. Incorporate only changes that improve it against the rubric. If solutions converge, keep the simplest complete one. Resolve conflicting assumptions before combining changes.

Exercise the final artifact against the original requirements. For nontrivial implementations, use a fresh read-only verifier on the integrated result. Deliver one artifact with a short note on the choice, judge's verdict, useful contributions, rejected tradeoffs, dropouts and verification.
