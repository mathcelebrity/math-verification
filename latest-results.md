# Regression verification report

**✅ Passed** · 8,358 passed of 8,358 planned · finished 2026-12-27T17:07:28Z

| | |
|---|---|
| Release tested | site-2026-12-27-11 |
| Test list | 2026.12-12 (approved by the owner) |
| Scope and place | Full list, local copy of the released code |
| Failed / errors / skipped / missing | 0 / 0 / 0 / 0 |
| Run | `41c5d35b-86e8-4ccd-83a9-344cdc41650f` |

## What was checked

| Check | Required | Passed | Failed | Errors |
|---|---|---|---|---|
| Problem recognized | 6,620 | 6,620 | 0 | 0 |
| Right calculator | 8,358 | 8,358 | 0 | 0 |
| Right page address | 8,358 | 8,358 | 0 | 0 |
| Right PatternIQ rule | 5,887 | 5,887 | 0 | 0 |
| Answer checked | 7,222 | 7,222 | 0 | 0 |
| Answer unchanged | 1,136 | 1,136 | 0 | 0 |
| Calculation steps | N/A | N/A | N/A | N/A |

"Answer checked" compares with an answer worked out apart from our calculators. "Answer unchanged" compares with our own earlier answer.

## How much is covered

- Calculators with answer-checked problems: **599 of 748**. With any test: 647 of 748.
- PatternIQ™ rules used by the tests: **409 of 1,257**.
- 4,763 of the 7,222 answer-checked problems belong to the eight largest calculators.

| Subject | Calculators | With checked answers | With any test | Checked problems | Unchanged problems | Not passed |
|---|---|---|---|---|---|---|
| Basic math | 86 | 64 | 79 | 131 | 171 | 0 |
| Statistics | 75 | 69 | 70 | 204 | 47 | 0 |
| Geometry | 67 | 53 | 54 | 721 | 41 | 0 |
| Finance | 62 | 57 | 58 | 192 | 41 | 0 |
| Pre-algebra | 55 | 45 | 45 | 960 | 163 | 0 |
| Discrete math | 49 | 39 | 42 | 121 | 77 | 0 |
| Algebra | 46 | 34 | 40 | 114 | 103 | 0 |
| Other | 46 | 29 | 35 | 975 | 64 | 0 |
| Word problems | 41 | 37 | 38 | 115 | 45 | 0 |
| Pre-calculus | 29 | 22 | 26 | 107 | 79 | 0 |
| Physics | 23 | 23 | 23 | 158 | 35 | 0 |
| Calculus | 21 | 14 | 16 | 26 | 45 | 0 |
| Conversions | 20 | 17 | 19 | 795 | 89 | 0 |
| Trigonometry | 20 | 17 | 18 | 2,301 | 39 | 0 |
| Economics | 17 | 16 | 16 | 74 | 7 | 0 |
| Chemistry | 16 | 15 | 16 | 74 | 46 | 0 |
| Accounting | 12 | 11 | 11 | 26 | 3 | 0 |
| Miscellaneous | 12 | 2 | 5 | 4 | 6 | 0 |
| Linear algebra | 10 | 7 | 8 | 22 | 7 | 0 |
| Gaming | 8 | 6 | 6 | 22 | 26 | 0 |
| Language | 8 | 1 | 1 | 3 | 0 | 0 |
| Set theory | 7 | 4 | 4 | 6 | 0 | 0 |
| Capital budgeting | 5 | 5 | 5 | 17 | 0 | 0 |
| Health | 5 | 5 | 5 | 23 | 1 | 0 |
| Engineering | 4 | 4 | 4 | 26 | 1 | 0 |
| Actuarial | 2 | 1 | 1 | 2 | 0 | 0 |
| Biology | 2 | 2 | 2 | 3 | 0 | 0 |

## Timing appendix

These times come from the correctness run. They are not benchmark results: see the [speed benchmark](benchmarks/latest.md).

Median 16,124 µs, 95th percentile 63,933 µs, 99th percentile 138,303 µs, 8,358 timed problems. Time from start to end of the calculator page's program, in microseconds. It includes loading shared code, and leaves out the search, the network and the comparison. It is not the time of the mathematics alone.

## Limits

- This is MathCelebrity's own automated testing. It is not a certification or an audit by another organization.
- The results cover the listed test problems only. They do not prove that every possible problem is answered correctly.
- "Answer checked" problems have an answer worked out by a separate program or by hand. "Unchanged" problems are compared only with our own earlier answer, so they catch changes but do not prove that the answer is right.
- The problems are not spread evenly: eight calculators have most of the answer-checked problems. The coverage table shows how many calculators have none.
- Calculation steps are not checked yet, because no calculator gives its steps as data.
- PHP warnings in the log are counted privately and do not fail a run.
- Tests run on a local copy of the released code, not on the public website.

[Data (JSON)](latest-results.json) · [Methodology](METHODOLOGY.md) · [History (CSV)](data/regression-history.csv)
