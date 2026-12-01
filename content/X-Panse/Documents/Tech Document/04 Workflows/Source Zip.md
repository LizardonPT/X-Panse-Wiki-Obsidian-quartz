---
tags: [workflow, delivery, git]
reviewed: 2026-11-30
---
# Source Zip

Delivery file: **`X-Panse - Source.zip`** (format `Project Title - Source.zip`; if the final game title changes, change the filename). It contains the **Unity project**, so the evaluator can open it. It is submitted on Moodle alongside `X-Panse - Build.zip` ([[Builds and Deployment]]).

## The idea

> The project uses Git LFS for **models, textures, audio and fonts** (list in [[Version Control]]). Therefore `git archive` is not suitable: the zip would be missing those files.

**Git only prepares the folder**; the **zip is created manually** (File Explorer or PowerShell). Prepare the folder using a **clean clone** of the repository: it contains exactly what is on GitHub (no `Library`, `Temp`, `Builds` or local changes) and, with Git LFS installed, the complete large files.

## Step by step (Git Bash)

1. **Make sure everything is on GitHub:** in your working folder, `git status` must be clean and `git push` must have been run. Anything not on GitHub **will not be included** in the source.
2. **Clone into a temporary folder**, outside your working folder:

   ```bash
   cd ~/Desktop
   git clone <repository-url> "X-Panse - Source"
   cd "X-Panse - Source"
   ```

3. **Choose the version** (the same one as the build). For the latest `main`, skip this step; for a tagged version:

   ```bash
   git checkout v1.0.0
   ```

4. **Download the large files (Git LFS):**

   ```bash
   git lfs pull
   git lfs ls-files
   ```

   In the list, `*` before the filename = complete file; `-` = pointer only (run `git lfs pull` again).

5. **DELETE everything that must not be delivered** (mandatory): the `.git` folder (history and LFS cache, very large), and everything listed as "Delete" in the table below:

   ```bash
   rm -rf .git
   ```

   Also delete anything that is not project source (for example `Builds/`, if present). Keep `Assets/`, `Packages/`, `ProjectSettings/` (+ `.gitignore`, `.gitattributes`, `README`).

6. **Create the zip manually**, inside the `X-Panse - Source` folder:
   - **File Explorer:** select **all contents** of the folder (`Assets`, `Packages`, `ProjectSettings`, etc.), right-click ▸ *Compress to ZIP file* and rename it **`X-Panse - Source.zip`**; or
   - **PowerShell**, from the parent folder:

     ```powershell
     Compress-Archive -Path "X-Panse - Source\*" -DestinationPath "X-Panse - Source.zip" -Force
     ```

7. **Verify** (below), delete the temporary folder and **submit** on Moodle with `X-Panse - Build.zip`.

## If you already have a clean working folder (alternative)

You can prepare your own folder using `git clean`, but this **deletes uncommitted local files**:

```bash
git clean -xdn      # only shows what would be deleted (nothing is deleted)
git clean -xdf      # deletes everything ignored or unknown to Git (Library, Temp, Builds…)
```

Only use this after checking with `-xdn` that no work will be lost. This is why a clean clone (steps 1 to 6) is the recommended method.

## What should be included in the zip

| Keep | **Delete before zipping** |
|---|---|
| `Assets/`, `Packages/`, `ProjectSettings/` | `Library/`, `Temp/`, `Obj/`, `Logs/`, `UserSettings/` |
| `.gitignore`, `.gitattributes`, `README` | `Builds/` (the build goes in a separate zip) |
| | `.git/`, `.vs/`, `.vscode/`, `.idea/`, `*.csproj`, `*.sln` |
| | **Any documentation** in the project (`Docs/`, `Documents/`, `.obsidian/`, design or technical `.md` files): `Source.zip` contains **no documents** |

## Verify `X-Panse - Source.zip` (mandatory)

1. **Size:** the files currently in LFS total around **36 MB** (measured on 2026-11-30), so `Source.zip` should be **around 40 MB** (art and audio barely compress). Above **~100 MB** is suspicious (probably includes `Library/`).
2. **Contents:** open the zip: `Assets/`, `Packages/` and `ProjectSettings/` must exist; `.git/`, `Library/` and `Builds/` must not.
3. **Complete large files:** an `.fbx`, `.png` or `.wav` inside the zip should have its real size (KB or MB). Around **130 bytes** = an LFS pointer: repeat step 4.
4. **Final proof:** extract to another folder, open in **Unity 6000.3.10f1** (Unity Hub ▸ *Add project from disk*) and confirm it opens without errors, models and sounds appear, and `MainMenu` runs.

## Checklist

- [ ] Everything committed and pushed before starting
- [ ] Clean clone, on the same version (tag) as the build
- [ ] `git lfs pull` completed (`*` in `git lfs ls-files`)
- [ ] **Deleted** everything listed in the table (`.git`, `Library`, `Temp`, `Builds`, etc.); only `Assets`, `Packages`, `ProjectSettings` in the zip, **no documents**
- [ ] Zip created manually with the correct name
- [ ] Opens and compiles from another folder in Unity 6000.3.10f1

> `Source.zip` **does not include documentation**: neither the Game Design Document nor the Tech Document. The Obsidian vault remains **outside the repository** and is therefore outside the zip (team decision).
