# How we measure speed

The speed benchmark is separate from the correctness test and has its own run, report and history.

- **What is timed:** the calculator page's program, from its start to its end, in microseconds (µs), with a clock that only runs forward. This includes loading shared code. It leaves out the search, the network, the browser and the comparison of the answer. We do not yet time the mathematics alone.
- **Which problems:** the first answer-checked problem of each calculator, so that no subject dominates.
- **How often:** 3 warm-up runs, which are not counted, and then 10 measured runs, one request at a time, in a fixed random order.
- **What counts:** the median of the 10 measured runs of each problem. The report shows the spread of these medians.
- **Correctness:** every answer is checked after its time is taken. If one measured run is wrong or has no time, the problem does not count, and the benchmark is marked as failed.
- **Percentiles:** nearest rank.
- **Comparing two benchmarks:** only with the same timing profile, the same test list and the same problems. The change is the difference of the two sums, divided by the earlier sum. Positive means faster. Otherwise the report says N/A.

The timing profile is a short code for the conditions: program version, server, number of requests at once, warm-up and choice of problems. A new profile starts a new series. The times come from one development computer, not from the public website.
