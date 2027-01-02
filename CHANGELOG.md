# Changelog

- **2027-01-02** First published reports: regression report, speed benchmark, coverage, charts, dashboard. Report format version 1.
- **2026-12-31** Run 4d56f668 failed 39 of 10,194 cases and its release was held back. Seven calculators now print the math in their steps as MathML, and the test runner did not read MathML: it read 4/9 as 49. The runner now reads it (mvf-runner-3). No expected answer changed.
- **2026-12-31** Run d3b0667f failed 2 of 10,194 cases and its release was held back. Basic Statistics divided a weighted average by the number of values instead of the total of the weights, matched weights to the sorted values, and showed "Weighted Average = 0" when no weights were entered. The page is corrected. The two failing cases had that false 0 in their saved answers, so those two answers were corrected, and five weighted average cases worked out by a separate program were added (list 2026.12-34).
