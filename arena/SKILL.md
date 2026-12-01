---
name: arena
description: "Compare independent parallel candidates, pick a base, and graft the strongest parts into it."
disable-model-invocation: true
---

# Arena

Use Pi's `Agent` tool for independent candidates and a cross-judge. Open one task per phase (Frame, Fan out, Cross-judge, Pick, Graft, Verify) with `TaskCreate` and track completion with `TaskUpdate` before launching agents. Invoking Arena requests this bounded multi-agent comparison; use `SubagentWorkflow` only when the user explicitly requests workflow orchestration. Keep the parent responsible for selection, synthesis and verification.

## Phase A: Frame

Every candidate gets the same prompt, so the prompt is the contract.

1. State the artifact each candidate is producing.
2. Derive the rubric, 3-6 concrete gradeable criteria for what success looks like on *this* task. It is the picker's tool in Phase D. Candidates only see the task.
3. Default to three candidates. Use `subagent_type: "general"` for proposals and `"worker"` for implementation. Use configured agent defaults unless the user selects available models or reasoning levels. Agent-file settings take precedence over call parameters (`model`, `thinking`); check effective settings before claiming a requested selection or model diversity, and report conflicts. Prefer diverse available model families for judgment-sensitive work; repeating a model is acceptable. Keep at least two successful candidates for comparison.
4. Give candidates identical shared grounding and independent output locations. For text-only proposals, the returned text is the artifact. For implementations in a clean committed git baseline, use `isolation: "worktree"` when the live Agent schema exposes it and agent settings permit it; otherwise use separate temporary directories initialized from the same relevant source, including authorized uncommitted changes. Verify effective isolation before accepting parallel file writes. Keep the main checkout untouched during fan-out.

## Phase B: Fan out

Spawn all N `Agent` calls in one message with `run_in_background: true` and `inherit_context: false`. Give each the same task and grounding, an independent output location if needed, and a unique label. Ask for the artifact (or its path/branch) and a short rationale naming the alternatives considered and rejected. Keep the rubric and other candidates' work out of their prompts.

Wait for completion notifications rather than polling. Collect full results with `get_subagent_result` after completion if needed; inspect actual artifacts, including any worktree branch. If a candidate produces no usable output, note the dropout and proceed if at least two remain; otherwise replace the missing candidate or report that a comparison was not possible.

## Phase C: Cross-judge

After Phase B completes, spawn a fresh read-only `Agent` with `subagent_type: "verifier"`, `inherit_context: false`, and `run_in_background: true`. Provide the task, rubric, and anonymized candidate artifacts (or readable paths; materialize worktree artifacts separately if necessary). Ask for criterion-by-criterion scores, evidence and a recommended base. Prefer an available verifier configuration with a different effective model vendor than the parent when both identities are known; otherwise use the verifier default and report that vendor independence was not established. If judging fails, report that limitation. Read the candidates in Phase D while the judge runs.

## Phase D: Pick a base

Read every candidate end to end before picking. Score each against the rubric criterion by criterion, not on holistic feel, and compare with the cross-judge when Phase C ran one. Agreement on the base confirms the pick. Disagreement means one of you is biased or the rubric was ambiguous. Read both rationales before deciding.

Pick the base a future maintainer can extend most easily without breaking invariants. When two feel tied, prefer the cleaner boundary or smaller API, to minimize complexity.

## Phase E: Graft

Walk each losing candidate once more for what is worth porting into the base, usually one or two things per candidate, not most of it. Fold each graft in by hand, so the result stays coherent under one mental model. Don't paste mechanically.

If the candidates converge on one shape, that is strong agreement. Note it and ship the consensus shape. No graft is needed. If they wildly diverge, Phase A was under-specified. Reframe and re-run rather than averaging the divergence.

## Phase F: Verify

Verify the synthesized artifact against the task's observable success criteria, using focused checks against the real artifact. For non-trivial implementation changes, obtain an independent verification from a fresh `verifier` agent before declaring completion. If verification finds a problem the arena missed, either Phase A was wrong (re-frame and re-run) or a candidate caught it and you missed the graft (go back to Phase E). Don't paper over it.

## Outputs

One synthesized artifact, with a short synthesis note alongside naming the base and why, the cross-judge's verdict or that Phase C skipped the judge, each graft with its source candidate, what was rejected and why, any convergence or dropouts, and the verification result.
