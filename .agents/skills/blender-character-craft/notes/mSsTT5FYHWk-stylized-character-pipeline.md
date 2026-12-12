# Creating Stylized 3D Characters For Animation

- Source: https://www.youtube.com/watch?v=mSsTT5FYHWk (20:32, Kenny Praise)
- Processed: 2026-12-12 from auto-captions (captions only: no UI/keymap detail)
- Areas: whole pipeline overview (concept → render), retopology, hair, UV, shading, rigging, posing

## Core idea

An end-to-end roadmap for a character that is **production-ready for rigging and animation**:
concept → sculpt → retopo → hair → UV → shading → rig/pose → light/present, iterating back often.

## Stage notes

- **Concept/reference first.** A weak start makes every later stage harder.
- **Sculpt:** blockout (proportion, silhouette, shape language) → medium forms of the face (eye
  line, brow line, forehead, planes) → small features → zoom out and judge the face as a whole →
  body refinement → clothes. Detail follows what the camera will see.
- **Clothes:** primitives + box modeling + sculpting; clean topology early; flat colors to judge
  proportion; placeholder sculpted hair.
- **File hygiene before retopo:** organize, apply transforms, no inverted scale.
- **Retopology (for deformation):** loops around eyes/mouth/nose and bending areas first, then fill.
  Arms/neck/legs are simple cylinders plus supporting loops.
- **Hair:** guide curves (eyebrows, lashes, main hair) + geometry-nodes modifiers; reuse saved node
  groups; study real hair flow from every angle.
- **UVs:** seams, tidy layout, UV checker to detect stretch; repeat for every textured object.
- **Shading:** Blender's online asset library (5.2+), a free PBR add-on for textures, reused
  personal materials, several HDRIs to preview lighting.
- **Rig + pose:** Rigify (add, align bones, generate) then pose with reference; the first pose is
  rarely final; exaggerate proportions for readability; pose carries personality.
- **Finish:** camera + lighting pass.

## Apply when generating

- If a character must animate, plan topology for deformation, not just looks.
- Offer the stage order as the plan; do not skip concept/reference.
- Treat pose as a design step with several iterations, not a one-shot.

## Gaps (not covered by captions)

Exact Rigify settings, weight painting, and any actual animation workflow are not taught here.
