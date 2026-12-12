# How I Blockout DIFFERENT Body Types In Blender

- Source: https://www.youtube.com/watch?v=9OC6RLEDslc (9:14, Kenny Praise)
- Processed: 2026-12-12 from auto-captions (captions only: no UI/keymap detail)
- Areas: blockout, body types, shape language

## Core idea

Treat the body as **puzzle pieces** and block out each with simple low-poly shapes. You then
reshape the same pieces for any body type, without needing deep anatomy knowledge.

## Steps

1. Gather anatomy reference **and** reference of the target form.
2. Split the body: torso (rib cage, waist, hips), leg (upper, lower, foot), arm (upper, lower, hand).
3. Build each piece from a simple low-poly rounded cube; push/pull in sculpt mode.
4. Decide the shape language for the body type, then adjust proportions to fit it.
5. Check that pieces flow into each other (no visible stacking).

## Body types

| Type | Shape language | Notes |
| --- | --- | --- |
| Muscular | angular, sharp forms | keep sharp shapes through blockout so they read later |
| Plus-size | rounded, softened | fat mostly in belly and legs (follow reference); change proportions |
| Skinny | some angles, bony landmarks (rib cage, hips) | keep a little flesh over muscle; square up the face slightly |

## Rules of thumb

- Avoid **stacking**, **parallel lines**; use **straight vs. curve** and **thick-to-thin**.
- Low resolution at this stage on purpose: high-res invites premature detail.

## Apply when generating

- Describe the character's shape language explicitly (angular / round / bony) before details.
- In scripts, build from primitives per body segment and parent/keep them separate for later edits.
