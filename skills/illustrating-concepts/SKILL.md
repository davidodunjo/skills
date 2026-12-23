---
name: illustrating-concepts
description: Use when creating diagrams or animations, or when a picture would make a concept, system or relationship easier to understand.
---

I'm a visual learner. When a drawing can explain something better than a paragraph, draw it. When the idea is about change, make it move.

## Find the picture

Write the one thing I should understand afterwards as a short, plain sentence. Build the composition around it. If the sentence needs an "and", make two pictures.

Use visual metaphors to give me an intuition for the mechanism. Draw a database connection pool as a rack of keys. Show requests borrowing and returning keys, and the next request waiting when the rack is empty. Label the parts with their technical names and point out where the metaphor breaks down if it could mislead me.

Choose the form that fits. Use a still for structure, comparison or reference. Use motion for sequence, flow, accumulation, failure or scale. If a still explains it equally well, use the still.

## Break it down

Give each picture or scene one job, in this order. Skip a step the idea doesn't need.

1. **Ask.** Open on the question or the surprising result.
2. **Show one.** Follow a single item through the simplest version, slowly enough to see every step.
3. **Add.** Bring in the next part only when the last one is clear. Then show many items at normal speed.
4. **Change one thing.** Keep the same picture, alter one condition and let me watch the result differ. Calculate the outcome from real numbers, because an invented one teaches the wrong intuition.
5. **Answer.** End on the consequence, with one line that answers the opening question.

Keep every object in the same place from one step to the next. For anything with three or more moving parts, do not draw one diagram with all of them at once. Draw a short series instead, where each diagram redraws the last and adds a single part, so the reader watches the system assemble. A single all-at-once diagram, especially one saved for the end, is a reference, not teaching.

Use one short line of text per step. I should be able to follow the idea from the pictures and those lines alone. When the size of a number is the point, show it as distance, quantity or time instead of printing a bigger figure.

Give colour meaning and keep it consistent throughout. Pair it with a label or shape so it never carries the meaning alone. Label relationships with meaningful verbs. Resist the temptation to represent everything as labelled rectangles connected by arrows.

## The style: ink and paper

Draw everything in the hand-drawn style of Anthropic's illustrations and explainer videos, whether it's a diagram, an animation or a cover.

- **Ink.** Use thick, uneven, round-ended black lines, as if from a brush.
- **Paper.** Use flat cut-out shapes in off-white or one accent colour, sitting slightly out of line with the ink. No gradients or shadows.
- **Background.** Use warm paper or one flat, muted colour.
- **Objects.** Draw real things, such as keys, hands, batteries and buildings. Use scribbles for text nobody needs to read.
- **Space.** Leave plenty of it.

Lettering carries as much of the style as the line does. Use the same fonts as my documents:

- **Fraunces** for titles, large numbers and the names under objects. Weight 300 to 350, `SOFT` 100, `WONK` 0.
- **Schibsted Grotesk** for text inside shapes, axis labels, captions and controls.
- **JetBrains Mono** for code.

Start from the drawing functions in [example.html](example.html) instead of writing new ones. Never use Mermaid.

## Stills

Use a short title, small labels beside the parts they name and one large number when quantity is the point. Draw arrows and connecting lines in ink. When a diagram needs boxes, use paper shapes with short labels inside.

Build each still as an SVG in an HTML file. Keep that file as the editable source and render a PNG from it.

## Motion

Redraw every line slightly differently six times a second, even when nothing else moves. That is what makes it feel hand-drawn. Shift the whole background to a soft clay when the story turns.

Draw objects on as continuous pen strokes of about half a second, then bring in their labels. Carry objects from one scene into the next instead of cutting. Zoom out when scale is the point. Hold the last frame on the answer. Aim for about 30 seconds.

Build one self-contained HTML file with SVG. Draw every frame as a function of time, so any moment can be scrubbed to or checked. Include play, replay and a scrubber. With reduced motion set, open on the final frame. If one variable drives the outcome, consider letting me change it once the animation ends.

## Covers and chapter openers

Use one drawing to stand for the whole idea. It sets the mood and doesn't need labels. Start from the `cut`, `ink` and `hand` functions in the `designing-documents` template.

- Pick a verb first: connect, stack, untangle, hold, climb. Draw the action, not the topic.
- Use one or two paper shapes with straight, faceted edges, and one heavy ink line that acts on them.
- Bring in a hand when a person is doing something. It should reach, hold or point at the object, drawn as one or two continuous lines. Leave it out when the object says enough.
- Let the ink run past the paper, and leave most of the page empty.
- Reuse a small set of motifs across a document, so it feels like one family.

## Delivery

Show me the result inline whenever possible. Inspect it first. For motion, check the middle and end of each scene and a moment during each handover. Fix overlaps, unreadable labels and technical errors until the idea lands at a glance.

When the drawing needs words around it, use `explaining-concepts` and keep the same picture, example and names in both.
