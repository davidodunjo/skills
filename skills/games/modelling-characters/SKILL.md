---
name: modelling-characters
description: Use when building, fixing or reviewing a 3D character, head, body, hair or outfit in Blender or a similar tool, including rigging and toon shading.
---

Build the character from its drawings. A stylized face can't be reached by stretching a realistic one, because the wrong nose, eyelids and ears are still underneath.

Don't start without an approved front and side view that line up. If the side view is missing, the depth will be a guess. Use `designing-characters` to make it first.

## Build from scratch

Use polygon modelling from reference. Scripts may control the software, but every shape must come from the drawings. Don't start from a ready-made base, use an image-to-3D generator or join primitives together, unless I ask for it.

1. **Trace the outlines.** The side view gives the centre line of the head and body. The front view gives the width.
2. **Connect them with a light, mirrored quad mesh.** Settle the big planes before any detail.
3. **Shape the areas between the outlines on purpose.** Filling them in automatically gives a face that's right from two angles and wrong from the rest.
4. **Lay loops where things move:** eyes, lips, jaw, shoulders, elbows, fingers, hips and knees. Avoid points where many lines meet.
5. **Smooth it, then add materials and lines.**

Do the head first, with the neck attached. The jaw can't be right without the neck. Then build the body in one run.

## Keep the style

Model what the drawing shows. If the nose is two small ticks and a sharp profile, don't add nostril wings. Keep eye areas shallow, with the eyes as separate pieces. Make firm planes at the joints.

Brows, lid lines, nostrils, mouth and hatching are drawn lines. Put them on the surface. Don't carve them.

For an anime look, use hard-edged tones that respond to the light, normals edited so the shadows form clean shapes, and an outline that changes weight. Never bake in a fixed shadow to hide a bad surface.

## Look from everywhere

After each step, render the front, 30°, 45°, 60°, side and back, next to the drawings. Check the plain grey version first, because colour and outlines hide bad shapes. Name the three biggest differences, with sizes, and fix them. If two fixes fail, rebuild that area.

Finish what later work needs: a mouth that opens, ears joined to the head, clean loops, separate hair and clothes. A sealed or overlapping shortcut comes back during rigging.

Don't rig, animate or move into the game engine until the grey model and the shaded model are approved. Test the look in the engine before making more characters.

Use `running-hostile-reviews` before showing me finished work. Give the reviewer the model file as well as the renders.
