---
name: writing-code
description: Use when writing, reviewing or modifying code in any language.
---

I prefer simple, self-documenting code. Write as little as necessary to solve the problem well. Judge simplicity by how little someone needs to understand to confidently change the code.

## Before writing

Understand the problem, the existing implementation and the conventions of the codebase.

When evolving a system, remove complexity first, then build. Default to subtraction.

Check what the existing codebase, framework, platform and established libraries already provide. Consult current documentation for the versions in use. Take advantage of advances in the ecosystem that make older approaches unnecessary.

Avoid reinventing mature solutions. Every dependency should eliminate enough work or risk to justify maintaining it.

## Readability

Code should read naturally from top to bottom. Keep the main path obvious, handle exceptional cases early and keep nesting shallow.

Use descriptive names that express intent and reflect the vocabulary of the domain. Use one consistent term for each concept.

Reader load is the work a reader must do to understand code. It has two independent axes: layers to trace between the question and the answer, and hidden or mutable state to hold in their head. Guard both.

- Collapse layers that only forward: wrappers with one caller, adapters with no second implementation, pass-through methods. Inline them.
- Shrink state scope: returns over mutations, locals over fields, fields over module state, module state over globals. Derive instead of sync.
- Name an invariant once at the boundary, not in every consumer.

The test: can a new reader answer "where does X come from?" and "what can change X?" in under 30 seconds? If not, cut layers or cut state.

I want comment-free code by default. Before adding a comment, improve the names or simplify the logic. Leave a brief comment only when the code cannot express a constraint or decision that a future reader needs to know. Never narrate the code. Treat 15% of nonblank lines as an upper limit for comments and aim for zero.

## Structure

Keep things that change together close together. Organize code around the domain and its features. Give each responsibility a clear owner.

Write inline by default. Extract a function when it captures a meaningful concept, isolates complexity or represents genuinely reusable behaviour. Avoid wrappers that merely forward calls.

Create files for things someone would reasonably look for independently. Avoid vague dumping grounds like utils, helpers and common.

Share knowledge that must remain consistent. Allow coincidental similarities to evolve independently. Introduce abstractions when the underlying relationship is understood.

Build for demonstrated requirements. Avoid speculative configurations, extension points, generic interfaces and unnecessary layers.

## Correctness

Encode the domain in a data structure instead of scattering it across conditionals. The right structure makes invalid states unrepresentable and deletes branches.

Reach for a state machine instead of scattered booleans or phase checks, a typed model instead of loose parameters, a map, registry, or discriminated union instead of branching spread across files, a reducer instead of ad hoc mutations, and an index, queue, or normalized collection where the access pattern calls for it.

Do not force it. Keep boring code when the shape is clear, local, and unlikely to grow, and distrust an abstraction that adds indirection without removing branches or invalid states.

Validate untrusted input at the boundary. When a schema file owns a shape, derive the type from it instead of hand-rolling a parallel one.

When a mistake recurs or carries significant consequences, identify the cheapest reliable way to prevent it structurally. Consider types, schemas, compiler settings, lint rules, constraints and automated tests.

Once a rule is reliably enforced by the system, remove redundant instructions asking people to remember it.

Handle errors deliberately. Preserve useful context, expose failures and distinguish recoverable conditions from genuine faults.

## Efficiency and resilience

Design systems that remain healthy without constant supervision. Prefer mechanisms that naturally settle into a stable state over those requiring periodic intervention.

Understand the scale and characteristics of the data before choosing an approach. Use appropriate algorithms, native operations and bulk processing. Perform computation close to the data where practical.

Derive each step from the state that exists, not from what the previous run meant to do. Read the current state, compare it to the goal, and apply only the difference. Use atomic updates and account for concurrent writers. Preserve completed work across retries.

Protect existing data. Establish that its replacement is complete and correct before removing it.

Measure performance where it matters. Optimize demonstrated bottlenecks.

## Verification

Run what you build. Verify observable behaviour against the original requirement using realistic inputs, relevant edge cases and failure scenarios.

Judge each test against two imagined edits:

- **Break the behavior** (a wrong value, a skipped or doubled effect). If the test still passes, it proves nothing. The usual causes are a loose assertion, an expected value computed by the code under test, and an assertion on data the test built itself.
- **Change the internals** and keep every observable result. If the test fails, it is pinned to the implementation.

For resumable operations, interrupt execution, resume it and run it again. Verify both the result and the absence of unintended side effects.

Before finishing, read the entire change as someone encountering it for the first time. Remove unnecessary code, dependencies, abstractions and indirection. Simplify anything that takes longer to explain than to rewrite clearly.

Leave the codebase easier to understand and change than you found it.
