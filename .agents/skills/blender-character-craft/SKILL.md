---
name: blender-character-craft
description: Blender 3D character creation playbook distilled from the Kenny Praise (@kennysarts) YouTube channel — pipeline order, sculpting/blockout principles, topology, hair, UV, shading, rigging, posing, lighting. Use when generating or planning 3D characters, Blender scripts (bpy), character renders, or character animation work, so results follow a professional workflow.
---

# Blender Character Craft

A living playbook, written in our own words from the channel
<https://www.youtube.com/@kennysarts> (Kenny Praise, channel id `UCrVz7ar6TR_5RNrZuY8rS9Q`).
A recurring job extends it; see [LEARNING-JOB.md](LEARNING-JOB.md).
Per-video notes are in [notes/](notes/). Progress is tracked in [LEDGER.md](LEDGER.md).

**Scope honesty:** the channel is about character _sculpting and modeling_ in Blender
(blockout, faces, anatomy, hair, pipeline). Rigging, posing and motion appear only briefly.
Captions carry what is _said_, not which buttons are pressed, so this playbook holds
principles and workflow order, not exact click-paths or keymaps. Do not claim more than the notes support.

## How to use this in a session

1. Before generating or planning a 3D character (Blender script, glTF asset, character in a
   Remotion/three.js scene, a prompt for an image/video model), read the Pipeline and Principles below.
2. Follow the stage order. Do not detail a stage before the previous one reads correctly.
3. Pick the matching note in `notes/` for deeper guidance on that stage.
4. If you learn something that contradicts this file, fix the file; do not silently diverge.

## Pipeline (order matters; iterate back freely)

1. **Concept + references** — pick a concept first (existing character, photo, drawing). Gather
   references per part: face, body, clothes, hair (from side/back/all angles). Never skip.
2. **Sculpt, big → medium → small** — blockout (proportion, silhouette, major forms, shape
   language) → medium forms (eye line, brow line, forehead, facial planes) → small forms (eyes,
   nose, mouth) → zoom out and check the face works as a whole.
3. **Body** — refine the existing blockout; add only the resolution needed for clean transitions.
   Detail only what the final shot will show.
4. **Clothes/accessories** — start from primitives (cube), big shapes first, add geometry as
   needed, sculpt to refine. Use clean topology from the start to avoid redoing it later.
   Flat colors early help judge scale and compare with the reference. Placeholder hair is fine.
5. **File hygiene** — organize objects, apply transforms, check no inverted/negative scale.
6. **Retopology** — rebuild with simpler geometry so it can animate and texture. Place loops
   where the mesh deforms first (eyes, mouth, nose area, joints), then fill the gaps. Limbs are
   elongated cylinders: keep simple, add supporting loops at bends.
7. **Hair** — few guide curves define direction/flow/shape; geometry-nodes modifiers fill in the
   rest. Understanding the real hair (volume, flow) matters more than the node setup. Reuse node
   groups across projects.
8. **UVs** — mark seams, unwrap, arrange neatly and legibly on the grid; check with a UV checker
   texture for stretching.
9. **Shading/texturing** — materials from asset libraries / free PBR sources, reuse your own
   earlier materials; test several HDRIs while shading.
10. **Rig + pose** — Rigify: add the meta-rig, align bones to the character, generate. Pose with
    references (gesture, body position, head angle). Expect to iterate the pose many times;
    exaggerate proportions where it helps readability.
11. **Camera, lighting, render.**

The real process is not linear. Going back to modeling after a render is normal.

## Principles (sculpting & forms)

- **Big to small, always.** Large proportions are easy to judge and fix early.
- **Always use reference**, anatomical and design reference. Reference is the guide when anatomy knowledge is thin.
- **Puzzle pieces:** split the body into manageable parts (torso = rib cage + waist + hips; leg =
  upper + lower + foot; arm = upper + lower + hand). Adjust parts independently per body type.
- **Shape language first:** angular/sharp for muscular, round/soft for plus-size, bony landmarks
  with a thin layer of flesh for skinny. Preserve it at blockout so it reads in the final.
- **Avoid stacking:** visible intersections between blockout pieces make a sculpt look amateur;
  forms should flow into each other.
- **Avoid parallel lines** (rare in organic forms); use **straight vs. curve** contrast and
  **thick-to-thin** variation (e.g. legs).
- **Low-poly primitives for blockout** (rounded cubes) so you do not start chasing detail early.
- **Check parts as a whole:** features sculpted in isolation must be judged together.
- **Detail budget follows visibility:** unseen areas get minimal work.

## Replication-readiness (updated by the learning job)

Coverage = number of processed notes that taught the area. "Ready" means at least 3 notes
agree and the playbook has concrete steps for it.

| Area | Notes | Ready |
| --- | --- | --- |
| Concept + reference | 1 | no |
| Blockout / body types | 2 | no |
| Face sculpting | 1 | no |
| Clothes / accessories | 1 | no |
| Retopology | 1 | no |
| Hair | 1 | no |
| UV + texturing | 1 | no |
| Rigging + posing | 1 (overview only) | no |
| Lighting + presentation | 1 (overview only) | no |
| Animation / motion | 0 | no |
