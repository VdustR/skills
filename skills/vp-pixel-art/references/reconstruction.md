# Reconstructing a reference

Inspect the original at full resolution and at the target size. Keep the
source intact. Identify the features that must survive, the details that
can merge, and any allowed changes in proportions or placement. Work on a
separate native canvas. If the source already meets the grid and the task
is a local edit, preserve its existing pixels outside the edit.

## Choose a method by what the source preserves

- **Redraw** when the target is much smaller, the pose changes, or the source
  has no consistent grid. Mark landmarks and negative spaces first. For a
  tiny mug, reserve a hole for the handle before spending pixels on its rim.
- **Trace** when the contours and proportions fit the target. Align the
  reference beneath a separate pixel layer. Mark extrema, corners, and
  openings, then connect them with deliberate runs of pixels. Toggle the
  guide off often. Remove accidental double edges and adjust stair steps
  where the contour flattens or kinks. Build shadows as shapes under the
  chosen light. Drop the guide from the export.
- **Recover a grid** when repeated blocks suggest an underlying raster.
  Check the recovered cells before deciding which areas need redrawing.
  A generated concept can mix regular blocks with painted detail.

## Test a candidate grid

1. Compare repeated vertical and horizontal edges across distant regions.
   Estimate spacing and the first boundary on each axis. A crop can leave
   a partial cell at the origin. For example, edges at x = 2, 6, 10 suggest
   a four-pixel spacing with a two-pixel offset. Check both ends
   and the center with a grid overlay. If alignment drifts, try a different spacing or offset.
   Redraw uncertain regions if no single grid fits.
2. Try a small crop containing a critical feature and a background edge.
   Choose a representative existing color per cell, such as the most
   frequent interior color. Inspect ties, thin accents, and transparency
   separately. Averaging across an outline can introduce a halo.
3. Map colors to the target ramps by material and value. Apply binary
   transparency only when required. With a keyed background, check enclosed
   gaps and any foreground that shares the key color before removing it.
4. Compare the result with the source and the target dimensions. If the
   recovered grid is too dense, adapt the design to the requested grid.
   Rebuild lost features by hand. Preserve the requested output size unless
   a change is authorized.

For every method, hide the source and inspect the native result against
the intended backgrounds. Compare it again with the original and record
consequential simplifications. A handle that closes up still needs repair
even when the palette and dimensions pass.

[Pixel Snapper](https://github.com/Hugo-Dz/spritefusion-pixel-snapper)
is one example of automated grid recovery. Treat its output as a candidate.
