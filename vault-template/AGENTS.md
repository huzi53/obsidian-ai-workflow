---
type: index
project: all
status: current
updated: 2026-01-01
summary: "How any AI model finds and writes notes in this vault. Read this first."
---

# How to use this vault

AI models read and write it; the owner asks in chat and doesn't open notes.

## Find something (in this order, stop as soon as you have the answer)
1. **Search first.** Every note has a one-line `summary:` and most have `aliases:` (other words for the same thing). Search those lines over `*.md`, ignoring upper and lower case, listing file names only. Try a second word before opening anything.
2. **Big note?** Search its `## ` headings and read only that section. Don't read a whole note over 20 KB.
3. **Status or next step of a project:** its hub, `Projects/<Name>/<Name>.md`.
4. **Questions across projects** ("what is paused?"): open [[00 Index]]. Otherwise leave it closed.
5. Skip notes with `status: raw`, `superseded` or `archived`, and `Archive/`, unless the current note lacks the detail.

## Which note holds what
- Hub = live status and next steps. `<Project> Decisions` = what and why, dated. `<Project> Open Questions` = unknowns. `<Project> Research` = evidence. `Reference/` = shared by all projects.
- Fact labels: **[V]** seen in a source, **[R]** source read in full, **[M]** the model's own knowledge.
- If two notes disagree, the later date wins; say so.

## Write something
1. Update the note that already covers it. New project: copy the 4 `Example Project` notes from the repo's `vault-template/`, then change the name, `project` and `updated`, and add it to [[00 Index]] and the board. New note only for a new topic: copy the matching one in `Reference/Templates/`, give it a unique name that carries the project name, and link it from its hub.
2. Frontmatter: `type`, `project` (folder name in lower-case-with-dashes; `workspace` or `all` if shared), `status`, `updated` (day the content changed), `summary` (under 200 characters, plain words, the answer first), `aliases` (words the owner would use).
   - `type`: index, hub, decisions, open-questions, research, plan, pitch, topic, reference, meeting, log
   - `status`: current, draft, prototype, paused, stopped, done, raw, superseded, archived
3. When a project's status changes, change it in the hub (`status` and `summary`), its [[00 Index]] line and its card in `Projects Board.canvas`.
4. Finished work that makes a hub long goes word for word to `<Project> History`.
5. Never rename or move a note without asking: links and scripts go by name.
6. Check it now and then with the `vault-check` skill.
