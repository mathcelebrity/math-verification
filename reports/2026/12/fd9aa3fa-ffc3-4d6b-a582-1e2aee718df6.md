# Regression verification report

**⚠️ Incomplete** · 7,231 passed of 8,892 planned · finished 2026-12-28T00:04:46Z

| | |
|---|---|
| Release tested | site-2026-12-27-18 |
| Test list | 2026.12-19 (approved by the owner) |
| Scope and place | Full list, local copy of the released code |
| Failed / errors / skipped / missing | 6 / 0 / 0 / 1655 |
| Run | `fd9aa3fa-ffc3-4d6b-a582-1e2aee718df6` |

## What was checked

| Check | Required | Passed | Failed | Errors |
|---|---|---|---|---|
| Problem recognized | 6,290 | 6,290 | 0 | 0 |
| Right calculator | 7,237 | 7,237 | 0 | 0 |
| Right page address | 7,237 | 7,231 | 6 | 0 |
| Right PatternIQ rule | 5,563 | 5,563 | 0 | 0 |
| Answer checked | 6,375 | 6,375 | 0 | 0 |
| Answer unchanged | 862 | 862 | 0 | 0 |
| Calculation steps | N/A | N/A | N/A | N/A |

"Answer checked" compares with an answer worked out apart from our calculators. "Answer unchanged" compares with our own earlier answer.

## How much is covered

- Calculators with answer-checked problems: **470 of 748**. With any test: 588 of 748.
- PatternIQ™ rules used by the tests: **344 of 1,257**.
- 4,716 of the 6,375 answer-checked problems belong to the eight largest calculators.

| Subject | Calculators | With checked answers | With any test | Checked problems | Unchanged problems | Not passed |
|---|---|---|---|---|---|---|
| Basic math | 86 | 44 | 73 | 98 | 148 | 0 |
| Statistics | 75 | 49 | 54 | 112 | 35 | 0 |
| Geometry | 67 | 44 | 50 | 602 | 35 | 0 |
| Finance | 62 | 47 | 49 | 117 | 31 | 0 |
| Pre-algebra | 55 | 34 | 42 | 876 | 121 | 0 |
| Discrete math | 49 | 30 | 41 | 85 | 64 | 0 |
| Algebra | 46 | 32 | 41 | 73 | 71 | 3 |
| Other | 46 | 25 | 33 | 948 | 41 | 0 |
| Word problems | 41 | 28 | 32 | 67 | 32 | 3 |
| Pre-calculus | 29 | 16 | 24 | 79 | 60 | 0 |
| Physics | 23 | 22 | 22 | 81 | 27 | 0 |
| Calculus | 21 | 7 | 16 | 15 | 35 | 0 |
| Conversions | 20 | 15 | 17 | 773 | 65 | 0 |
| Trigonometry | 20 | 9 | 17 | 2,272 | 26 | 0 |
| Economics | 17 | 15 | 15 | 39 | 5 | 0 |
| Chemistry | 16 | 14 | 16 | 41 | 36 | 0 |
| Accounting | 12 | 9 | 9 | 16 | 2 | 0 |
| Miscellaneous | 12 | 2 | 4 | 2 | 5 | 0 |
| Linear algebra | 10 | 6 | 8 | 17 | 6 | 0 |
| Gaming | 8 | 4 | 6 | 11 | 16 | 0 |
| Language | 8 | 1 | 1 | 9 | 0 | 0 |
| Set theory | 7 | 4 | 4 | 7 | 0 | 0 |
| Capital budgeting | 5 | 3 | 3 | 7 | 0 | 0 |
| Health | 5 | 5 | 5 | 12 | 0 | 0 |
| Engineering | 4 | 3 | 4 | 12 | 1 | 0 |
| Actuarial | 2 | 2 | 2 | 4 | 0 | 0 |
| Biology | 2 | 0 | 0 | 0 | 0 | 0 |

## Timing appendix

These times come from the correctness run. They are not benchmark results: see the [speed benchmark](../../../benchmarks/latest.md).

Median 31,551 µs, 95th percentile 127,380 µs, 99th percentile 357,530 µs, 7,231 timed problems. Time from start to end of the calculator page's program, in microseconds. It includes loading shared code, and leaves out the search, the network and the comparison. It is not the time of the mathematics alone.

## Limits

- This is MathCelebrity's own automated testing. It is not a certification or an audit by another organization.
- The results cover the listed test problems only. They do not prove that every possible problem is answered correctly.
- "Answer checked" problems have an answer worked out by a separate program or by hand. "Unchanged" problems are compared only with our own earlier answer, so they catch changes but do not prove that the answer is right.
- The problems are not spread evenly: eight calculators have most of the answer-checked problems. The coverage table shows how many calculators have none.
- Calculation steps are not checked yet, because no calculator gives its steps as data.
- PHP warnings in the log are counted privately and do not fail a run.
- Tests run on a local copy of the released code, not on the public website.

[Data (JSON)](fd9aa3fa-ffc3-4d6b-a582-1e2aee718df6.json) · [Methodology](../../../METHODOLOGY.md) · [History (CSV)](../../../data/regression-history.csv)
