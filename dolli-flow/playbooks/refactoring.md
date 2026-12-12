# Refactoring

1. Capture the current behavior before moving code. Run relevant tests or record representative outputs. If coverage is missing, add a characterization check first.
2. Name the complexity to remove and the simpler ownership or call structure that replaces it. Keep newly discovered bugs and feature requests separate.
3. Reshape in small steps, checking the behavior after each. Migrate all affected callers of changed internal APIs; check string references and configuration as well as symbols.
4. Compare the same inputs before and after. Show what got simpler and the evidence that behavior stayed the same. Type checks alone do not establish equivalence.
