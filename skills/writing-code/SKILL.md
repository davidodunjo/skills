---
name: writing-code
description: Use when writing or editing code in any language.
---

Write the least code that does the job and reads at a glance. A repo's conventions override only naming and formatting. When unsure, write less.

**Before writing**

Look in this order: code that already exists here, a feature of the framework already in use, the platform, then the library built for exactly this problem. Write new code only when none of them does the job well. A framework feature you don't use is code you will end up writing worse by hand, so learn what the stack can do before adding to it. Before changing stored data, find out how much there is, whether writes continue during the run, and whether downtime is allowed. Ask if the repo cannot answer.

**Current, not typical**

Your sense of which tool is normal is an average over years of code, weighted toward what was common before today's better options existed, so your first instinct is usually dated. For every language feature, library, framework or service you reach for, find out what the best current practitioners choose for this job and why, from current docs and release notes for the versions actually in use, not memory. Then judge it yourself and pick what is proven, fits the task and costs least to run and maintain: something the platform now does natively, a library the field has settled on, or a service that removes the problem entirely. Confirm it works everywhere this code will run before relying on it. Never hand-roll what a mature tool does well, and never add a dependency that doesn't remove a whole class of bugs or work.

**Guards**

A mistake you catch once should become impossible, not just fixed. When you find a bug, a pattern that keeps going wrong or a broken rule from this skill, ask what check would have stopped it automatically: a stricter compiler setting, a lint rule, a type that can't hold the bad value, a schema at the boundary, a test that fails on the old behaviour, a budget the build enforces. Add the cheapest one that would have caught it, watch it fail on the mistake and pass on the fix, and note it in the handover so the next agent knows it exists. Save guards for mistakes that recur or cost a lot; a guard for a one-off slip is noise. In a new project, turn on the strictest checks the language and tools offer before the first feature, because a guard costs almost nothing on day one and a lot to retrofit. A rule a machine enforces holds for every agent after you; a rule that lives only in your context ends with your session.

**Functions**

Write code inline by default. Create a function when two or more places call it, when something outside the file calls it, or when a step is long or subtle enough that a name explains it better than reading it would, such as a parsing rule or a retry policy worth testing on its own. A function with one caller and no name worth earning gets inlined into its caller. Never wrap a call just to rename it.

**Files**

Create a file only for something a person would look up on its own. Operations on the same thing share one file, grouped together. Never create a file for one small function, and never create `utils`, `helpers` or `common`.

**Names**

Functions say the whole action: `saveProductAndSync`, `convertPriceToCents`. Variables say what they hold: `unpaidInvoices`. Use full domain words and one term per concept. Never use `data`, `item`, `temp`, `res`, `r`, `e`.

**Repetition**

Logic, a value or a shape is defined once in the entire codebase and imported everywhere it is needed. Redundant logic is prohibited anywhere in the codebase, not only in the file being edited: before writing logic, search the whole codebase for it, including versions written differently that do the same thing, and reuse or move what exists instead of writing a second copy. When two copies already exist, merge them into one.

**Untangled from the start**

Before placing code, ask what must change with it, and keep those things together, grouped by feature, never by layer. Pass in what code needs: no hidden globals, no call order callers must know. Features never import each other, and what they share moves below both. Stable code never imports volatile code. No parameter for one caller and no `if` for one value: change the design so the case disappears.

**Nothing extra**

Write only what the task requires. No option, config, interface, wrapper or abstraction for something that doesn't vary today. No guard for a value that cannot be missing. No dependency where the platform does the job as well.

**Layout**

Imports, setup, constants, logic, execution, in that order. Related lines sit together, with one blank line between groups. Guard clauses come first and the main path runs down the page. No nested ternaries.

**Plain, not convoluted**

Code takes the most direct path a reader would expect, because every detour is one more thing to trace before trusting it. No flag variables that steer later control flow, no data converted into one shape only to be converted back, no chain of steps where one operation does the job, and no clever trick where the plain form reads at a glance. Nesting stays shallow, and a value is set once and followed to where it is used without chasing reassignments. If explaining a piece of code takes longer than rewriting it plainly, rewrite it.

**Comments**

Comment only a fact the code cannot show. Never restate the code.

**Safety**

Assume any line can crash and the whole thing reruns. Code that changes state selects only unfinished work, so a rerun resumes and a finished run changes nothing. Each write leaves a record fully old or fully new. Use the platform's atomic and bulk operations, never hand-written loops, retries or locks. Do the work where the data lives, never fetch everything to loop over it. End by proving the final state, and fail if it is wrong. Write only the fields you own, because another writer can change a record between your read and your write. Never remove old data until its replacement exists.

**Errors**

Validate untrusted input where it enters. Never swallow an error or hide it behind a fallback. Never hardcode a secret.

**Examples**

Wrong:

    function getOrderTotal(items) { return items.reduce(addPrice, 0); }
    function addPrice(sum, item) { return sum + item.price; }

Right:

    const orderTotal = orderItems.reduce((sum, orderItem) => sum + orderItem.price, 0);

Wrong:

    const allProducts = await products.find().toArray();
    for (const product of allProducts) await products.updateOne({ _id: product._id }, { $set: { priceInCents: product.price * 100 } });

Right:

    await products.updateMany(hasNumericPrice, convertPriceToCents);

**Done**

For every function you added, name its second caller or what its name explains that inline code wouldn't, or inline it. Name why a person would look up every file you added, or merge it. Search the codebase for logic matching each piece you added, and reuse or merge it. For code that changes state, interrupt it, rerun it, then rerun it again. Run what you changed and state exactly what could not be run. Then reread every line and delete whatever breaks a rule.
