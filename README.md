# MathCelebrity Mathematical Verification

[Latest regression report](latest-results.md) · [Latest speed benchmark](benchmarks/latest.md) · [Interactive dashboard](https://mathcelebrity.github.io/math-verification/) · [Methodology](METHODOLOGY.md) · [Benchmark methodology](BENCHMARK_METHODOLOGY.md)

![Latest regression status](badges/regression-status.svg) ![Latest speed benchmark status](badges/benchmark-status.svg) ![Calculators with checked answers](badges/coverage.svg)

MathCelebrity publishes automated test results for its rule-based math engine here. Each report names the release and the test list, and shows which answers, calculators, page addresses and PatternIQ™ rules were checked. Runs that fail are published too.

These are our own tests. They are not a certification by another organization, and they do not prove that every possible problem is answered correctly.

## Mathematical regression verification

**✅ Passed** · **10,194 of 10,194** test problems passed, 0 did not · 2026-12-29T21:54:08Z · release site-2026-12-29-13 · test list 2026.12-33

- 9,060 problems are compared with an answer worked out **apart from our calculators**, by a separate program or by hand.
- 1,134 problems are compared only with our own earlier answer. They catch changes, but do not prove that the answer is right.
- Answer-checked problems cover **680 of 748** calculators. 53% of them belong to eight calculators, so the list is wide in some subjects and thin in others.

![Bars: checks passed out of checks required, for each kind of check](charts/latest/accuracy-by-assertion.svg)

![Line: pass rate of each full run](charts/latest/pass-rate-history.svg)

![Bars: share of calculators with checked answers in each subject](charts/latest/calculator-coverage.svg)

![Bars: PatternIQ rules in use, tested, and passed](charts/latest/pattern-coverage.svg)

## Computational speed benchmarks

Median **20,204 µs**, 95th percentile **24,584 µs**, 137 problems, 2026-12-29T21:55:33Z. This is the time of the whole calculator page program, without the search and the network. It is not the time of the mathematics alone.

![Line: median and 95th percentile time of each benchmark](charts/latest/solver-time-history.svg)

![Bars: median time by subject](charts/latest/subject-performance.svg)

![Change in time by subject](charts/latest/category-improvement.svg)

## Data and history

[Regression data (CSV)](data/regression-history.csv) · [Benchmark data (CSV)](data/benchmark-history.csv) · [Coverage (CSV)](data/calculator-coverage.csv) · [Example problems (JSON)](sample-tests/examples.json) · [Reports](reports/) · [Benchmarks](benchmarks/history/) · [Monthly and annual summaries](summaries/)

For programs: [`latest-results.json`](latest-results.json) and [`benchmarks/latest.json`](benchmarks/latest.json), with their [schemas](schemas/).

## How to cite

Use the details in [CITATION.cff](CITATION.cff), and add the one report that you used. The latest results change with every test, so link to a dated report at a fixed commit:

> MathCelebrity LLC. *Mathematical Verification and Performance Benchmark Data*. Report RUN_ID, DATE, test list LIST, release RELEASE. https://github.com/mathcelebrity/math-verification/blob/COMMIT/reports/…

The run ID, date, test list and release are at the top of each report. To get the address with the commit, open the report on GitHub and press the `y` key. The results on our site: [mathcelebrity.com/verification.php](https://www.mathcelebrity.com/verification.php).

## License

The reports, data, charts and documents in this repository are © 2026 MathCelebrity LLC and licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). You may share and adapt them, also commercially, if you credit MathCelebrity LLC, link to the license and say whether you made changes.

The license does not cover the MathCelebrity calculators, website or API, the [PatternIQ™ specification](https://github.com/mathcelebrity/patterniq), or the MathCelebrity® and PatternIQ™ names and logos.
