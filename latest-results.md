# Regression verification report

**✅ Passed** · 8,892 passed of 8,892 planned · finished 2026-12-28T00:23:37Z

| | |
|---|---|
| Release tested | site-2026-12-27-18 |
| Test list | 2026.12-20 (approved by the owner) |
| Scope and place | Full list, local copy of the released code |
| Failed / errors / skipped / missing | 0 / 0 / 0 / 0 |
| Run | `b418a81d-1484-4777-b615-a27853770e45` |

## What was checked

| Check | Required | Passed | Failed | Errors |
|---|---|---|---|---|
| Problem recognized | 6,624 | 6,624 | 0 | 0 |
| Right calculator | 8,892 | 8,892 | 0 | 0 |
| Right page address | 8,892 | 8,892 | 0 | 0 |
| Right PatternIQ rule | 5,887 | 5,887 | 0 | 0 |
| Answer checked | 7,757 | 7,757 | 0 | 0 |
| Answer unchanged | 1,135 | 1,135 | 0 | 0 |
| Calculation steps | N/A | N/A | N/A | N/A |

"Answer checked" compares with an answer worked out apart from our calculators. "Answer unchanged" compares with our own earlier answer.

## How much is covered

- Calculators with answer-checked problems: **680 of 748**. With any test: 686 of 748.
- PatternIQ™ rules used by the tests: **408 of 1,257**.
- 4,765 of the 7,757 answer-checked problems belong to the eight largest calculators.

| Subject | Calculators | With checked answers | With any test | Checked problems | Unchanged problems | Not passed |
|---|---|---|---|---|---|---|
| Basic math | 86 | 81 | 83 | 226 | 171 | 0 |
| Statistics | 75 | 71 | 71 | 245 | 47 | 0 |
| Geometry | 67 | 55 | 55 | 726 | 41 | 0 |
| Finance | 62 | 58 | 59 | 197 | 41 | 0 |
| Pre-algebra | 55 | 47 | 47 | 980 | 163 | 0 |
| Discrete math | 49 | 47 | 47 | 170 | 77 | 0 |
| Algebra | 46 | 43 | 44 | 180 | 103 | 0 |
| Other | 46 | 41 | 42 | 1,028 | 64 | 0 |
| Word problems | 41 | 41 | 41 | 137 | 45 | 0 |
| Pre-calculus | 29 | 29 | 29 | 133 | 79 | 0 |
| Physics | 23 | 23 | 23 | 158 | 35 | 0 |
| Calculus | 21 | 17 | 17 | 59 | 45 | 0 |
| Conversions | 20 | 20 | 20 | 819 | 89 | 0 |
| Trigonometry | 20 | 18 | 18 | 2,307 | 39 | 0 |
| Economics | 17 | 17 | 17 | 77 | 7 | 0 |
| Chemistry | 16 | 16 | 16 | 81 | 46 | 0 |
| Accounting | 12 | 11 | 11 | 26 | 3 | 0 |
| Miscellaneous | 12 | 4 | 5 | 11 | 6 | 0 |
| Linear algebra | 10 | 10 | 10 | 48 | 7 | 0 |
| Gaming | 8 | 7 | 7 | 24 | 25 | 0 |
| Language | 8 | 1 | 1 | 34 | 0 | 0 |
| Set theory | 7 | 5 | 5 | 14 | 0 | 0 |
| Capital budgeting | 5 | 5 | 5 | 17 | 0 | 0 |
| Health | 5 | 5 | 5 | 23 | 1 | 0 |
| Engineering | 4 | 4 | 4 | 26 | 1 | 0 |
| Actuarial | 2 | 2 | 2 | 4 | 0 | 0 |
| Biology | 2 | 2 | 2 | 7 | 0 | 0 |

## Timing appendix

These times come from the correctness run. They are not benchmark results: see the [speed benchmark](benchmarks/latest.md).

Median 26,070 µs, 95th percentile 169,582 µs, 99th percentile 403,778 µs, 8,892 timed problems. Time from start to end of the calculator page's program, in microseconds. It includes loading shared code, and leaves out the search, the network and the comparison. It is not the time of the mathematics alone.

## Limits

- This is MathCelebrity's own automated testing. It is not a certification or an audit by another organization.
- The results cover the listed test problems only. They do not prove that every possible problem is answered correctly.
- "Answer checked" problems have an answer worked out by a separate program or by hand. "Unchanged" problems are compared only with our own earlier answer, so they catch changes but do not prove that the answer is right.
- The problems are not spread evenly: eight calculators have most of the answer-checked problems. The coverage table shows how many calculators have none.
- Calculation steps are not checked yet, because no calculator gives its steps as data.
- PHP warnings in the log are counted privately and do not fail a run.
- Tests run on a local copy of the released code, not on the public website.

[Data (JSON)](latest-results.json) · [Methodology](METHODOLOGY.md) · [History (CSV)](data/regression-history.csv)
