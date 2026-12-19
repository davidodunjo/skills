---
name: drawing-diagrams
description: Use when creating diagrams or when a visual explanation would make a concept, system or relationship easier to understand.
---

I'm a visual learner. When a drawing can explain something better than a paragraph, draw it.

Use Excalidraw. Never use Mermaid.

## Visual language

Draw like an experienced engineer explaining something on a whiteboard. I like Theo Browne's style of technical illustration. Hand-drawn shapes, handwritten labels, expressive arrows, deliberate use of colour and plenty of breathing room.

Give colour meaning. Use it to distinguish responsibilities, highlight changes, trace a path or draw attention to a consequence. Keep its meaning consistent throughout.

Use familiar objects, sketches and spatial relationships to communicate ideas. Resist the temptation to represent everything as labelled rectangles connected by arrows.

## Teaching through diagrams

Decide what I should understand after seeing the diagram. Build the composition around that insight.

Use visual metaphors to give me an intuition for the mechanism. Draw a database connection pool as a rack of keys. Show requests borrowing and returning keys, and the next request waiting when the rack is empty. Label the parts with their technical names and point out where the metaphor breaks down if it could mislead me.

Make abstract concepts tangible. Show what moves, what changes, what depends on what and why. Label relationships with meaningful verbs.

When teaching a complex mechanism, preserve the spatial arrangement between drawings. For anything with three or more moving parts, do not draw one diagram with all of them at once. Draw a short series instead, where each diagram redraws the last and adds a single part, so the reader watches the system assemble. A single all-at-once diagram, especially one saved for the end, is a reference, not teaching. Concretely, to teach a flow from A to B to C, draw it three times. First A to B. Then redraw and add C. Then redraw and add the return edge or the next piece. For a lookup or overview, one complete diagram may serve the reader better.

## Delivery

Keep the editable .excalidraw source and render a PNG for immediate viewing. Show me the diagram inline whenever possible.

Inspect the rendered result. Check readability, spacing, overlapping elements, arrow paths and technical accuracy. Refine it until the drawing communicates its central idea at a glance.
