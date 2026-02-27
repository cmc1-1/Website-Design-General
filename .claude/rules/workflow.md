# Design Recreation Workflow

When given a reference image, follow this loop:

1. Write `index.html` from the reference image
2. Screenshot the rendered page
3. Compare screenshot against reference — list every mismatch with specific measurements (e.g., "gap is 16px but should be 24px")
4. Fix all mismatches
5. Re-screenshot and compare again
6. Repeat until no visible differences remain (or user says stop)

Always do at least 2 comparison rounds. Never stop after just one pass.
