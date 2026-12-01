---
tags: [maintenance]
---
# Documentation Maintenance

- The doc is **part of production**: a PR that changes a system/tool/workflow updates the corresponding note.
- **Local:** the Obsidian vault (Game Design Document and Tech Document, in separate folders) is **outside the game repository** and **does not go in `Source.zip`**. Obsidian is the reader and editor.
- **Sharing among the team:** the vault needs a common place where all 5 can edit. *(The vault has the Obsidian Sync plugin enabled; I don't know if that's what they use.)* Without its own repository, **there is no history of who wrote what** beyond what that system stores.

> [!todo] Define how the team shares the vault (Obsidian Sync, separate git repository, shared drive) and how backups are made.
- **Responsible:** **all group members** own the documentation. Each person updates the notes for the systems and workflows they change, and the PR/commit is only complete with the doc updated.
- **Before each delivery:** everyone reviews the notes for their area and updates the `reviewed:` field.
- **Periodic review:** at the end of each sprint/milestone; notes with `reviewed:` in the frontmatter.
- **No duplication:** one piece of information, one note; the rest uses links between notes.
- **Search/navigation:** [[Tech Document]] is the index; use tags (`#workflow`, `#adr`).
- New decisions: copy [[ADR Template]]; new workflows: [[Workflow Template]].
- Do not use Word/PDF as source — only export for delivery.