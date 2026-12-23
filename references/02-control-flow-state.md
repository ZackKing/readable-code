# Chapters 7–11 · Control Flow, State, and Decomposition

## Chapter 7 · Making Control Flow Easy to Read

The book suggests putting the value you're checking on the left and the more stable reference value on the right, as in `bytesReceived < bytesExpected`. Before swapping operands, consider how the comparison works, what the project typically does, and whether changing the evaluation order could affect behavior. When ordering branches, favor positive conditions, short branches, and the case readers care about most. Use context to break ties. If a file fails to open, for example, log the error and return early. A compact expression works well for a choice between two simple values. If each branch performs its own calculation, make both paths easy to follow.

If you can decide whether to run a loop before it starts, put the condition at the top. When rewriting a loop, check whether the first iteration must always run and where execution resumes after skipping an item. Handle invalid inputs and failures early so readers can follow the normal path straight through. If iterations are independent, skip ineligible items at the top of the loop and process the rest below. When adding an early exit, check that the code still releases any resources it acquired and runs all necessary cleanup.

After adding a check, reread the whole function from the top. Threads, exceptions, callbacks, and dynamic dispatch can take execution beyond the code in front of you. Make it easy to see what triggers each path, what calls what, and where execution can exit.

## Chapter 8 · Breaking Down Giant Expressions

Use an explaining variable to name a subexpression whose meaning is hard to spot, such as the username parsed from a line of input. Use a summary variable for a condition that's already clear but appears repeatedly or takes up a whole line, such as whether the current user owns the document. If a long statement looks up the same element repeatedly or repeats a literal, consider giving the value a name so the operation stands out. Before extracting a value, check how often the expression runs, when it runs, and what state it reads. Make sure the change preserves behavior.

For a complex condition, see if the opposite case is easier to describe. Consider two half-open intervals of the form `[start, end)`, each with `start < end`. They overlap unless one ends at or before the other starts. Handle empty intervals separately if they're allowed. To negate a compound condition using De Morgan's laws, negate each part and swap AND and OR. Choose the form that best matches the language of the domain and verify it with boundary cases.

Short-circuit evaluation works well for simple guards. If an expression looks up an object, assigns it to a variable, and tests it all at once, spell out the steps. Before chaining fallback values, decide what counts as missing. Should you keep zero and the empty string? If repeated operations differ only in the field they use, consider a local helper and weigh the cost of hiding how the operations run.

## Chapter 9 · Variables and Readability

Give readers less to track by limiting the number of variables, their scope, and how often you assign to them. You can usually inline a single-use temporary if it adds no explanation and saves no repetition. If you can act on a match immediately, do so and stop searching. For example, delete the target item as soon as you find it and exit the loop. If a flag serves only to end a loop, consider exiting directly. To exit several nested loops, try moving the search into a function that returns as soon as it finds a match. Keep variables that clarify a business concept or avoid repetition.

Define variables close to their first use. If several branches need to share a result, declare it in the nearest enclosing scope they share and ensure every path initializes it before use. Prefer local variables over fields or globals where possible. If state must persist across calls but only one piece of code needs it, keep it private to that code. Before narrowing the scope, check whether other branches or callers depend on the original state.

Aim to assign each variable only once. For example, fill in the first empty input field on the same iteration that finds it. When changes are necessary, keep writes in a few places and distinguish between reassigning a variable and mutating the object it references.

## Chapter 10 · Extracting Unrelated Subproblems

Write down the function's high-level goal. Look for subproblems whose inputs, outputs, and boundary cases you can describe independently. When finding the nearest location, for example, move the great-circle distance calculation into its own function. The main function can then focus on iterating over locations, comparing distances, and choosing the closest one. You can also test and improve the extracted function in isolation, as when adding support for nested objects and null values to an object formatter.

Check existing libraries and project utilities first. Put general-purpose code in an appropriate shared location. Helpers that encode project rules can be worth extracting too. For example, a function that builds a path from a merchant's name can start out in the merchant module. If callers repeatedly have to prepare inputs, reshape outputs, or work around surprising behavior in a low-level API, hide those details behind a simple interface. A function that reads a setting by name can handle parsing the underlying format internally. After extraction, make sure callers can still tell what errors, defaults, and other guarantees to expect.

Each extra function may give readers another call to follow. Extract a self-contained subproblem when a clear name can stand in for its details. If a single operation is spread across several functions that just forward calls, bring those steps back together. Revisit the split as you see how the code gets reused.

## Chapter 11 · One Task at a Time

When code switches back and forth between parsing data, applying rules, and updating state, list the individual tasks first. Group the steps for each task in one block or function. In the voting example, first map an upvote to 1, a downvote to −1, and no vote to 0. Then update the total by subtracting the old vote's value and adding the new one. Readers can verify the mapping and the update rule independently.

You can also divide the work by parts of the output. To format a location, read the raw fields, determine the first and second parts of the display text separately, then join them. The U.S. and other regions give different fields priority, so branch on the region first and choose among the candidates in the appropriate order. The book's formatting rules call for skipping empty strings. When choosing fallback rules, preserve the project's distinction between missing values and valid empty ones.

Order the blocks according to their dependencies. For download statistics, you might set defaults, check for missing fields, extract and convert the data, then update the counts. Keep checks and extraction together when they're closely related. If each field has a clear extraction rule, a separate helper for each field can also work. Aim for stages readers can verify independently while preserving the original checks, write order, and default behavior.
