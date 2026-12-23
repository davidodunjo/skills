# Personal skills

The repo contains 13 skills and shared instructions in core/AGENTS.md. The legacy branch preserves the previous set. Keep the checkout in place for global instruction links.

Use the README command to refresh installed skills after publishing changes. Verify discovery with `bunx skills add . --list`. Keep drafts concise and in first person. Show proposed skill changes in Markdown code blocks for approval.

translating-intent is now a gate: it fires before substantial work, shows David the brief and waits for his answer, and tells agents how to brief delegates. `~/.claude/hooks/intent-gate.md`, injected by a UserPromptSubmit hook in `~/.claude/settings.json`, reminds every session to use it. That hook lives outside this repo. It also borrows from pstack's in-your-own-words, never-block-on-the-human and figure-it-out.

explaining-concepts (written) and illustrating-concepts (drawn) are a pair, built from a study of Anthropic's explainer videos, essays, docs and Claude Academy. explaining-concepts also takes four habits from Microsoft Copilot: the parts map, showing the real thing, numbered steps and the recap. illustrating-concepts replaces drawing-diagrams: stills follow Theo Browne's whiteboard style in Excalidraw, motion follows Claude's hand-drawn style using the brush functions in its example.html. Installed copies of drawing-diagrams must be removed by hand after refreshing.

Future review may refine designing-uis. The delivering-exceptional-work skill relies on automatic selection. Keep its invocation out of global instructions.

Every skill except explaining-concepts includes verbatim pstack excerpts. Keep the pinned sources and MIT notice in its PSTACK-LICENSE.txt when editing or distributing it.

Trap: installed copies in `~/.agents/skills` have CRLF line endings and the repo has LF, so `diff -r` reports every file as changed. Compare with `diff --strip-trailing-cr`.
