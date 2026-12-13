---
name: bug-diagnosis-retrospective
description: Diagnose and reproduce reported software bugs or unexpected behavior, show and apply the smallest fix once the cause is confirmed, and retrospect on automated prevention.
---

# Bug diagnosis and retrospective

## 1. Diagnose

Use temporary artifacts during diagnosis. Leave project files unchanged until you confirm the cause. Get explicit approval for destructive actions or external side effects.

Reproduce the bug through the reported interface. Record the smallest trigger, environment, expected and actual results. If intermittent, isolate the trigger or trace runtime state.

Trace callers and regression history. List competing causes. Choose the probe that best separates them, observe runtime state, and repeat until you confirm the first wrong decision or hit a blocker. Was the state valid? If so, handle it where it failed. If not, fix its producer rather than masking it downstream. Search for the same fault elsewhere.

## 2. Show the fix and proceed

Once the cause is confirmed, show the decisive evidence and the smallest proposed code diff in chat. Note risks and how you'll verify it. Proceed immediately without waiting for approval.

If the cause remains uncertain, report what you tried and what evidence is missing. Ask for specific input rather than patching a guess.

## 3. Fix and verify

When feasible, run a focused behavioral regression test before the fix and confirm it fails for the right reason. Otherwise explain why. Apply the smallest correction. If evidence changes the diagnosis, return to step 1. Remove your temporary probes and edits based on disproved hypotheses.

Rerun the original trigger through the same interface, the regression test and relevant checks. Report the cause and fix with brief, redacted before/after output. A passing unit test alone cannot confirm a user-facing fix. Mark blocked or inconclusive checks explicitly. Leave the fix and regression test uncommitted for review. Offer to keep or revert them; if asked to revert, undo only your changes.

## 4. Retrospect

Why did this escape? Check relevant tests, CI, rules, review history and production signals. Separate observed gaps from unknowns. Look for prior examples before calling a pattern recurrent. If diagnosis was costly, name a cheap signal that would have exposed the decisive fact.

Distinguish the regression test from broader prevention. Identify the earliest practical automated check and how it catches this bug. Rank options by benefit and cost: eliminate the invalid state by design, then consider types, actionable lint, or behavioral tests. Reserve prose for judgment calls. Explain why stronger options don't fit.

Report findings in chat and ask separately before changing safeguards.

## 5. Apply approved prevention

Implement only approved safeguards. Where feasible, show the same check rejecting the original fault and accepting the fix. Report results and limits.
