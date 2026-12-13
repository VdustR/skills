# Characters and sprite sheets

## Design one recognizable pose

Start with the camera angle, facing direction, and role in the scene. Distinguish
the frame dimensions from the visible body height. Leave room for motion,
hair, and carried objects at their widest reach. Match nearby characters and
the ground plane. A portrait or a single pose can stop after visual review
and the applicable export checks.

Keep identity and pose separate. Use an approved design or a sketch from the
brief for proportions, silhouette, color groups, and distinctive details.
Use a simple pose guide for balance, joints, contact points, and overlap.
Fit the guide to the character's proportions. Decide which objects travel
with the character and which belong to the scene.

For example, a courier in a 32 × 32 cell might stand 24 pixels tall. Try a
broad cap, a break between the legs, and a bright bag on the left hip.
If the face blurs at play size, simplify the features before sacrificing
the cap silhouette. Turn the character away and check whether the cap and
strap still identify the courier without visible eyes.

## Prove the movement before expanding the set

1. Choose one requested direction that exposes a hard problem, such as a
   hand crossing the bag. Mark a common origin and ground line. Sketch the
   contact and passing poses for a walk, or the preparation, action, and
   recovery for a gesture. Check that each pose reads at native size.
2. Play that sequence with the intended frame durations. Compare the last
   frame to the first for a loop, or the exit to the next state for a
   one-shot action. Test a walk with the intended travel speed so a planted
   foot stays put in world space during contact.
3. Overlay frames at the same origin. Compare stable landmarks on the torso
   before correcting jitter. Centering each frame on its opaque bounds can
   shift the body as a scarf swings. Preserve intentional head turns,
   vertical motion, and follow-through. Fix unexplained changes in volume,
   colors, or facial details before extending the sequence.
4. Carry the checked design and timing into the other requested directions.
   Recheck occlusion and the near and far limbs. Mirror individual cells
   only if handedness, markings, lighting, and action permit it. Preserve
   frame order and transform anchors with the art. For the courier, redraw
   the opposite view if a flip moves the bag to the wrong hip.

## Check the assembled sheet

Record row directions, frame order, durations, loop behavior, cell dimensions,
margins, spacing, and pivot coordinates with their origin and units. Preserve
per-frame offsets if the packer trims transparent margins. Slice the actual
export using those settings and compare each reconstructed frame with its
source at the pivot. Look for clipped extremes, swapped rows, empty frames,
and shifted contacts. When required, play the imported asset in the target
scene and check direction changes and prop alignment.

[Pixel Character Craft](https://github.com/cayden970207/nb3-pixel-character-craft/tree/e76cee264d16b56f88fd10806a818b664a6430c8)
illustrates separate design and pose references and a single-direction trial.
Its templates, model, and automatic mirroring are optional.
