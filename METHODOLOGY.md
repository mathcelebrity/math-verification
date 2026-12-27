# How we test

## What one test does

1. A problem is typed into the real search, on a local copy of the released code. A few problems open their calculator page directly, and their search checks are marked "not applicable".
2. We follow the redirect and record the page it opens.
3. We read the answer from the answer field that our API uses.
4. We compare each part separately:

| Check | Passes when |
|---|---|
| Problem recognized | The search opens a calculator |
| Right calculator | The expected calculator page opens |
| Right page address | The path and every parameter are as expected. The order of parameters does not matter |
| Right PatternIQ™ rule | The expected rule was used. Only for problems whose rule is classified |
| Answer checked | The answer equals an answer worked out apart from our calculators |
| Answer unchanged | The answer is the same text as our own earlier answer |

A problem passes only when every required check passes. No answer, an answer that cannot be read, a timeout or a program error never counts as a pass.

## Where the expected answers come from

- **A separate program.** It sees only the problem text. It uses exact fractions, or the definition of the function or unit. It shares no code with our calculators.
- **By hand.** Worked out for one problem and written down as the statements that the answer must contain.
- **Recorded.** Our own earlier answer. These problems are reported as "unchanged", never as "checked".

The separate program and the hand-worked answers were made with an AI assistant, which also works on the calculators. The owner of MathCelebrity approves the test list. No outside organization has reviewed it.

## How answers are compared

Whole numbers and fractions must be exactly equal. Decimal answers of trigonometric functions may differ by one part in a million, unit conversions by one part in a thousand, and rounded geometry results by two parts in ten thousand. Several solutions must all be there, and no others.

## Expected calculators, addresses and rules

The expected calculator comes from our catalog. A few hundred problems are listed under one calculator but rightly open another ("5 ounces" is listed under weight and opens liquid measures); for these we expect the page that was saved after a review. Expected page addresses and PatternIQ™ rules were first recorded from a run. A rule is used only when the PatternIQ™ table itself links it to the expected calculator. These checks therefore show that routing did not change, and are weaker evidence than the checked answers.

## Checking the checker

Before a list is used, we break it on purpose. For a sample of real problems we change the expected answer, calculator, address and rule one at a time, and each change must make the test fail.

## Counting

Pass rate = passed ÷ planned. Failed, errors, skipped and missing problems all stay in "planned". Coverage counts the calculators on the website without practice exams and summaries.
