# Regression verification report

**✅ Passed** · 8,119 passed of 8,119 planned · finished 2026-12-27T16:11:29Z

| | |
|---|---|
| Release tested | site-2026-12-27-10 |
| Test list | 2026.12-9 (approved by the owner) |
| Scope and place | Full list, local copy of the released code |
| Failed / errors / skipped / missing | 0 / 0 / 0 / 0 |
| Run | `2256674f-2ccf-4e51-9ba0-a2b49c5e2aae` |

## What was checked

| Check | Required | Passed | Failed | Errors |
|---|---|---|---|---|
| Problem recognized | 6,620 | 6,620 | 0 | 0 |
| Right calculator | 8,119 | 8,119 | 0 | 0 |
| Right page address | 8,119 | 8,119 | 0 | 0 |
| Right PatternIQ rule | 5,887 | 5,887 | 0 | 0 |
| Answer checked | 6,983 | 6,983 | 0 | 0 |
| Answer unchanged | 1,136 | 1,136 | 0 | 0 |
| Calculation steps | N/A | N/A | N/A | N/A |

"Answer checked" compares with an answer worked out apart from our calculators. "Answer unchanged" compares with our own earlier answer.

## How much is covered

- Calculators with answer-checked problems: **511 of 748**. With any test: 624 of 748.
- PatternIQ™ rules used by the tests: **409 of 1,257**.
- 4,763 of the 6,983 answer-checked problems belong to the eight largest calculators.

| Subject | Calculators | With checked answers | With any test | Checked problems | Unchanged problems | Not passed |
|---|---|---|---|---|---|---|
| Basic math | 86 | 49 | 77 | 102 | 171 | 0 |
| Statistics | 75 | 67 | 69 | 200 | 47 | 0 |
| Geometry | 67 | 53 | 54 | 721 | 41 | 0 |
| Finance | 62 | 57 | 58 | 192 | 41 | 0 |
| Pre-algebra | 55 | 29 | 43 | 920 | 163 | 0 |
| Discrete math | 49 | 34 | 41 | 107 | 77 | 0 |
| Algebra | 46 | 22 | 38 | 67 | 103 | 0 |
| Other | 46 | 21 | 30 | 953 | 64 | 0 |
| Word problems | 41 | 34 | 35 | 102 | 45 | 0 |
| Pre-calculus | 29 | 14 | 26 | 86 | 79 | 0 |
| Physics | 23 | 23 | 23 | 158 | 35 | 0 |
| Calculus | 21 | 10 | 16 | 17 | 45 | 0 |
| Conversions | 20 | 16 | 19 | 793 | 89 | 0 |
| Trigonometry | 20 | 12 | 17 | 2,291 | 39 | 0 |
| Economics | 17 | 16 | 16 | 74 | 7 | 0 |
| Chemistry | 16 | 15 | 16 | 74 | 46 | 0 |
| Accounting | 12 | 11 | 11 | 26 | 3 | 0 |
| Miscellaneous | 12 | 2 | 5 | 4 | 6 | 0 |
| Linear algebra | 10 | 4 | 6 | 12 | 7 | 0 |
| Gaming | 8 | 3 | 5 | 10 | 26 | 0 |
| Language | 8 | 0 | 0 | 0 | 0 | 0 |
| Set theory | 7 | 2 | 2 | 3 | 0 | 0 |
| Capital budgeting | 5 | 5 | 5 | 17 | 0 | 0 |
| Health | 5 | 5 | 5 | 23 | 1 | 0 |
| Engineering | 4 | 4 | 4 | 26 | 1 | 0 |
| Actuarial | 2 | 1 | 1 | 2 | 0 | 0 |
| Biology | 2 | 2 | 2 | 3 | 0 | 0 |

## Timing appendix

These times come from the correctness run. They are not benchmark results: see the [speed benchmark](benchmarks/latest.md).

Median 16,687 µs, 95th percentile 57,784 µs, 99th percentile 129,754 µs, 8,119 timed problems. Time from start to end of the calculator page's program, in microseconds. It includes loading shared code, and leaves out the search, the network and the comparison. It is not the time of the mathematics alone.

## Limits

- This is MathCelebrity's own automated testing. It is not a certification or an audit by another organization.
- The results cover the listed test problems only. They do not prove that every possible problem is answered correctly.
- "Answer checked" problems have an answer worked out by a separate program or by hand. "Unchanged" problems are compared only with our own earlier answer, so they catch changes but do not prove that the answer is right.
- The problems are not spread evenly: eight calculators have most of the answer-checked problems. The coverage table shows how many calculators have none.
- Calculation steps are not checked yet, because no calculator gives its steps as data.
- PHP warnings in the log are counted privately and do not fail a run.
- Tests run on a local copy of the released code, not on the public website.

[Data (JSON)](latest-results.json) · [Methodology](METHODOLOGY.md) · [History (CSV)](data/regression-history.csv)
