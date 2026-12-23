# Chapters 12–15 and Appendix · Expression, Testing, and Design

## Chapter 12 · Turning Thoughts into Code

- **State the rule before choosing a code structure.** In language a teammate can follow, explain the goal, the conditions that must hold, and when to stop. Identify the concepts and steps that need names. In the web authorization example, grant access if the requester is an administrator or owns the current document. Express both conditions positively so readers can check them against the rule. If the rule is vague, fill in the missing conditions or definitions first.
- **Match operations to the verbs in your explanation.** To cycle through tips on a page, hide the current tip, find the next one, and wrap around to the first at the end. Looking up the next tip in page order saves you from parsing IDs and calculating indices. When reusing an operation, check how it handles empty results and boundary cases.
- **Explain each subproblem in turn.** Suppose you need to align three tables of transactions sorted by time. The main loop gets matching rows, prints them, and moves on. When timestamps differ, the alignment function advances every iterator that trails the latest timestamp until the rows line up or any iterator runs out. Describing the task in plain language makes the stopping condition explicit and keeps transaction-specific fields in the main loop. The same technique helps with rubber duck debugging. Start by explaining what happened and what you expected.

## Chapter 13 · Writing Less Code

- **Check which features and how much precision you need.** Every feature takes time to test, document, and maintain. Account for its interactions with other features, too. If all your users are in or near Texas and you have just 30 local stores, you can compare distances to each store using an approximation the business accepts. Revisit the distance calculation if you expand to a larger region or need greater accuracy.
- **Choose the simplest implementation that fits the data.** In the book's example, a disk-backed object often reads the same key several times in a row. A single-entry cache handles most of those repeat reads. If reads frequently alternate among keys, measure the hit rate again before adopting a policy such as least recently used (LRU) eviction.
- **Reduce the amount of code you maintain.** Reuse existing tools, remove features once you confirm they have no callers or no remaining product use, and keep boundaries between subprojects clear. Before removing duplicates, check whether the result must preserve the order in which elements first appear. For a one-off tally from logs in a known format, combine existing tools to extract fields, filter, sort, and count. Recheck parsing assumptions and operating constraints if the format changes or the job needs to run continuously.

### Modern Practice · Make Changes Easy to Review

- **Read the diff for changes in behavior.** State in one sentence which inputs or circumstances lead to a different result. Update the implementation, affected callers, tests, and any necessary contract documentation together. Reviewers should be able to follow the call path and verify the rule and its boundaries.
- **Keep the diff focused.** Skip unrelated formatting, renaming, and refactoring. Include required migrations or updates to generated files in the same commit as the behavior change. Explain why they belong together so reviewers know which related changes to check.

## Chapter 14 · Testing and Readability

- **Show the behavior in the test body.** Move incidental setup and fixed field values into clearly named helpers so readers can see the inputs, the action, and the expected result. For example, sorting the scores 1, 2, −1, 3 in descending order and dropping negative scores should yield 3, 2, 1. If input or output formats are part of the contract, test them separately.
- **Make failures easy to pinpoint.** Write separate tests for sorting, negative score filtering, zero scores, duplicates, and empty input. Choose the simplest input that would expose each mistake. Generate large inputs programmatically. Name each test for what it exercises and under which conditions. A helper's name should also signal whether it makes assertions.
- **Give readers evidence when a test fails.** Prefer assertions that show the expected and actual values. Include the triggering input when it helps. If a test needs extensive global setup or many external components, check whether the interface is clear and the dependencies are necessary. Match the testing effort to the cost of a defect. Avoid adding hard-to-maintain tests or making production code harder to read just to raise coverage.

### Modern Practice · Derive Expected Results from the Contract

- **Use an independent basis for expected values.** Start with the requirements, the public interface contract, behavior existing callers rely on, or independently verified input and output pairs. Check which contracts the change affects and update them as needed. Work out simple examples by hand. Using the function under test or reproducing its logic to generate expectations can hide the same mistake in both places.
- **Choose counterexamples that catch specific mistakes.** Ask which input would make a plausible but incorrect implementation produce a different result. For example, given −1 and 0, a rule that drops only negative scores must keep 0. This case catches implementations that also discard zero.
- **Match verification to the risk of the change.** Focus on normal calls that exercise the change and on the boundaries it affects. When many external callers depend on the behavior, failure is costly, or persistent state is involved, prioritize compatibility checks and any failure or retry paths that could change the result.

## Chapter 15 · Designing and Implementing a “Minute/Hour Counter”

- **Check the contract from the caller's perspective.** The counter accepts nonnegative increments. Queries return rolling sums over the past 60 seconds and 3,600 seconds. Ask a teammate to describe the behavior from the API alone. This can reveal a misunderstanding such as interpreting the past minute as the current clock minute.
- **Verify bottlenecks one step at a time.** Recording a timestamp for every event makes the window logic easy to check. Scanning backward takes longer as the number of events in the window grows, and old events continue to occupy memory. Extract the repeated scans into a single operation that sums events since a cutoff. A two-stage queue transfers events to the second stage after one minute and evicts them after one hour. Reads and writes advance the queue and maintain both running totals. Reading the totals takes constant time, but clearing a backlog of expired events can slow down an individual read or write. Memory usage grows with the number of events in the past hour.
- **Choose bucket width based on the error budget.** Divide the minute into 60 one-second buckets and the hour into 60 one-minute buckets. Storage depends only on the number of buckets, regardless of traffic. The timing error at the window boundary is on the order of one bucket, about 1/60 of the window. Bursts of traffic can produce a larger relative error in the count. Use more buckets for finer granularity. If you need event-level accuracy, make sure the timestamps have sufficient resolution.
- **Separate responsibilities.** A bounded queue shifts entries and maintains the running sum. A bucketed counter advances its buckets to a supplied time. The outer layer reads the clock and exposes minute and hour queries. Supply explicit times in tests to cover the exact instant of expiration, transitions between buckets, and long periods without events. Compare query cost, memory use, accuracy, and interface complexity. Each query must advance the buckets to the current time. The number of buckets bounds the work required for any single advance.

## Appendix · Further Reading

- **Software construction and local refactoring.** The book recommends *Code Complete*, *Refactoring*, *The Practice of Programming*, *The Pragmatic Programmer*, and *Clean Code*.
- **Design and specialized topics.** Its reading list on design, programming problems, and web performance also includes *Design Patterns*, *Programming Pearls*, *High Performance Web Sites*, and *Joel on Software*.
- **Earlier works.** Explore early approaches to code quality and expression in *Writing Solid Code*, *Smalltalk Best Practice Patterns*, *The Elements of Programming Style*, and *Literate Programming*.
