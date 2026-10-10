# Unclassified sample review

A random sample of 100 of the 5,439 CRAN packages that import, depend on, or suggest ggplot2 but meet none of the three criteria in the working definition (reviewer R1-2), classified by four criteria. Figures come from each package's own rendered vignettes, README, or pkgdown reference pages.

## Classification

Drawn with `set.seed(20260125)` from the 2026-01-25 snapshot in `data/cran_objects.RData`. Each package's R code (current CRAN version, via the CRAN GitHub mirror) was parsed in R, and its help-page examples, vignettes, README and demos were searched for ggplot2 code. A package is placed in the lowest-numbered criterion it meets; every criterion it meets is ticked on its card. **1**: defines a ggproto object, a `layer()` function, a scale via `continuous_scale()`/`discrete_scale()`, or a complete theme. **2**: defines a function that calls `ggplot()` (exported entry points and internal helpers listed separately). **3**: ggplot2 code appears in its examples, vignettes, README or demos. **4**: none of these. Tests were not examined.