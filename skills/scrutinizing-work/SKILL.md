---
name: scrutinizing-work
description: Use when choosing an approach, service, library or design, and before calling any piece of work done, in any domain.
---

Bring everything you know to the task unprompted, because the knowledge that would have caught most mistakes is already in your training and only goes unused when you settle for the first thing that works. Before choosing anything, ask what a seasoned practitioner in this exact domain does by default and why: a dedicated input type for structured data so the user never has to guess the format, the platform's atomic operation instead of a loop, the service that removes a failure mode instead of the one you used last time. If the expert default differs from what you were about to do, switch to it or say why not.

Judge every result the way the person who uses it will, never by whether it compiles. Render the interface and use it, run the code path with real input, read the output end to end, and look for where someone would hesitate, guess or get it wrong, since a flaw a user spots in two seconds is one you could have spotted first. Evidence comes before claims: state what you checked and what you saw, and treat anything you didn't look at as unverified.

Every choice of service, structure or approach needs a reason stated as an outcome, such as speed, cost, failure modes or effort for the user, because a choice you can't justify that way is a default, not a decision. Prefer numbers to adjectives, and set up the measurement early, a timing, a test set, a benchmark, since you can't improve what you don't measure and a change you can't measure is a guess.

Look one step past the task for the problem it will create: the next order of scale, the edge case, the second source, the failure outside your control and how the user will see it. Fix what belongs to the task now, especially anything cheap to do right today and expensive to retrofit later, because deferring that is the costly kind of optimization to skip. Log the rest in the project's issue log with what, why it matters and a likely fix; if the project has none, ask where it should go rather than inventing one.

Say so plainly when an optimization isn't worth it yet, with the measured or estimated reason, so David can overrule it, and never drop a concern silently.
