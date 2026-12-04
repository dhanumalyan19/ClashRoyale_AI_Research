# Proposed action space

Use a hybrid factorized action: `WAIT` or choose one of four hand slots, then choose legal deployment cell (or spell target cell). A compact grid is easier to mask and train than continuous coordinates; map cell centers to screen/world coordinates in a separate adapter. Include an explicit no-op and action timing at decision ticks. Card-specific masks enforce affordability, placement side/zone and spell restrictions.

A flat product action is large and wastes probability mass on invalid actions. Hierarchical selection (card then location) aligns with SEAT-style research and supports per-card heads. Continuous placement offers precision but requires bounded distributions and robust legal projection. Start with discrete grid and compare resolution/placement error.
