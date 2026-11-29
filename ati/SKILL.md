---
name: ati
description: Align Then Implement — agree on behavior, edge cases, and success criteria before implementing in small, independently verified steps.
disable-model-invocation: true
---

# ATI — Align Then Implement

Establish the outcome with the user before changing code. Minimize the cost of discovering that an assumption or implementation is wrong. Choose routine implementation details yourself; bring decisions that materially change the outcome to the user.

## 1. Clarify

Read the request and inspect relevant code, callers, tests, and configuration. Identify the assumptions most likely to invalidate the proposed approach. Test them with the cheapest available read-only inspection or existing check before building on them. Distinguish confirmed facts from unverified assumptions; propose a small experiment as the first implementation step when further verification requires a code change.

Discuss the intended behavior with the user through concrete scenarios, proposing expected outcomes and highlighting unresolved choices:

- Outcome and audience: what should improve, and for whom?
- Scope and constraints: what must change, remain unchanged, or stay compatible?
- Normal behavior: what should happen given a representative input, action, or state?
- Edge cases and failures: what should happen at relevant boundaries, invalid inputs, conflicting states, or interruptions?
- Success criteria: what observable result would demonstrate that each agreed behavior works?

Use examples such as given/when/then scenarios or an input/output table. Focus on material cases rather than exhaustive hypothetical ones. Group related questions into short rounds, using the structured question tool when available, and offer concrete options with tradeoffs and a recommendation. Resolve factual questions from evidence; discuss unresolved intent with the user until every material unknown is resolved.

A material unknown is an unanswered question whose answer could change the goal, scope, acceptance criteria, or a consequential tradeoff. Already answered questions need no repetition; routine implementation details need no questionnaire.

**Done:** all material behavior and edge-case expectations are grounded in the conversation or inspected evidence, acceptance criteria are observable, and consequential technical assumptions are verified or have a proposed early check.

## 2. Restate and visualize

Explain the goal in your own words: the intended outcome, scope boundaries, constraints, agreed behavior and edge cases, and observable acceptance criteria. Describe the user's goal, not merely a list of coding tasks. For each criterion, identify the check that would distinguish correct behavior from incorrect behavior. Prefer checks that measure outcomes rather than implementation details.

Place a focused visual beside the brief explanation. Pick the smallest view that makes the outcome clear:

- Logic or state behavior: pseudocode.
- Runtime flow: a call tree.
- UI structure: a component tree with relevant state and ownership boundaries.
- File responsibilities: a shallow file tree.
- Interactions or data flow: Mermaid.
- A change to an existing shape: a focused diff.
- A mostly new target shape: the whole relevant block.
- A visual layout or concept too dense for text: one focused HTML file, opened for the user with an available viewer.

Use real labels from the task and retain only the details needed to confirm the goal. Distinguish proposed behavior from inspected current behavior. Creating a standalone visualization is allowed during this phase; implementation changes wait for approval.

**Done:** the user has a concise restatement, a useful visual, and behavior-based acceptance criteria with proposed checks to review.

## 3. Get approval

Ask explicitly whether the restatement, visual, and acceptance criteria capture the goal and whether to proceed with implementation and independent verification. Request authorization for a fresh verifier if required by the governing instructions. End the turn and wait for approval.

Treat corrections as new clarification input: resolve them, update the restatement and visual, and request approval again. Approval applies to the agreed scope; if later discoveries materially change it, return here with the revised goal before implementing that change.

**Done:** the user explicitly approves the current goal and authorizes implementation.

## 4. Implement and verify

Start with any outstanding assumption checks. For changed behavior, establish a test or other observable check before changing the implementation when practical. For a bug, confirm the regression test fails for the expected reason before fixing it.

Implement the smallest complete change that meets the approved acceptance criteria, following repository conventions and preserving unrelated work. Work in small, reversible increments, preferring a working end-to-end slice over speculative layers. Check each increment before expanding it; abandon or revise an approach as soon as evidence invalidates it. Carry the change through affected callers, tests, fixtures, and configuration, and retain meaningful regression checks.

Verify each acceptance criterion with proportionate checks. After implementation and testing, have a fresh, independent verifier evaluate the result against the approved requirements, relevant paths, and check results, without inheriting the implementer's conversation or rationale. Respect delegation permissions. Review its findings and resolve confirmed issues within scope, then rerun affected checks. If independent verification is unavailable or a check cannot run, identify the limitation and the behavior left unverified.

**Done:** the approved behavior is implemented, relevant checks pass, and independent findings are resolved, or concrete blockers and verification limitations are reported with completed work distinguished from unfinished work.

Report the outcome, relevant changed paths, checks actually run, and remaining limitations briefly.
