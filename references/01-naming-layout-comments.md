# Chapters 1–6 · Naming, Layout, and Comments

Use these principles for details that the user's instructions and project conventions leave open. Let the project guide your choice of language and implementation.

## Chapter 1 · Code Should Be Easy to Understand

- Compare alternatives from the next maintainer's perspective. Can they trace a given input through the code, predict the result, explain what happens at the boundaries, and identify which callers a change would affect? If they have to jump between several definitions to answer a question, start there.
- Make conditions, changes to data, and error paths easy to see. A few extra lines can be worthwhile if they reduce the number of steps readers must work through in their heads. A single expression that counts requests, handles an empty sample, and calculates the success rate makes readers reason about all three at once. Count the requests first, handle the empty sample separately, then calculate the success rate. Readers can verify each step as they go.
- Readability can improve alongside performance, architecture, and testability. Keep necessary optimizations. Next to each optimization, state which results must remain equivalent, what performance target it must meet, or which inputs it supports. Leave straightforward code alone. Focus on the places where readers have to stop and think.

## Chapter 2 · Packing Information into Names

- Use precise verbs and domain nouns to describe what the code does. A name can tell callers whether a report comes from a cache or requires a remote fetch, helping them anticipate the cost. When adding up overdue amounts, name the total accordingly so readers can check what each step adds. Extra logging and a local database are independent options. Give each its own name so callers can choose them separately.
- Include units, formats, or processing status when a wrong guess could affect a call or a decision. For example, a delay might be measured in milliseconds, or a path might already be normalized.
- Match the length of a name to its scope. A temporary used to swap two values or an index in a short loop can have a short name. In nested loops, make row and column indices easy to tell apart. Use more specific domain terms in larger scopes. Drop unnecessary words, limit abbreviations to those a new teammate would understand, and follow the team's naming conventions.

## Chapter 3 · Names That Can’t Be Misconstrued

- Try each candidate name at the call site and ask how a newcomer might interpret it. Does “filter sessions” return matching sessions or remove expired ones from the original list? Check what the name implies about the action, what it acts on, and the result. If one configuration inherits from another, make it clear that the caller must supply the identifier of the source configuration.
- Make ranges and limits clear at the call site. Use “first” and “last” when both endpoints are included. For a half-open range, make it clear that the start is included and the end is excluded. If readers could still misinterpret a boundary, add a short contract or an example at the endpoint. Specify whether a length counts bytes, characters, or items.
- Give booleans names that read as positive statements when true, such as “can retry.” Respect callers' expectations about the cost of a read. If computing a percentile requires scanning the entire dataset, choose a name that signals the work involved.

## Chapter 4 · Aesthetics

- The book's formatting examples illustrate the benefits of a consistent layout. Follow the user's explicit instructions and the project's formatting rules, automated checks, and established style.
- Lay out similar calls consistently so readers can compare inputs. When the order is flexible, follow the processing sequence or an order familiar to people in the domain. Group related declarations and use blank lines to separate stages such as validation, calculation, and writing results. In tests with repetitive setup, use helpers to bring inputs and expected results into focus.
- Align fields by hand when readers need to compare them side by side. If changing one value would cause whitespace changes across many lines, use the usual formatting so reviewers can spot the meaningful change. Consider separating responsibilities if the structure itself is hard to follow.

## Chapter 5 · Knowing What to Comment

- Use comments for information readers need but cannot quickly infer from the code. Fix unclear names first. Delete comments that restate individual statements or repeat an existing contract. For a complex process, one sentence can summarize its purpose or point readers to the entry point.
- Record facts that affect callers or future changes, such as design trade-offs, the reasons behind constants, known limitations, and unexpected side effects. Mark specific follow-up tasks using the team's conventions. When behavior changes, check the related comments and remove outdated explanations.

## Chapter 6 · Making Comments Precise and Compact

- Make it clear what each comment refers to. Use familiar team terminology to explain intent, units, or boundaries, and cut filler. When readers might confuse the roles of several arguments, make each role clear at the call site. Add a short comment if any ambiguity remains.
- If several interpretations are plausible, choose an input and output that distinguish them. For example, show that splitting `Ada,Grace,` on commas should yield three entries, with an empty string in the third position. One sentence can explain why a decision matters. “Reuse the original ID when retrying after a timeout because the server deduplicates requests by ID.”
