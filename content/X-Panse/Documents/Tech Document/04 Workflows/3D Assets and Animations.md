---
tags: [workflow, art]
---
# Workflow — Models, Textures and Animations

Models are **made by the team** (Inês and Daniela). To avoid licensing issues, keep source files (.blend/.ma/…) in the repository or shared drive.

**Confirmed specifications:** software **Blender**, **FBX** format, **1 unit = 1 metre**, model front along the **-Y** axis while modelling. **Unity target: the ship's front faces the positive (+Z) axis.** The remaining rows in the table are proposals to confirm with the artists.

| Item | Proposed convention |
|---|---|
| Format | FBX |
| Scale | 1 unit = 1 m |
| Model front | **-Y while modelling in Blender**. The exporter converts the axes (see *Export from Blender*). **Target: +Z in Unity.** If the front does not face +Z after import, adjust the export (Forward/Up) and **do not** compensate with `invertForward` (present on the ship and camera, possibly for this reason — it should be disabled once the model is correct). |
| Pivot | Ship centre; firing points as empty children (`FiringPoint`) |
| Textures | Power of 2; sRGB for colour only; normal map marked as *Normal* |
| Import | No cameras/lights; *Read/Write* disabled (unless required for colliders) |
| Colliders | Convex Mesh (`AddMeshColliders` in the tool) |
| Layers | Set by the tool (`SetLayerRecursively`) |

Workflow: export → import into `Art/Models` → create base prefab using Game Tools → test scale and *forward* in a scene.

## Export from Blender (FBX)

`File ▸ Export ▸ FBX (.fbx)`. Settings used by the team:

**Include**
- Limit to: **Selected Objects** ✓ (Visible Objects and Active Collection disabled)
- Object Types: Empty, Camera, Lamp, Armature, Mesh, Other (all selected)
- Custom Properties: disabled

**Transform**

| Option | Value |
|---|---|
| Scale | 1.00 |
| Apply Scalings | All Local |
| Forward | -Z Forward |
| Up | Y Up |
| Apply Unit | ✓ |
| Use Space Transform | ✓ |
| Apply Transform | disabled |

**Geometry**
- Smoothing: Normals Only
- Apply Modifiers: ✓
- Export Subdivision Surface, Loose Edges, Triangulate Faces, Tangent Space: disabled
- Vertex Colors: sRGB

**Armature** *(only if the model has a skeleton)*
- Primary Bone Axis: Y · Secondary Bone Axis: X
- Armature FBX Node Type: Null
- Only Deform Bones: ✓ · Add Leaf Bones: disabled

**Animation**

> **Rule:** if the model has **no animation**, disable the *Animation* section during export.

If it does: Key All Bones ✓, NLA Strips disabled, All Actions ✓, Force Start/End Keying ✓, Sampling Rate 1.00, Simplify 1.00.

> [!tip] Quick pre-export checklist
> Only the correct objects selected · scale 1.0 and *Apply Unit* ✓ · front -Y while modelling · *Animation* disabled if there is no animation · Add Leaf Bones disabled.

> [!todo] Confirm in Unity that a ship exported with these settings faces +Z (team target) and that `invertForward` can be disabled. Consider disabling *Camera* and *Lamp* under Object Types to avoid importing unnecessary objects.
