# Bug fix

1. Diagnose without changing project files. Reproduce the symptom where it occurs, using temporary artifacts as needed. Record inputs, expected and actual results, and a repeatable check. For regressions, compare against a known good baseline when available.
2. Trace the first incorrect state. Test competing causes against runtime evidence. If reproduction is blocked, try an alternative check. If the cause remains unclear, report the uncertainty and request only the missing evidence needed to proceed.
3. State the evidence, cause, proposed change, scope, risks and regression check. Follow the skill’s reversibility rules.
4. Add a failing regression test where practical, then correct the cause.
5. Repeat the original check on the same surface. Show the before and after results, run affected tests and identify any remaining gap in automated prevention.
