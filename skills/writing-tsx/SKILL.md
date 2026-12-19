---
name: writing-tsx
description: Use when writing, reviewing or restructuring React components and frontend code in TypeScript.
---

Follow `writing-code`. Apply the conventions below specifically to React and TSX. Respect the project's established framework, router, data layer and design system.

Read [STRUCTURE.md](STRUCTURE.md) before creating or reorganizing files.

## Components

I want to understand a component by reading it from top to bottom.

Organize components in the order I naturally ask questions about them. What does it receive? What does it read? What does it calculate? What can it do? What does it render?

Destructure props, declare hooks, derive values, define handlers, handle exceptional states and return the JSX.

Prefer named function declarations. Name components after what they represent, props after their component and handlers after the interaction they handle.

Keep components focused. Extract meaningful sections when nesting, repetition or complexity obscures the composition.

Give independently meaningful components their own files.

## Props and ownership

Give each component a clear responsibility. Keep its interface as small as possible.

Let components own the state and behaviour specific to them. Lift state when multiple components genuinely need to coordinate.

Pass only what the receiving component needs. Avoid forwarding props through components that have no interest in them.

Prefer composition over accumulating configuration props and conditional behaviour. A growing collection of boolean props usually indicates competing responsibilities.

When props or UI states are mutually exclusive, use a discriminated union. Model variants with a `kind` literal discriminant so impossible states can't be represented. No optional-field bags. For example, let a loaded state carry the result and a failed state carry the error.

## State

Keep state close to where it is used. Give each piece of information one authoritative owner.

Calculate derived values during rendering. Avoid effects that synchronize redundant state.

Read server data through the project's data layer. Avoid duplicating cached data in local or global state.

Put shareable and navigable state in the URL where appropriate.

Reserve effects for synchronizing with external systems. Handle user actions in event handlers.

## Hooks and context

Extract custom hooks for reusable stateful behaviour or meaningful complexity. Keep ordinary calculations in plain functions.

Use context for dependencies shared across a component tree. Keep providers scoped to the smallest subtree that needs them.

Avoid introducing global state for local problems.

## JSX

Keep JSX shallow and declarative. Use semantic HTML and accessible controls.

Prefer early returns over deeply nested conditions. Give repeated elements stable identities from their underlying data.

Make the component hierarchy communicate the structure of the interface without explanatory comments.

## Forms

Use the project's established form and validation tools. Prefer TanStack Form or React Hook Form with Zod for complex forms.

Keep validation rules, default values and submission behaviour easy to locate. Before hand-writing a property-by-property type guard, use the repository's runtime schema library and infer the type from the schema, such as `z.infer`.

Handle pending submissions, validation failures, server errors and successful completion deliberately.

## Verification

Exercise every affected route in a browser. Interact with the controls, inspect the console and verify routing, accessibility and responsive behaviour.

Check loading, empty, error and success states. Verify that navigating away, returning and refreshing preserve or reset state as intended.
