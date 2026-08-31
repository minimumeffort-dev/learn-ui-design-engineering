# Interaction and motion

Use this reference for gestures, animation, transitions, direct manipulation, motion review, and spatial behavior.

## Motion decision sequence

Answer these questions before writing animation code:

1. What job does motion perform: feedback, continuity, origin, hierarchy, spatial explanation, progress, or rare delight?
2. How often will the same person see it, and which input triggered it?
3. What is the source, destination, and active layer?
4. Is the change continuous with input or a discrete state change?
5. Can the destination change before the motion finishes?
6. What happens with reduced motion?

If the first answer is only "it looks nice" and the path is frequent, omit the motion.

## Gesture contract

### Direct mapping

Map continuous input to continuous output from the first meaningful movement:

- drag distance to object offset;
- pinch distance to scale;
- pointer position to comparison reveal;
- scroll progress to progress indication.

A threshold decides when to commit; it should not withhold all feedback. Keep the interaction reversible until its commitment rule is satisfied.

### Compute from the origin

Store the pointer origin and the object's original state. Compute the current state as original state plus the full delta from the origin. Do not repeatedly add the latest event delta to the object's current state.

Origin-based math enables:

- a small dead zone without drift;
- cancel and restore;
- snapping and precision modes;
- elastic bounds;
- updates during scroll;
- predictable behavior with missed pointer events.

Use pointer capture where appropriate. Define touch-action deliberately. Ignore additional touches when the gesture is single-touch unless multi-touch is explicitly supported.

### Commitment rules

- Lightweight reveal or navigation preview: may trigger during the gesture once the moving elements reach a logical position.
- Destructive dismissal or erasure: keep as a proposal and commit on release.
- Swipe dismissal: distance and velocity may both be evidence. Tune velocity with real input traces, not arbitrary feel alone.
- Cancel: reversal before release should restore or choose the new target without waiting.

### Boundaries and momentum

Use damping or resistance beyond a boundary so movement decreases smoothly rather than stopping abruptly. Preserve the user's angle and momentum when they are meaningful; avoid making every gesture land with identical character.

Keep any screen-space margin, eraser radius, or hit target visually constant by accounting for zoom.

## Fitts's law as a design tool

Acquisition is easier when a target is larger and closer. Apply three levers:

- enlarge frequent or important targets, including invisible hit-area expansion;
- place actions near the pointer, trigger, or predicted point of need;
- use edges and corners when the pointer cannot overshoot them.

For equal peer actions, a radial menu can equalize distance and size and build directional muscle memory. Do not use a radial menu when labels, discoverability, or accessibility would suffer without an equivalent path.

## Spatial consistency

Direction communicates where an element lives:

- a sheet that dismisses downward should arrive from below;
- a popover should transform from its trigger, not an arbitrary center;
- an object that expands into a panel should preserve a visual connection between the two states;
- a background that remains actionable should keep its layer identity instead of being de-emphasized like inert content.

Morph when it preserves object continuity. Cut when continuity is false, misleading, or slower than the task warrants.

## Timing and easing

Treat these as starting ranges reported by the sources summarized by Learn UI, then adapt to distance, size, brand, device, and frequency:

| Interaction | Starting range |
| --- | ---: |
| Button press feedback | 100–160 ms |
| Tooltip or small popover | 125–200 ms |
| Dropdown or select | 150–250 ms |
| Modal or drawer | 200–500 ms |

Most routine UI motion should feel complete around 200–300 ms. Large travel and large surfaces may need longer. Marketing and explanatory sequences are exceptions, not defaults.

Easing guidance:

- Use an ease-out shape for most entrances and immediate responses because it moves early and settles gently.
- Use ease-in-out for movement that starts and ends on screen when both acceleration and deceleration are visible.
- Use linear timing for continuous progress or a deliberate hold indicator, not for physical movement.
- Name and reuse custom curves as tokens. Cohesion matters more than chasing one perfect curve.
- A production drawer example uses `cubic-bezier(0.32, 0.72, 0, 1)` over 500 ms because it intentionally resembles an iOS sheet; do not generalize that timing to small UI.

Do not animate from `scale(0)` for ordinary UI. Start around 0.9–0.95 so the element has a plausible shape. Button press feedback near 0.97 is usually enough; if the shrink is the first thing people notice, it is too strong.

## Springs and interruption

Use a spring when velocity continuity, direct manipulation, or retargeting matters. Think in stiffness, damping, and mass rather than a fixed duration.

- Default to little or no bounce for utility UI.
- Small bounce can suit drag dismissal, playful tools, or educational interfaces.
- Brand and context decide whether bounce feels approachable or unserious.
- A spring must settle quickly enough that it does not delay the next action.

Prefer transitions or springs for rapidly toggled state. They can retarget from the current position; keyframes tend to jump or restart when their endpoint changes.

## Choreography and stagger

Sequence layers only when order explains something: trigger proximity, hierarchy, occlusion, or which surface becomes interactive.

- Give the earliest feedback near the input origin.
- De-emphasize a covered layer before drawing content over the same space.
- Reverse the sequence when the trigger reverses.
- Avoid a container entrance followed by a second decorative entrance for every child.

For decorative stagger, roughly 30–80 ms per item is a reasonable starting range. Always inspect the total delay at the largest item count. Cap or remove stagger when the last item waits long enough to block reading or interaction. Reserve stronger stagger for first contact or rare moments.

## Clip-path

Use `clip-path` when revealing, wiping, comparing, or filling content without changing layout. It keeps the element's box stable while changing visibility and can avoid the timing mismatch of separate color and highlight animations.

Choose a simpler alternative when the reveal does not communicate anything, the shape becomes expensive to animate, or browser support and fallback requirements make it fragile. Keep content present and accessible even when visually clipped.

## Reduced motion

Reduced motion does not mean removing all state feedback.

- Remove parallax, large travel, repeated looping, bounce, and decorative choreography.
- Replace spatial movement with a short opacity change or immediate state change when continuity remains understandable.
- Keep focus, validation, progress, and essential gesture feedback available.
- Stop offscreen or background loops.
- Test the preference, do not merely add a media query and assume the result is usable.

## Performance checks

- Prefer transform and opacity for ordinary movement; use clip-path when its reveal semantics help.
- Avoid animating layout properties across large trees unless measured and justified.
- Beware inherited CSS custom properties updated every frame: they can force style recalculation through all descendants. Writing a transform directly on the moving element may be cheaper.
- Use the browser's animation and performance tools to inspect dropped frames, long tasks, layout, and paint.
- Test rapid input. An animation that looks smooth when played once may fail when retargeted five times.
