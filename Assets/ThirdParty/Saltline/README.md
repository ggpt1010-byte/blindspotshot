# Saltline weapon models (third-party, NO LICENSE)

**Remove or replace this whole folder before any public release.**

## Origin
- Source: claude.ai public artifact "Saltline" — https://claude.ai/artifact/BGY1SztrAYcJQHSsnHHGmp
- Author: shown in the page as "Felix" (built with Claude, then hand-edited). Not our work.
- License: **none stated** (no license, copyright or open-source notice anywhere in the page).
  Treat as all rights reserved. Kept here only by the project owner's explicit choice (2026-11-14),
  isolated in this folder so it can be deleted in one step.
- Extracted 2026-11-14: the page builds the meshes procedurally in three.js r180 at runtime;
  we ran it headless, captured the view-model groups and exported them (GLTFExporter -> Blender 5.3 -> FBX).

## Files
| File | What | Size |
|---|---|---|
| Models/Saltline_pac9.fbx | "PAC-9 Longshore" rifle, 8 meshes, ~42k tris | 0.88 m long |
| Models/Saltline_pac4.fbx | "PAC-4 Bosun" pistol, 11 meshes, ~14k tris | 0.22 m long |
| Textures/Saltline_weapon_markings.png | engraving/label atlas shared by both | 2048 px |

Scale is real-world metres. Pivot is the original view-model pivot (near the grip), not the model centre.
Barrel should point +Z in Unity; if it points backwards, rotate 180° on Y in the prefab.

## What was lost in export
- The original's brushed-metal look came from a 3D noise texture injected by shader code
  (`onBeforeCompile`); glTF/FBX cannot carry that, so metal parts are flat colour.
- Muzzle flash and lens meshes (custom ShaderMaterial) were dropped.
- Materials need to be set up as URP/Lit after import (dark anodised / phosphate / polymer / tan polymer).
