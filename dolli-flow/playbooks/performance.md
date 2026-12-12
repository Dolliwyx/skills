# Performance

1. Define the metric and representative workload. Capture a baseline on the affected surface. Record the command, inputs, environment and enough repetitions to judge noise.
2. Trace the cost. Test the cheapest plausible improvement first: remove unnecessary work, avoid repetition or reduce frequency before adding concurrency or tuning internals.
3. Change one cause at a time. Repeat the same measurement under comparable conditions and check output correctness. Discard unsupported changes without disturbing unrelated work.
4. Report baseline, new value, units, delta and how to reproduce the comparison. Link traces if captured. Call noisy or mismatched measurements inconclusive.
