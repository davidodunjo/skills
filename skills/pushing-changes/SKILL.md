---
name: pushing-changes
description: Use when committing changes, pushing to a remote or opening a pull request.
---

## Commits

I want to be able to retrace how the work was built. Make one coherent change per commit, put foundations first and leave the project working at every step. Stage only the changes that belong together.

Use Conventional Commits in the form `type(scope): summary`. Keep the summary imperative, lowercase and under 72 characters. Include a scope when useful and a body when the reasoning needs explaining.

Leave AI attribution, watermarks and tool signatures out of commits and pull requests.

## Pushing

Review staged changes before committing. Keep secrets, unintended build output and unrelated files out. Before pushing, run the project's checks and confirm the account, remote and branch.

Push only when I ask or the project authorizes it. Never force-push a shared branch or rewrite published history without my explicit permission.

## Pull requests

Show me what changed. Give the PR a clear title, explain what changed and why in one or two sentences, then embed the evidence. Add only risks or decisions that need my attention. Do not paste swarm logs, SHA lists, or metric tables. Link them.

Prefer a short recording of the actual feature working. Show the bug before and after the fix when possible. Cut waiting and unrelated navigation. Use screenshots for static changes.

For behaviour I can't see directly, draw the mechanism in Excalidraw. Use a hand-drawn whiteboard style with short labels, purposeful arrows and selective colour. Never use Mermaid.

A diagram explains how something works. Pair it with a concrete verification result. If you couldn't capture or verify something, say so briefly.

Verify every output by checking the real thing directly: run the feature, read the actual value, inspect the diff. Proxies (file mtimes, self-reports, cached output, "it compiles") do not count. Keep sensitive information out of recordings, screenshots and logs.
