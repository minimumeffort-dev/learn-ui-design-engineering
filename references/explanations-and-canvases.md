# Explorable explanations and canvases

Use this reference for interactive articles, data explanations, diagrams, whiteboards, editors, drawing surfaces, zooming, panning, and tools for thought.

## The figure is part of the argument

An explorable explanation should let the reader operate the idea, not decorate prose with an unrelated demo.

Start with a model that can be touched immediately, then increase complexity in steps. State where the model simplifies reality. A useful figure has:

- one clear question or invariant;
- a small set of controls with visible labels and keyboard access;
- immediate feedback;
- an observable quantity such as a trace, ratio, state label, counter, path, or before/after comparison;
- a reset or reversible path;
- stable layout while values and explanations change;
- a caption that says what to try and what to notice;
- explicit provenance for constants versus illustrative values.

Do not require the reader to infer what changed from a subtle animation alone. Slow motion, scrubbing, paired variants, and a numeric readout can turn feel into inspectable evidence.

## Build from simple to real

Introduce one relationship at a time:

1. Present the smallest working model.
2. Give the reader one useful control.
3. Visualize the internal quantity that explains the result.
4. Add real-world constraints and name each simplification.
5. End with the production implication or transferable rule.

Keep controls near the thing they affect. Preserve a working baseline when animation or advanced graphics are unavailable.

## Show context, not an oracle answer

A result without its neighborhood is hard to judge. Place outcomes in context:

- a value in its distribution;
- a code answer in a visible workflow of inputs and outputs;
- a file in the surrounding repository structure;
- a focused paragraph near related and broader concepts;
- model-generated reasoning as editable intermediate steps when trust requires inspection.

Provide a working buffer: let people compare, adjust, and revisit alternatives without restarting a conversation or losing prior state. Good tools let the person alternate between making and evaluating.

## Canvas coordinate model

Name coordinate systems explicitly:

- **Canvas/world:** the stable infinite or document space.
- **Camera:** the world position and zoom used to view it.
- **Screen:** device or viewport pixels.
- **Viewport:** the portion of world space currently visible.

Conversions should be centralized and tested. For a zoom toward the pointer:

1. Convert the pointer to world coordinates under the old camera.
2. Apply the new zoom.
3. Convert again.
4. Shift the camera by the difference so the same world point remains under the pointer.

A pan delta should be divided by zoom so the gesture feels consistent at every magnification. Document transform order; scale-then-translate and translate-then-scale are not equivalent.

## Direct manipulation invariants

### Dragging

Store the original object position and pointer origin. Compute from the total delta. A small dead zone can separate click from drag, but once crossed the object should jump to the position implied by the full delta, preserving the initial pointer offset.

Keep cancel, snapping, precision mode, and elastic constraints as transformations of that original delta.

### Rotation and selection

Hold a stable pivot for the duration of a rotation. Recomputing the average center after every step can make the selection drift and fail to return when rotated back.

### Erasing and fast movement

Pointer samples can skip over geometry. Test the segment between successive samples against shapes instead of checking only the current point. Keep the eraser margin constant in screen space by dividing by zoom. Treat deletion as a proposal until release when accidental loss would be costly.

### Ordering

Choose an ordering representation that matches the operation. Rewriting every integer index for one reorder can create unnecessary database writes, network packets, and renders. Fractional or string indexing can preserve sort order with local updates; account for precision and collaboration requirements.

## Geometry and rendering

Separate geometry from rendering. A stroke function should return points or an outline that can be tested and rendered by SVG, Canvas, or WebGL.

For pressure-sensitive drawing:

- distinguish real pressure from velocity-simulated pressure;
- expose size, thinning, smoothing, and streamline as independent concepts;
- remember that more streamline trades immediacy for stability;
- test trackpad, touch, and pen behavior separately.

For intentional imperfection, seed randomness from stable identity. Time-based randomness makes a shape flicker on every render and destroys object permanence.

## Instrument what cannot be seen

When competitor behavior or a geometry boundary is invisible, build an instrument:

- log cursors across a grid to map hover areas;
- show raw pointer samples and the computed outline;
- draw the camera coordinate under the cursor;
- display velocity and thresholds during a swipe;
- render old and new paths together;
- keep a keystroke or state-transition log during development.

Use instrumentation to learn and verify; do not expose sensitive telemetry or ship debug noise without purpose.

## Tools carry practices

A tool for thought is valuable when it carries and teaches a productive practice, not merely because it contains a novel canvas or AI model.

Ask:

- What practice does this surface make easier?
- What does it help the person notice, remember, compare, or create?
- Can the practice survive without the demo's novelty?
- Who is the practice for, and what prior conventions should be preserved?

If the answer is only "it showcases the technology," the product model is incomplete.
