---
tags: [onboarding]
---
# Environment Setup

1. Install **Unity Hub**.
2. Install **Unity 6000.3.10f1** (the version must be exactly the same on every computer; check `ProjectSettings/ProjectVersion.txt`).
3. Install **Git LFS** (`git lfs install`) and clone the **GitHub** repository (see [[Version Control]]); then run `git lfs pull` to download the full large files.
4. Open the project in Unity Hub and wait for the initial import.
5. IDE: **Visual Studio** or **VS Code** (with the Unity extension). Formatting: the repository's `.editorconfig`.
6. In Unity: `Edit ▸ Preferences ▸ External Tools`, choose the *External Script Editor* (Visual Studio or VS Code) and click **Regenerate project files**. The `.csproj`/`.sln` files are not in the repository (they are in `.gitignore`), so they must be generated on each computer.
7. Request access to **Jira** (tasks and bugs).
8. Open the project **Obsidian vault** (outside the game repository; ask its maintainer for access). The technical documentation is in `Documents/Tech Document`.

> The Windows module is mandatory for builds: without it, no team member can generate the delivery build.

## Check the Windows module

1. Unity Hub ▸ **Installs**.
2. For version **6000.3.10f1**, click the gear icon ⚙ ▸ **Manage modules** (or *Add modules*).
3. Confirm that **Windows Build Support (Mono)** is checked and installed. If not, select and install it. (If the team switches to IL2CPP, **Windows Build Support (IL2CPP)** will also be required.)

## Final verification

- Open `Scenes/MainMenu` → Play → start a level without Console errors.
- `File ▸ Build Profiles` shows **Windows** as available, with no missing-module warning.
- `Edit ▸ Project Settings ▸ Player ▸ Other Settings ▸ Active Input Handling` is set to **Input System Package (New)**.
