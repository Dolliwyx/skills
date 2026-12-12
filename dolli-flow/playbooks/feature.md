# Feature

1. Trace how the closest existing behavior works. Turn the request into observable examples, including relevant edge cases and failures.
2. Sketch the smallest design: which component owns the data, what crosses each boundary and where external input is validated. Resolve compatibility and migration needs for existing callers.
3. Implement a complete path through the affected layers, including tests. Keep each incremental change independently checkable.
4. Exercise the real entry point against the examples. Check that existing callers still work and report the observed behavior.
