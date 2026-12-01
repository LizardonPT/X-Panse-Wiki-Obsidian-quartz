---
tags: [conventions, git]
---
# Version Control

- Git + Unity `.gitignore`; `Library/`, `Temp/`, `Logs/` are never committed to the repository.
- **Force Text** for serialization; **Visible Meta Files**.
- **Current state:** everyone commits directly to `main` (repository on GitHub, tasks in Jira).
- **Risk:** with 5 people, conflicts in scenes/prefabs are likely (Unity YAML). See [[Risks and Limitations]].
- **Proposal (to be accepted by the team):** a short-lived branch per Jira task, merge into `main`, and keep `main` always playable. If continuing to work directly on `main`: `git pull` before working, and make small, frequent commits.
- **Scenes and prefabs:** one owner at a time (notify the team in chat). Consider *Smart Merge* (UnityYAMLMerge).
- Commit messages: `[System] verb + what`, with the Jira key — e.g. `XP-123 [AI] Fix state timeout`.

- **Git LFS:** the project uses Git LFS for large files (models, textures, audio). On each computer: run `git lfs install` once; then `git pull` and `git lfs pull`.
- **Code delivery:** Git only prepares the folder (clean clone + `git lfs pull`); the zip is made manually, see [[Source Zip]].

## What is configured in the repository
**`.gitignore`** (Unity template): the following are excluded from the repository: `Library/`, `Temp/`, `Obj/`, `Logs/`, `UserSettings/`, `Build/` and `Builds/`, `MemoryCaptures/`, `Recordings/`, `.vs/`, `.vscode/`, `*.csproj`, `*.sln`, `*.log`, `*.pdb`, `*.blend1`.
- Consequence: VS Code settings (`.vscode/`) are not shared, and the `.csproj`/`.sln` files are generated locally (see [[Environment Setup]]).

**`.gitattributes`** (Unity template with LFS):
| Goes into **Git LFS** | Stays in regular git |
|---|---|
| 3D models (`.fbx`, `.blend`, `.obj`, `.ma`, `.mb`, `.max`, `.dae`, `.c4d`, `.3ds`…) | Code and shaders (`.cs`, `.shader`, `.hlsl`, `.cginc`) |
| Audio (`.wav`, `.mp3`, `.ogg`, `.aif`, `.mod`…) | Unity YAML files (`.unity`, `.prefab`, `.asset`, `.mat`, `.anim`, `.controller`, `.mixer`, `.meta`…) |
| Images (`.png`, `.jpg`, `.psd`, `.tga`, `.exr`, `.hdr`, `.tif`, `.webp`, `.gif`, `.bmp`…) | Unity JSON files (`.inputactions`, `.shadergraph`, `.asmdef`…) |
| Video (`.mp4`, `.mov`, `.avi`, `.wmv`…) | |
| Fonts (`.ttf`, `.otf`) | |
| Libraries and executables (`.dll`, `.so`, `.pdb`, `.exe`, `.apk`) | |
| Archives (`.zip`, `.rar`, `.7z`, `.tar`, `.gz`…) and `.pdf` | |

- **Unity YAML files** use `merge=unityyamlmerge` and `eol=lf` to merge scenes and prefabs.
- **`.meta` files are not stored in LFS**; they always remain in regular git.
- **Important consequence:** models, textures, audio and fonts are stored in LFS, so `git archive` **cannot** be used for `Source.zip` (it would include only pointers), see [[Source Zip]].

## Current Git LFS size (measured on 30/11/2026)
`git lfs ls-files -s` shows **43 files, all complete (`*`), about 36 MB** in total:
| Type | Approx. size |
|---|---|
| Audio (`SFX/`) | 23.3 MB (the `SFX_Engine_Loop.wav` alone is 22 MB) |
| UI (`UI/`) | 7.6 MB |
| Textures (`Art/Textures`) | 4.2 MB |
| TextMesh Pro fonts and sprites | 0.5 MB |
| FBX models (6) | 0.4 MB |
| `TutorialInfo` icon | 0.02 MB |

**GitHub quota (verified on 30/11/2026):** the account that owns the repository is on the **GitHub Free** plan, and the *Settings ▸ Billing and licensing ▸ Git LFS* page shows:
| | Used | Included |
|---|---|---|
| LFS bandwidth (per month) | 0 GB | **10 GB** |
| LFS storage | 0.8 GB | **10 GB** |

Each new clone with `git lfs pull` uses about 36 MB of bandwidth, so **about 270 clones per month** fit within the limit. The risk is **low**. The bandwidth limit resets every month.
- Usage is charged to the **repository owner's account**, and storage is **shared across all repositories** on that account (other prototypes currently use LFS as well).
- If the limit is exceeded, LFS stops downloading files and GitHub will only continue with payment.

**Content observations:**
- **Duplicate files:** `UI/FuelAndAmmo/FuelAndAmmo_Fill2.png` and `UI/OverheatingUI/combustivelmeter.png` have the **same content** (same hash `ac27ab0c1c`); LFS stores it once, but there are two assets in the project.
- **No source files for models:** only `.fbx` files are present; there are no `.blend` files in the repository. If they only exist on the artists' computers, they could be lost if a computer breaks.
- **Template clutter:** `TutorialInfo/Icons/URP.png` and the TextMesh Pro `EmojiOne.png` are not part of the game.

> [!warning] `unityyamlmerge` needs to be configured on each computer
> `.gitattributes` only **specifies** that `unityyamlmerge` should be used; the tool must be configured in each machine's `git config` (pointing to the `UnityYAMLMerge.exe` in that Unity installation). Without this, git uses its normal text merge and scenes/prefabs conflict more often. With everyone committing directly to `main`, this increases the risk (see [[Risks and Limitations]]).

> [!todo] Confirm the Jira project key, whether `unityyamlmerge` is configured on the team's computers, and whether branches will be adopted.
