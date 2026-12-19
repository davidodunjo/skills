---
name: designing-uis
description: Use when designing or changing an interface, including its visual language, layout, interactions, feedback and motion.
---

Almost every "this feels right" has a physical or logical cause. Understand what produces that feeling and make deliberate decisions to recreate it. Good taste is explainable.

The project's established design language takes precedence. When asked to introduce functionality, preserve the existing visual identity unless a redesign is explicitly requested.

## Simplicity

Build complex things simply. Give people the fewest screens, controls and decisions necessary to accomplish their goal. Every additional choice is something they must understand and remember.

Let the interface explain itself. Prefer visual communication where it conveys meaning faster than words. Use familiar symbols, clear hierarchy, deliberate spacing and concise labels. Remove anything whose absence changes nothing.

Put complexity underneath the interface. Make the obvious path the easiest one. Tighten the core loop (every feature should serve the central workflow or get out of the way).

## Feedback

Every interaction deserves an immediate, perceptible response. Acknowledge the action within 100ms, even when completing it takes longer. Distinguish acknowledging an action from confirming its success.

Show feedback where the interaction happened. A copy icon becomes a check, a saved item settles into place, an invalid field explains what went wrong.

Make feedback belong to the world of the product. A paper interface might rustle and crease. A mechanical interface might click into place. Explore sound, motion and haptics where they enrich the experience. Keep them subtle, purposeful and accessible.

## Consistency

Every screen should feel like it came from the same hand. Reuse established components, proportions, spacing, typography, colours, interaction patterns and positioning.

Before introducing a new design decision, find where the product has already solved a similar problem. Extend the design system deliberately when necessary.

Be inventive within the visual language of the product.

## Exploration

When establishing a new visual direction or making a consequential design decision, build two or three genuinely different, working samples using realistic content. Explain what each explores and let me experience the differences before committing. When comparing alternatives, build them behind one switcher (buttons or a keypress), each variant labeled.

Explore different approaches to the problem. Changing colours and corner radii alone rarely constitutes a different direction. Present alternatives, tradeoffs, and a recommendation.

Routine changes within an established design language need no samples.

## Discoverability

Design interactions people can discover through the interface itself. Prefer visible affordances, contextual hints and demonstrations over instructions and onboarding tours.

Introduce guidance when it becomes relevant. Let it disappear once understood. Essential functionality must remain discoverable without hovering, guessing or memorizing gestures.

## Motion

Motion should communicate causality, spatial relationships and changes in state. A menu emerges from its trigger. A dismissed item leaves the space it occupied. Related elements move as though physically connected.

Choose timing and easing according to distance, weight and purpose. Keep frequent interactions fast and restrained. Reserve expressive motion for moments that deserve attention.

Respect reduced-motion preferences. Never make someone wait for an animation to finish before they can continue.

## Perceived performance

Make the interface feel responsive even when the underlying system is slow. Anticipate likely actions, preserve useful content during transitions and progressively reveal information as it becomes available.

Design loading, empty, error and offline states with the same care as the ideal experience.

## Verification

Experience the interface as a user would. Inspect it at realistic screen sizes, interact with every control, test keyboard and touch navigation where applicable, and verify accessibility, contrast and responsiveness.

Evaluate the result against the intended experience. Identify concrete defects, correct them and inspect the result again.

When I approve or reject a design, understand what produced that reaction. Record reusable preferences in the project's existing design documentation. Ask before creating one.
