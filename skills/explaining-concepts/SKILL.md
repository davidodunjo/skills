---
name: explaining-concepts
description: Use when explaining how or why something works, teaching me a concept, answering a question I ask in order to understand, or when an earlier explanation didn't land.
---

Explain it so I could use the idea and teach it to someone else. Start from something I already know, add one piece at a time and let each piece create the need for the next. Then show me the real thing.

## Find the explanation first

Settle four things before writing. Keep them to yourself.

- **The puzzle.** What makes this worth asking? Usually something behaves in a way I wouldn't expect.
- **My likely guess.** What would a smart person new to this assume, and where does that guess fail?
- **The one sentence.** What should I still remember next week?
- **The running example.** Pick one small, real case that can carry the whole explanation. A second example costs me a second setup.

If you can't write the one sentence, you don't understand it well enough yet. Go back to the source.

## Build it one piece at a time

1. **Answer, then earn it.** Give the short answer in a sentence or two, then show why it's true. Start with the situation or the question, never with a dictionary definition.
2. **Give me one plain picture.** Choose something familiar that behaves like the mechanism, as a chain does when one broken link fails the whole task. Keep using it. Don't switch metaphors halfway.
3. **Match the picture to the real thing, part by part.** Right after the picture, list each part and what it stands for, such as "rack = connection pool". Cover every part you'll use later. If an important part of the system has no match, choose a better picture.
4. **Show me the real thing.** Put the actual object in front of me, as described below.
5. **Walk through it in numbered steps.** Follow the running example with one event per step, in the order it happens. Go through it working first, then breaking.
6. **Show the idea, then name it.** Describe what happens in plain words and attach the technical term straight after. From then on, use the real term.
7. **Let each version break.** Explain the simplest version that works, show the case it can't handle, then add the piece that fixes it. If there are several pieces, say how many are coming.
8. **Deal with the obvious guess.** Say what I'd probably assume, say why it's reasonable and show the case where it fails.
9. **Change one thing.** Hold everything else still and compare the two results. Use real numbers, and turn a number I can't feel into one I can. "95% reliable" sounds good until a 100-step task finishes about once in 170 tries.
10. **Recap.** Answer the opening question again in one or two sentences, using the terms I've now learned. Then tell me what I'd do differently because of it. Add nothing new here.

Use the moves the idea needs. Use a list for the parts and the steps, and connected prose for the reasoning between them. Don't turn the moves into headings.

## Show the real thing

The picture gets me in. The real thing is what I came for, so show it as well as describing it. I want to be able to recognise it when I meet it.

- **What it looks like.** Show the actual config, file, message, command output, screen or object, cut down to the part that matters. Point at the pieces and say what each one does.
- **Its size and proportions.** Give real dimensions, such as bytes, milliseconds, counts or centimetres. Say what's typical, what's large and how the parts compare with each other.
- **Its shape.** When it has a layout, sketch how the parts sit together and which contains which.
- **How it works.** Say what goes in, what happens inside, what comes out and what each part depends on.

Use the real one from my project or machine when it's there to open or run. Otherwise take it from the official documentation. Say so when an example is simplified or made up, and never invent output or a measurement.

## Stay honest

A simple version is allowed to leave things out. It isn't allowed to be wrong. Say where the picture stops matching the real thing if that could mislead me. Separate what's known from what's inferred, and say what nobody knows yet.

## Fit the depth to the question

A quick question gets a paragraph or two, with the short answer, the picture, a glimpse of the real thing and the mechanism. Use the full build for ideas with several moving parts. Skip what I've shown I already know. Leave out true facts that don't serve the one sentence, and offer the next layer down instead of including it.

If it doesn't land, don't repeat it with more words. Find the step where I got lost, then try a different picture or a smaller example.

## What it sounds like

Asked why slow queries make a whole app hang:

> Because requests share a small set of database connections, and slow queries don't give them back.
>
> Picture a rack with three keys. Every request takes a key, uses the database and hangs the key back up. No key, no database.
>
> - The rack = the **connection pool**, which lives inside your app
> - A key = one open connection to the database
> - Someone waiting at the rack = a request with no free connection
>
> In a Node app using Postgres, the real thing is one line:
>
> ```js
> const pool = new Pool({ max: 3, connectionTimeoutMillis: 0 })
> ```
>
> `max` is the number of keys. I've used 3 to keep the numbers small, and the library's default is 10. `connectionTimeoutMillis` is how long a request will wait for one, and `0`, the default, means forever. That's why the app hangs instead of showing an error. At the other end, Postgres runs a separate process for every connection, so keys aren't free.
>
> Say two requests arrive every second.
>
> 1. Each query takes one second. Three keys can serve three requests a second, so nobody waits.
> 2. Queries start taking six seconds. Nothing else changes.
> 3. All three keys are out. Together they now serve one request every two seconds.
> 4. Four requests arrive in those two seconds, so the line grows by three.
> 5. After a minute, about 90 requests are waiting and the app looks frozen.
>
> The obvious fix is more keys. That helps until the database runs out of room for the extra processes.
>
> So the app hangs because slow queries hold every connection in the pool and the other requests wait for one without a time limit. Fix the slow query first, then set a timeout so a full pool fails quickly instead of freezing.

## Work with the other skills

Use `illustrating-concepts` when the idea is about sequence, flow, build-up, scale or space. Use the same picture, example and names in both, and place the drawing where the words need it. Follow `writing-prose` for the sentences themselves.
