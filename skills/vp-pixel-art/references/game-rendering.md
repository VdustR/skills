# Pixel art in a game

## Agree on the scene before producing a set

Use the project's logical resolution, pixel aspect, world scale, tile size,
character height, and text sizes. Identify which layers share a grid and
which deliberately differ, such as a higher-resolution interface. Specify
whether palette and alpha limits apply to individual files, the composited
frame, or both. An asset-only delivery can document these assumptions
without requiring an engine run.

Group material colors into ramps from dark to light. Check value separation
between the player, hazards, traversable ground, and scenery. Try a grayscale
view when similar values hide a boundary. Keep the main light consistent.
If shadows form rings around every edge, reshape them around the lit planes.
Check that foreground details leave important actions visible.

## Follow a pixel from source to display

1. Inspect a native frame with the actual assets together. Compare outline
   widths and detail density. If one sprite looks unusually coarse, check
   its source grid and import scale before changing the whole scene.
2. For uniform square pixels, render at logical size and enlarge once with
   nearest-neighbor sampling at an integer scale. For example, 320 × 180
   fits 1280 × 720 at 4×. At 1366 × 768 that same scale leaves 86 columns
   and 48 rows in total. Use the project's border, extra world, or other
   fit policy. A fractional fill can give adjacent pixels different widths
   even with nearest-neighbor sampling.
3. Check actual output dimensions, device pixel ratio where relevant, and
   a lossless capture at the target viewport. Compare repeated one-pixel
   marks at the center and edges. If widths vary, inspect each resize from
   the logical buffer through the final display.
4. Pan slowly past a detailed edge. Keep simulation precision independent
   of drawing. For a snapped world, align objects relative to the same
   camera and apply any finer camera offset consistently at presentation.
   Watch for seams, crawling dither patterns, and a drifting HUD. Compare
   elapsed travel over the same interval at required refresh rates.
5. Compare a busy frame with effects off and on when possible. Inspect
   rotations, scaling, light, fades, and particles for broken silhouettes
   or extra colors. For a strict final palette, use authored poses, discrete
   light levels, or a final palette mapping as appropriate. Recheck the
   composite after blending.

Report file checks separately from observed runtime results. If the PNG
passes but a pan shimmers, isolate the first stage that changes the image
before repainting. A still capture cannot establish motion quality.

[Ming Yin's pixel art article](https://x.com/kalasoo/status/2131305734633841081)
connects asset cleanup to in-game checks.
[Godot's resolution guide](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html)
illustrates the trade-offs between integer scaling and filling a window.
