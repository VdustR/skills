---
name: vp-pixel-art
description: Create, reconstruct, adapt, edit or visually review genuine pixel art on a deliberate native grid, from a brief or reference, including character sprite sheets, animation, scenes, icons, seamless textures, Wang tiles, and constrained platform styles. Use for tracing onto a grid, recovering pixel grids, enforcing palette limits, and checking in-game rendering. Exclude CSS spacing and requests for a pixelated appearance alone.
---

# Pixel artwork

Work directly on the intended pixel grid from a brief or an inspected reference. For production, keep editable source and export at the exact requested size.

## Choose the work

Use [modes and capabilities](references/modes-and-capabilities.md) to select create, reconstruct, adapt, edit or review and establish available capabilities. Image generation is optional. Honor an explicit image-first requirement; if generation is unavailable, disclose the gap and obtain a route decision before substituting direct construction. A supplied reference or an agreed brief-only route can work without image generation. Missing image observation leaves visual acceptance unverified.

Read [review gates](references/review-gates.md) for the task's acceptance contract and evidence boundaries. Brief-only creation derives criteria from the brief and declared design choices, without invented image observations.

Inspect an existing asset/source before modifying it. Record essential identity, detail roles, style, permitted adaptations, actual sizes/backgrounds and required consuming actions. Scale this contract to the task. Review mode is read-only unless fixes are requested. Preserve approved unusual styles and accepted versions.

Read the guides that apply to the requested work. Combine them as needed within the selected mode. For example, a review of an existing walk cycle in a game uses the character and rendering checks without redrawing anything.

- [Characters and sprite sheets](references/characters.md) covers proportions, poses, directions, animation, and sheet assembly.
- [Reference reconstruction](references/reconstruction.md) covers redrawing, tracing, and recovering a grid from enlarged or generated art. Skip it for direct creation from a brief.
- [Game rendering](references/game-rendering.md) covers shared scale, lighting, camera motion, and tests in the target game.
- [Tiling and Wang tiles](references/tiling-and-wang-tiles.md) covers repeating textures, edge matching, and a controlled probe.

## Establish the target

Declare native dimensions, aspect/pixel aspect, palette/alpha limits, minimum readable size, style and any animation/tile/export constraints. Distinguish a platform-inspired style from compatibility with real platform constraints. If claiming real hardware compatibility, verify the requested platform's relevant palette, tile, sprite, memory and display constraints against primary technical documentation; a palette count alone is insufficient.

Establish the artwork's visual role. For a background, judge material readability and competition with the intended foreground at actual viewing scale; more detail or contrast is not automatically better. Preserve accepted alternatives unless the user requests a replacement, and distinguish a different style from an evidenced improvement.

For new artwork, block in the silhouette and major light and dark shapes first. Spend the remaining pixels on features that identify the subject or explain its action. For a set, compare the assets side by side at their intended relative sizes before detailing them.

## Construct and inspect

Use an available pixel editor or reproducible native-grid construction. Retain editable layers or source data/code and palette as appropriate. Export the exact native dimensions; use nearest-neighbor enlargement for inspection, with no accidental smoothing or fractional resizing. Validate dimensions, allowed colors, transparency and source/export rebuild consistency where required. Apply the same grid, palette and alpha limits to every exported or edited variant. A local recolor can add a color beyond the limit, while changing a shared palette entry can alter unrelated roles; verify both the resulting palette and the unchanged region before accepting the edit.

Inspect native size as well as enlargement: silhouette, value grouping, clusters, line rhythm, identity, critical gaps and adjacent-object separation. Diagnostic silhouette/value/cluster views are conditional tools for a concrete uncertainty, not mandatory ceremony. Do not delete tiny clusters by a universal threshold: an isolated pixel may be an eye, needle or required highlight. Avoid imposing one outlining, dithering or shading style on every approved style.

Treat a new size/palette/platform as an adaptation, not an automatic resample. Reallocate pixels and rerun relevant readability checks. For animation or tiles when requested, inspect timing, continuity, seams and actual engine import behavior. Emulator/static-frame evidence is not physical-device evidence; record exactly what ran.

## Deliver and decide

Deliver editable source, native exports and only the requested previews/engine assets, with a scoped review result and evidence gaps. Apply integrated gates; fix evidenced required failures and rerun affected checks. Preserve accepted versions and reject/revert required regressions.
