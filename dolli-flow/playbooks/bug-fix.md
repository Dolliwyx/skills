# Bug fix

1. Diagnose without changing project files. Reproduce the symptom where it occurs, using temporary artifacts as needed. Record inputs, expected and actual results, and a repeatable check. For regressions, compare against a known good baseline when available.
2. Trace the first incorrect state. Test competing causes against runtime evidence. If blocked, report attempts and uncertainty; ask for missing evidence or approval of a clearly labeled best-effort plan with an alternative check.
3. Present the evidence, cause, proposed change, scope, risks and regression check. **Wait for explicit approval of the fix plan before editing or dispatching implementation.** An already approved, unchanged plan suffices.
4. Add a failing regression test where practical, then correct the cause. If the approach materially changes, seek renewed approval.
5. Repeat the original check on the same surface. Show the before and after results, run affected tests and identify any remaining gap in automated prevention.
