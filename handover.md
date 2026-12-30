# Personal skills

The repo contains 20 skills in seven groups, plus shared instructions in core/AGENTS.md. The README lists the groups. The legacy branch preserves an older set. Keep the checkout in place for global instruction links.

Each skill sits at `skills/<group>/<skill>`. The `skills` CLI supports one level of groups and installed names stay flat, so never give two skills the same name. Add a skill only when real work has taught us something. No empty folders or placeholders.

After publishing, refresh installed skills with the README command and verify discovery with `bunx skills add . --list`. Keep drafts concise and in first person. Show proposed skill changes in Markdown code blocks for approval.

## The groups

- **thinking.** restating-intent, sharpening-requests and reframing-problems each follow one of Lauren Tan's pstack skills. restating-intent is the gate: it restates David's goal and waits before substantial work. engineering-novelty is untested against the version it replaced, so compare them before refining it.
- **quality.** delivering-exceptional-work backs up the method rules in core/AGENTS.md. It relies on automatic selection, so keep it out of global instructions. matching-references copies the craft, not the owner's identity, and "destructure" means learn from the reference instead of building. running-hostile-reviews gives finished work to a fresh reviewer who tries to fail it.
- **communicating.** Drawings follow Anthropic's ink-and-paper style, using the functions in illustrating-concepts' example.html. designing-documents holds the shared fonts and layouts in template.html.
- **code** and **interfaces.** Future review may refine designing-uis.
- **games.** designing-characters settles a character in 2D, up to a model sheet. modelling-characters builds it in 3D from those drawings. It has been proven only on a head so far, so revise its body, hair, clothing and rigging advice after that work.
- **skills.** How to write and improve these.

David approved the wording of the method rules in core/AGENTS.md, matching-references, running-hostile-reviews, designing-characters and modelling-characters. Don't rephrase them.

Every skill except explaining-concepts, designing-documents, matching-references, running-hostile-reviews, designing-characters and modelling-characters includes verbatim pstack excerpts. Keep the pinned sources and MIT notice in its PSTACK-LICENSE.txt when editing or distributing it.

## Traps

- Codex 0.176 and later show the model only skill names. Setting `omit_skill_descriptions = false` under `[features]` in its config.toml brings descriptions back.
- A computer can have more than one Claude Code profile. Repeat the README's steps for each `CLAUDE_CONFIG_DIR`.
- On Windows, symbolic links need Developer Mode. Where the global instruction files are copies, copy core/AGENTS.md again after changing it.
- Renaming a skill leaves the old installed copy behind. Remove drawing-diagrams, translating-intent and generating-novel-ideas by hand.
- Installed copies can have CRLF line endings. Compare with `diff --strip-trailing-cr`.
- Some computers have a hook, `~/.claude/hooks/intent-gate.md`, that must name restating-intent. It lives outside this repo.
