---
name: delegating-to-subagents
description: Use when about to spawn a subagent or split work across agents.
---

Delegate only when the work splits into independent pieces, outgrows one context window, or is routine enough for cheaper workers to grind through. A single dependent chain stays with you, because the brief, handoff and merge cost more than they save, and work that fits in one context usually goes better on your own model at lower effort than split across workers. Delegation trades some accuracy for speed and cost, so make that trade on purpose. Keep the planning, decomposition, judgment calls and final synthesis; hand off the token-heavy execution.

Pick the model for each task and set it explicitly on every spawn, since a worker otherwise inherits yours. Look up the current model lineup, prices and effort defaults instead of trusting memory, because they change every few months. Start with the smallest model that can do the job: the smallest tier for finding, reading, extracting, mechanical edits and running checks; the middle tier for well-specified implementation, tests and reviews against stated criteria; the top everyday tier for ambiguous design, architecture and hard debugging. Lower the effort before raising the model. When a worker fails, escalate one tier once with a note on what failed, rather than retrying at the same tier. Use the most expensive models only when David asks for them.

Brief every worker as if it knows nothing about the project: the objective, the relevant files, the constraints, the deliverable, the checks to run and where to stop. Keep parallel workers off the same files. Save each brief in the repo, not in session scratch space, so the next session can rerun a dead job. Read what comes back and check it in proportion to the stakes before reporting it, and never pass on a worker's claim unverified.
