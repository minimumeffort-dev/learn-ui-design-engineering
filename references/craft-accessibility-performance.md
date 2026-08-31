# Craft, accessibility, and performance

Use this reference for implementation work, semantic HTML, layout, typography, progressive enhancement, accessibility, reduced motion, and performance.

## Code is a design medium

Use the running interface to discover relationships that a static artifact cannot reveal: content reflow, focus, timing, browser defaults, pointer behavior, interruption, network delay, and assistive technology.

Change the smallest real thing that can answer the design question. When the implementation exposes a constraint, incorporate it into the design rather than forcing the original mock through at any cost.

## HTML first

Before adding client state, ask whether the interaction can be a link, form submission, details element, native control, or navigation between small HTML pages.

Navigation-based interactions can gain cross-document view transitions as progressive enhancement while retaining a working baseline in browsers without the effect. Keep URLs meaningful, preserve history behavior, and avoid duplicating server templating logic in client JavaScript when separate pages express the state more cleanly.

When naming view transitions, use valid custom identifiers and ensure names are unique in each rendered state. Treat unsupported transition APIs as a hard swap or modest crossfade, not a broken navigation.

## Sand the interaction surface

Inspect for small discontinuities:

- dead click gaps between a label and its control;
- icons whose visible area is smaller than the hit area;
- focus rings clipped by overflow;
- one-pixel shifts on press or state change;
- text or controls that reflow after hydration;
- stale hover or selected states after keyboard input;
- truncation with long translations;
- disabled states with no reason or recovery;
- status changes announced visually but not semantically.

Fix the relationship, not just the symptom. A flex gap between a radio and its label is a semantic hit-target bug; padding the label or wrapping the control is stronger than adding a click listener to empty space.

## Layout and typography

- Use `rem` for text and spacing that should respect browser font settings. Avoid overriding the root font size in ways that cancel the user's preference.
- Use `clamp()` for fluid values only when the minimum, fluid region, and maximum are intentional. Verify all three regimes.
- Use container queries when a component should respond to its allocated space rather than the window.
- Keep body text near a readable line length, roughly 60–70 characters as a starting range; adapt for language and typeface.
- Maintain a clear spacing and type rhythm. Exposed grids and visual guides are useful diagnostic tools, not a requirement for the final aesthetic.
- Keep layout stable as controls, explanations, images, and asynchronous content change. Reserve space or overlay mutually exclusive states in one grid area when appropriate.

## Accessibility patterns

### Semantic illustrations

An illustration assembled from many decorative DOM nodes may be meaningless when read piece by piece. Expose it as one image with an appropriate role and concise label, and hide the internal drawing tree from assistive technology. Keep any real interactive descendants outside the hidden tree.

### Code and copied content

- Hide decorative file and language icons.
- Give copy controls an explicit purpose.
- Announce success through a polite live region without moving focus.
- Keep line numbers out of the reading stream. Pseudo-element `content` can provide empty alternative text after a slash where supported.
- Label large code regions so a screen-reader user can understand and skip them.

### Focus

Every interactive element needs a visible `:focus-visible` treatment with sufficient contrast. A stacked box-shadow can follow the element's radius; an outline can work as well. Test overflow clipping, forced colors, high contrast, and Safari behavior.

Never remove focus styles without a replacement. Match focus order to reading order. Do not use positive tabindex to repair a structurally confusing DOM.

### Hit areas

Use approximately 44 by 44 CSS pixels as a strong target for small touch controls unless platform guidance or context requires more. The visible icon may remain smaller; expand the interactive area without overlapping adjacent targets.

### Dynamic feedback

Use live regions sparingly and with the right urgency. Do not announce continuous pointer movement or decorative counters. Ensure error, success, loading, and completion states remain understandable without color, motion, or sound.

## Performance as felt quality

- Ship meaningful content early. Layer decoration so the essential text and controls paint first.
- Prefer transform and opacity for ordinary animation. Use clip-path when it provides a meaningful reveal without layout movement.
- Stop expensive loops when hidden or offscreen.
- Avoid unnecessary client JavaScript for content and navigation the browser already handles.
- Reuse SVG symbols and other cacheable assets when the measurement shows a benefit.
- Profile on representative hardware. A smooth desktop capture does not prove a touch device will maintain frames.

Page speed, legible type, honest loading states, layout stability, and DOM order are design qualities. Report a performance regression as user impact, not merely a technical metric.

## Reduced motion

Respect `prefers-reduced-motion` from the design stage:

- remove looping ambience, parallax, strong scale, bounce, and large travel;
- keep the state change obvious through immediate replacement or a short fade;
- preserve direct gesture feedback so controls still feel connected;
- never delay access while a reduced alternative completes;
- verify focus, scroll, and layout do not change when motion is removed.

## Real-device and cross-browser checks

Test the actual risks of the component:

- iOS body scroll lock and the Visual Viewport with the keyboard;
- touch-action, pointer capture, multi-touch, and overscroll;
- Safari focus, clipping, favicon, and animation behavior;
- Chromium and Firefox navigation or view-transition fallbacks;
- browser font-size settings, zoom, and high contrast;
- screen-reader output for compound illustrations and dynamic status.

If the environment lacks a required device or assistive technology, leave a precise manual test instead of claiming completion.
