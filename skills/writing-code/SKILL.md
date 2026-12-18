---
name: writing-code
description: Use when writing, reviewing or modifying code in any language.
---

I prefer simple, self-documenting code. Write as little as necessary to solve the problem well. Judge simplicity by how little someone needs to understand to confidently change the code.

## Before writing

Understand the problem, the existing implementation and the conventions of the codebase.

Look for opportunities to remove complexity before introducing more. Sometimes deleting code solves the problem entirely.

Check what the existing codebase, framework, platform and established libraries already provide. Consult current documentation for the versions in use. Take advantage of advances in the ecosystem that make older approaches unnecessary.

Avoid reinventing mature solutions. Every dependency should eliminate enough work or risk to justify maintaining it.

## Readability

Code should read naturally from top to bottom. Keep the main path obvious, handle exceptional cases early and keep nesting shallow.

Use descriptive names that express intent and reflect the vocabulary of the domain. Use one consistent term for each concept.

Minimize the number of layers a reader must navigate and the amount of state they must remember. Someone unfamiliar with the code should be able to determine where a value originates and what can change it within seconds.

Prefer local state, explicit dependencies and derived values. Avoid synchronizing information that can be calculated from an existing source of truth.

I want comment-free code by default. Before adding a comment, improve the names or simplify the logic. Leave a brief comment only when the code cannot express a constraint or decision that a future reader needs to know. Never narrate the code. Treat 15% of nonblank lines as an upper limit for comments and aim for zero.

## Structure

Keep things that change together close together. Organize code around the domain and its features. Give each responsibility a clear owner.

Write inline by default. Extract a function when it captures a meaningful concept, isolates complexity or represents genuinely reusable behaviour. Avoid wrappers that merely forward calls.

Create files for things someone would reasonably look for independently. Avoid vague dumping grounds like utils, helpers and common.

Share knowledge that must remain consistent. Allow coincidental similarities to evolve independently. Introduce abstractions when the underlying relationship is understood.

Build for demonstrated requirements. Avoid speculative configurations, extension points, generic interfaces and unnecessary layers.

## Correctness

Make invalid states difficult or impossible to represent. Validate untrusted input at the boundary and let the rest of the system rely on those guarantees.

When a mistake recurs or carries significant consequences, identify the cheapest reliable way to prevent it structurally. Consider types, schemas, compiler settings, lint rules, constraints and automated tests.

Once a rule is reliably enforced by the system, remove redundant instructions asking people to remember it.

Handle errors deliberately. Preserve useful context, expose failures and distinguish recoverable conditions from genuine faults.

## Efficiency and resilience

Design systems that remain healthy without constant supervision. Prefer mechanisms that naturally settle into a stable state over those requiring periodic intervention.

Understand the scale and characteristics of the data before choosing an approach. Use appropriate algorithms, native operations and bulk processing. Perform computation close to the data where practical.

Assume operations can fail midway, run concurrently or execute more than once. Make retries safe, preserve completed work and avoid exposing partially updated state.

Protect existing data. Establish that its replacement is complete and correct before removing it.

Measure performance where it matters. Optimize demonstrated bottlenecks.

## Verification

Run what you build. Verify observable behaviour against the original requirement using realistic inputs, relevant edge cases and failure scenarios.

For resumable operations, interrupt execution, resume it and run it again. Verify both the result and the absence of unintended side effects.

Before finishing, read the entire change as someone encountering it for the first time. Remove unnecessary code, dependencies, abstractions and indirection. Simplify anything that takes longer to explain than to rewrite clearly.

Leave the codebase easier to understand and change than you found it.
