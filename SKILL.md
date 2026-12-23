---
name: readable-code
description: Apply readability principles from The Art of Readable Code when writing, editing, refactoring, or reviewing code, including scripts, tests, and code examples. Use them only for choices that both project conventions and explicit user instructions leave open.
---

# Writing Readable Code

## When to use this skill

Follow the project's conventions and the user's explicit instructions first. The project's language version, dependencies, and configuration determine which syntax, libraries, and tools you can use. When several approaches are valid and neither the project nor the user specifies one, use the principles below to choose the easiest one to understand.

Chapter 1 measures readability by how long it takes the next maintainer to understand the code. Can they predict the result from the call site, spot an error-prone boundary, and tell who a change would affect? When comparing approaches, consider how much state readers must track, how many functions they must open, and which assumptions they must remember. An extra line is usually worth it if it makes any of those details clear.

## Keep it simple and avoid overengineering

- Follow KISS and YAGNI. Choose the simplest implementation that meets the requirements.
- Before making changes, look for existing solutions in this project and related projects. Reuse established patterns where possible.
- Stay within the agreed scope. Avoid adding complexity for hypothetical future needs or extreme cases.
- Add database tables, triggers, versioning schemes, distributed locks, or similar mechanisms only when explicitly requested.
- If you spot a risk, briefly explain its impact and the available options. Only change the architecture if the user explicitly requests it.
- When several solutions meet the requirements, favor the one that takes less code and is easy to understand and maintain.
- Keep necessary safety checks and tests.

## Applying the principles in practice

- **Make behavior changes easy to review.** Read through the diff and check that a reviewer can tell which inputs now produce different results. If a task now counts as ready at the exact moment it is due, include a test for that boundary alongside the implementation. Update any interfaces, callers, or documentation that depend on it. Save unrelated renaming, extraction, and reordering for when they are needed.
- **Derive expected results independently.** Start with a requirement, an interface contract, or a verified example of how a caller uses the code. Pick an input for which two plausible implementations give different answers. For a regression, use that input to verify that the test fails before the fix and passes afterward. Scale the verification effort to the consequences of getting it wrong.
- **Keep comments brief, specific, and necessary.** Omit comments where names and structure already convey the intent. If readers could miss a constraint, rationale, or side effect, explain it in one sentence next to the relevant code. Remove line-by-line paraphrases, stale notes, and duplicate explanations.

## Making decisions in the code at hand

### Interfaces, naming, and layout · Chapters 2–4

- **Read names at the call site.** Hide the implementation for a moment. Can you predict the behavior from the name alone? If “get report” makes a remote request or recomputes the entire report, choose a verb that suggests the cost. If “filter users” leaves readers guessing whether it keeps or removes matches, spell out the action and its target.
- **Name the detail readers are most likely to guess wrong.** Callers may need to know the unit of a size limit, whether a range includes its upper bound, or whether data has already been processed. Pick the detail that matters most. Phrase boolean names as positive statements to avoid double negatives.
- **Make similar code look similar.** Order two sets of checks or two test cases the same way so readers can compare them item by item. Use blank lines to separate stages. A local variable used for a few lines can have a short name. A variable that spans nested loops or several screens deserves a specific one.

### Questions comments should answer · Chapters 5–6

- Suppose the code copies a buffer before sending it. Readers can see the copy. A comment like “The caller reuses this buffer before the send completes” explains why the copy has to stay.
- If an interface is ambiguous, clarify the detail that affects callers. For example, does a text truncation function measure length in bytes or characters?

### Control flow, expressions, and state · Chapters 7–9

- **Make the code easy to follow from top to bottom.** Handle exceptional cases that can end the operation separately so the normal path reads straight through. Before adding an early exit, check what happens to cleanup, state updates, and the remaining steps in the loop. Keep a compact conditional expression when it clearly selects between two simple values.
- **Name the concept.** When a permission check appears in several places, identify the business rule it represents. Give the variable or function a name that explains why the branch runs. Try expressing a long boolean condition in terms of its opposite, then check equivalence with boundary inputs. When splitting a short-circuit expression with side effects, preserve the number and order of calls.
- **Keep variable lifetimes short and clear.** Define each variable near its first use and assign it once when possible. If a temporary merely passes a result to the next line, try using the result directly. If a flag only tells an outer loop that the search succeeded, try returning the result. Keep variables that explain a business concept, save an expensive calculation, or capture a value at a particular point in time.

### Decomposition, expression, and trade-offs · Chapters 10–13

- Describe the function in one plain sentence. In “find the nearest store,” calculating geographic distance is a separate problem. Move it into a function with clear inputs and outputs so the main logic can focus on comparing distances. If readers have to jump between tiny functions to understand a simple action, bring the steps back together.
- Before separating responsibilities, list the tasks currently mixed together. To update a vote tally, first convert the old and new votes to scores, then calculate the difference. Both steps can stay in one function. Before moving statements, check which steps depend on earlier values or side effects.
- When a condition is hard to write, say the rule and its exceptions out loud. Map the actors and actions in that sentence to the code. If a boundary is hard to describe, the requirement may be ambiguous. Check existing project utilities and the standard library first. Verify how they handle empty input and failures, and check their performance. If a smaller scope would solve the problem, explain why. Deliver the agreed scope unless the user changes it.

### Tests and evolving designs · Chapters 14–15

- Make the scenario, inputs, and expected result visible in the test body. Put incidental setup in helpers and keep key arguments at the call site. Three distinct items may be enough to test sorting. For a capacity test, generate a suitably large input. Failure messages should identify the scenario and show the expected and actual values.
- Justify a more complex design with costs you can measure or calculate. The book's counter starts by storing and scanning individual events, then maintains rolling totals incrementally, and finally groups events into time buckets. Buckets make it easier to bound memory use at the cost of precision near window boundaries. Before choosing a data structure, clarify whether “the last hour” means a rolling 60-minute window or a clock hour.
- In a review, show a specific misunderstanding another reader could reproduce. For example, “This parameter suggests that item 10 is included, but the implementation stops just before it.” Suggest the smallest change that clears up the ambiguity. Match the testing effort to the consequences of that mistake.

## Worked example

The contract is to return the first task in input order that is due and has not been canceled. A task due exactly now is ready. Choose a name that tells callers which order defines “first,” and make it clear when the search stops. Derive the expected results directly from the contract. Assume the current time is 10.

| Input | Expected result | Mistake this catches |
| --- | --- | --- |
| A is due at 9 and B at 8. Neither is canceled. | A | Choosing the earliest due time would return B. |
| A is due at 9 but canceled. B is due at 10 and still active. | B | Ignoring cancellation would return A. A strict less-than check would miss B. |
| A is due at 11 and still active. | No match | Returning a task before it is due. |

## Chapter guides

Open the guide that addresses the question at hand.

| Question | Guide |
| --- | --- |
| How do I assess readability, spot misleading names, and convey intent through layout and comments? | [Chapters 1–6 · Naming, Layout, and Comments](references/01-naming-layout-comments.md) |
| How do I simplify branches, track state, break up long expressions, and separate tasks? | [Chapters 7–11 · Control Flow, State, and Decomposition](references/02-control-flow-state.md) |
| How do I clarify requirements, write less code, make tests readable, and decide when a more complex design is justified? | [Chapters 12–15 and Appendix · Expression, Testing, and Design](references/03-expression-testing-design.md) |

These guides draw on *The Art of Readable Code* by Dustin Boswell and Trevor Foucher.
