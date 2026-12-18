# What to test, and how

A test is code to maintain. Writing it costs almost nothing; keeping it, reading it and fixing it do. It is worth the chance that it catches a real regression, times what that regression would cost, minus its upkeep. The question is never "how many tests?" but **"can this test fail for a reason that matters?"**

What a project declares in the "Tests" section of `WORKFLOW.md` — tools, simulated boundaries, critical areas, time budget — completes these rules.

## The cases come from the ticket

**Never from the code.** A test written from the code freezes what it does, bugs included. The cases are the acceptance criteria, business rules and edge cases of the ticket, which the user approved.

A case that the ticket does not mention is an **added case**. It is justified only by a regression that matters, named in one sentence, and it is always reported apart. A gap in a business rule is not an added case: it is a question about the ticket.

## What deserves a test

Where an error costs a lot:

- a business rule with branches, a calculation, parsing, a state machine;
- rights and security: who gets in, who is refused what;
- what could lose or corrupt data;
- a fixed bug: **one** test, the scenario that reproduces it, not its variants.

No test for:

- wiring and configuration: routes, providers, build, framework options;
- a pass-through to a library, an accessor, a function without a branch;
- layout, styles, labels;
- what the types, the linter or a library already guarantee;
- what is temporary or serves only developers, unless it can weaken the built application.

This code is written without a test. The types, the build and the observation in the real application verify it.

## At which level

**Through the public interface, as its user would**: the screen for a front end, the endpoint for an API, the exported function for a library. One test of a screen is worth more than ten tests of its hooks.

Go down to a function alone only when it carries many combinations — a calculation, a parser, a rights rule. The level above then keeps one case that passes and one that fails: it does not replay the combinations.

## Simulate at the boundaries only

Network, clock, randomness, browser, external services. **Never a module of the project**: no mock of one's own code, no check on the order of internal calls, no look at a private state. A test that breaks on a refactor without any behavior changing is rewritten or deleted.

**A simulation is as strict as the real thing.** It refuses what the real one would refuse and answers in its real format, errors included. One that accepts everything lets bugs through while the suite stays green.

## Few tests, wide reach

- **Variants that go through the same rule are one case**: keep the most telling one. Three ways for a server to be down are one test if the code treats them alike.
- **Many possible inputs call for a property**, not for a list of examples: the lines add up to the total, what is written reads back the same. Use the property-based testing tool the project declares; without one, suggest it rather than adding a dependency.

## Prune at each refactor step

Reread the tests of the cycle with those that already cover the area. Merge those that fail for the same reasons, and delete the ones that only served to move forward and that a wider one now covers. A test that duplicates another outside the ticket's scope is reported, not deleted.

## Judge a test by breaking the code

Coverage is not a goal. When in doubt, break the rule the test protects: it must fail.

On the critical areas, the mutation testing tool that the project declares does it systematically. **A surviving mutation is a question, not a test to write**: it calls for one only if it breaks a case of the ticket or something listed above as deserving a test.

## Stay within the budget

The suite run at each cycle takes seconds, not minutes. Beyond the budget the project declares, prune, parallelize or move the heavy tests to a later tier, and report it.
