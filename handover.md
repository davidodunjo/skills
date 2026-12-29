# Personal skills

The repo contains 17 skills and shared instructions in core/AGENTS.md. The legacy branch preserves the previous set. Keep the checkout in place for global instruction links.

Use the README command to refresh installed skills after publishing changes. Verify discovery with `bunx skills add . --list`. Keep drafts concise and in first person. Show proposed skill changes in Markdown code blocks for approval.

Three skills replace translating-intent, each closely following one of Lauren Tan's pstack skills. restating-intent (in-your-own-words) is the gate: before substantial work it restates David's goal in plain English and waits for his answer, and it says how to brief delegates. sharpening-requests (sharpen) makes a task deeper, not bigger. reframing-problems (reframe) teaches the expert vocabulary. Unlike pstack, they trigger automatically and the gate waits. On machines that have it, a UserPromptSubmit hook in `~/.claude/settings.json` injects `~/.claude/hooks/intent-gate.md` to remind every session to use the gate. That hook lives outside this repo and must name restating-intent. Installed copies of translating-intent must be removed by hand after refreshing.

explaining-concepts (written) and illustrating-concepts (drawn) are a pair, built from a study of Anthropic's explainer videos, essays, docs and Claude Academy. explaining-concepts also takes four habits from Microsoft Copilot: the parts map, showing the real thing, numbered steps and the recap. illustrating-concepts replaces drawing-diagrams: stills, motion and covers all follow Anthropic's ink-and-paper style, using the drawing functions in its example.html. Excalidraw and the old whiteboard style are no longer used. Installed copies of drawing-diagrams must be removed by hand after refreshing.

designing-documents turns material into guides, playbooks and reports. Its template.html holds the layout measured from Anthropic's PDFs, the shared fonts (Fraunces, Schibsted Grotesk, JetBrains Mono), the colours and the ink, paper and hand drawing functions. illustrating-concepts uses the same fonts. The voice section in writing-prose comes from Anthropic's essays, which read better than its marketing guides.

engineering-novelty replaces generating-novel-ideas. It rules out obvious ideas first, carries mechanisms over from distant fields, then tests whether each idea works and is new. Compare it with the old version on the same problem before refining it further. Installed copies of generating-novel-ideas must be removed by hand after refreshing.

matching-references is for any kind of work that has to match a reference. It makes agents match the craft exactly, replace what belongs to the owner and say what they can't match. When David says "destructure", they take the reference apart and teach him its principles instead of building. David approved this wording, so don't rephrase it.

Future review may refine designing-uis. The delivering-exceptional-work skill relies on automatic selection. Keep its invocation out of global instructions.

core/AGENTS.md now makes agents name the expert method before substantial work, report shortcuts as they take them, and never build on failed or rejected work. delivering-exceptional-work backs this up with honesty about weak skills, a two-attempt limit on a failing method and an independent reviewer. David approved this wording, so don't rephrase it.

A computer can have more than one Claude Code profile. Repeat the README's link and install steps for each `CLAUDE_CONFIG_DIR`. On Windows, symbolic links need Developer Mode.

Every skill except explaining-concepts, designing-documents and matching-references includes verbatim pstack excerpts. Keep the pinned sources and MIT notice in its PSTACK-LICENSE.txt when editing or distributing it.

Trap: installed copies in `~/.agents/skills` have CRLF line endings and the repo has LF, so `diff -r` reports every file as changed. Compare with `diff --strip-trailing-cr`.
