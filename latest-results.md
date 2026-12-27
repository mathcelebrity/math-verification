# Regression verification report

**✅ Passed** · 7,556 passed of 7,556 planned · finished 2026-12-27T07:20:31Z

| | |
|---|---|
| Release tested | site-2026-12-27-5 |
| Test list | 2026.12-7 (approved by the owner) |
| Scope and place | Full list, local copy of the released code |
| Failed / errors / skipped / missing | 0 / 0 / 0 / 0 |
| Run | `a118d8a2-d5b8-4717-b839-cc1801fe9726` |

## What was checked

| Check | Required | Passed | Failed | Errors |
|---|---|---|---|---|
| Problem recognized | 6,620 | 6,620 | 0 | 0 |
| Right calculator | 7,556 | 7,556 | 0 | 0 |
| Right page address | 7,556 | 7,556 | 0 | 0 |
| Right PatternIQ rule | 5,887 | 5,887 | 0 | 0 |
| Answer checked | 6,420 | 6,420 | 0 | 0 |
| Answer unchanged | 1,136 | 1,136 | 0 | 0 |
| Calculation steps | N/A | N/A | N/A | N/A |

"Answer checked" compares with an answer worked out apart from our calculators. "Answer unchanged" compares with our own earlier answer.

## How much is covered

- Calculators with answer-checked problems: **359 of 748**. With any test: 593 of 748.
- PatternIQ™ rules used by the tests: **409 of 1,257**.
- 4,757 of the 6,420 answer-checked problems belong to the eight largest calculators.

| Subject | Calculators | With checked answers | With any test | Checked problems | Unchanged problems | Not passed |
|---|---|---|---|---|---|---|
| Basic math | 86 | 18 | 70 | 29 | 171 | 0 |
| Statistics | 75 | 66 | 69 | 185 | 47 | 0 |
| Geometry | 67 | 53 | 54 | 651 | 41 | 0 |
| Finance | 62 | 55 | 58 | 188 | 41 | 0 |
| Pre-algebra | 55 | 18 | 42 | 893 | 163 | 0 |
| Discrete math | 49 | 11 | 39 | 42 | 77 | 0 |
| Algebra | 46 | 15 | 35 | 26 | 103 | 0 |
| Other | 46 | 8 | 28 | 913 | 64 | 0 |
| Word problems | 41 | 6 | 25 | 12 | 45 | 0 |
| Pre-calculus | 29 | 5 | 24 | 62 | 79 | 0 |
| Physics | 23 | 23 | 23 | 147 | 35 | 0 |
| Calculus | 21 | 2 | 16 | 2 | 45 | 0 |
| Conversions | 20 | 9 | 18 | 758 | 89 | 0 |
| Trigonometry | 20 | 5 | 16 | 2,254 | 39 | 0 |
| Economics | 17 | 16 | 16 | 72 | 7 | 0 |
| Chemistry | 16 | 15 | 16 | 74 | 46 | 0 |
| Accounting | 12 | 11 | 11 | 26 | 3 | 0 |
| Miscellaneous | 12 | 1 | 5 | 2 | 6 | 0 |
| Linear algebra | 10 | 2 | 5 | 4 | 7 | 0 |
| Gaming | 8 | 2 | 5 | 8 | 26 | 0 |
| Language | 8 | 0 | 0 | 0 | 0 | 0 |
| Set theory | 7 | 2 | 2 | 3 | 0 | 0 |
| Capital budgeting | 5 | 5 | 5 | 17 | 0 | 0 |
| Health | 5 | 5 | 5 | 23 | 1 | 0 |
| Engineering | 4 | 4 | 4 | 26 | 1 | 0 |
| Actuarial | 2 | 0 | 0 | 0 | 0 | 0 |
| Biology | 2 | 2 | 2 | 3 | 0 | 0 |

## Timing appendix

These times come from the correctness run. They are not benchmark results: see the [speed benchmark](benchmarks/latest.md).

Median 13,285 µs, 95th percentile 39,857 µs, 99th percentile 105,242 µs, 7,556 timed problems. Time from start to end of the calculator page's program, in microseconds. It includes loading shared code, and leaves out the search, the network and the comparison. It is not the time of the mathematics alone.

## Limits

- This is MathCelebrity's own automated testing. It is not a certification or an audit by another organization.
- The results cover the listed test problems only. They do not prove that every possible problem is answered correctly.
- "Answer checked" problems have an answer worked out by a separate program or by hand. "Unchanged" problems are compared only with our own earlier answer, so they catch changes but do not prove that the answer is right.
- The problems are not spread evenly: eight calculators have most of the answer-checked problems. The coverage table shows how many calculators have none.
- Calculation steps are not checked yet, because no calculator gives its steps as data.
- PHP warnings in the log are counted privately and do not fail a run.
- Tests run on a local copy of the released code, not on the public website.

[Data (JSON)](latest-results.json) · [Methodology](METHODOLOGY.md) · [History (CSV)](data/regression-history.csv)
