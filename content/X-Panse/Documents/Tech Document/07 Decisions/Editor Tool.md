---
tags:
  - Decisions
---
# Editor Tool (Game Tools)
- **Context:** creating a ship/enemy/satellite/asteroid requires many components and references.
- **Decision:** an editor window that generates prefabs and scenes from definitions.
- **Rationale:** reduces configuration errors and speeds up onboarding and content production.
- **Alternatives:** manual prefabs; prefab variants only.
- **Consequences:** the tool is a system that must be maintained; it writes fields by string, making it fragile when fields are renamed; the file is monolithic. See [[Risks and Limitations]].
