# Learn UI example patterns

Use this reference when a concrete example would clarify a design decision. It maps the 26 operable figures reviewed on Learn UI to the transferable lesson and a practical verification.

| Example | Transferable lesson | Verification idea |
| --- | --- | --- |
| Responding figure | Keep mutually exclusive explanations mounted in one layout slot so state changes do not shift the page. | Move through every value and watch surrounding content for layout shift. |
| Fitts's law | Target size and distance matter; edges, corners, and pointer-centered choices can reduce acquisition cost. | Compare a small distant target with an edge target and keyboard path. |
| Swipe commitment | Cheap actions may trigger during a swipe; destructive actions wait for release. | Cross the threshold, reverse, and release in both modes. |
| Responsive pinch | Continuous feedback starts before the threshold; commitment follows after. | Move slowly below threshold and confirm the surface still responds. |
| Morph versus cut | Morph only when it preserves a true object relationship and spatial origin. | Compare continuity, interruption, and reduced-motion behavior. |
| Command-menu animation cost | Repeated and keyboard-driven paths should be immediate. | Open repeatedly by button and shortcut and calculate cumulative waiting. |
| Easing explorer | Easing is where speed is allocated, not decorative syntax. | Compare equal-duration ease-in and ease-out with a linear reference. |
| Spring playground | Stiffness, damping, and mass change settling and overshoot without a fixed duration. | Compare no-overshoot and bouncy presets; interrupt both. |
| Stagger playground | Per-item delay multiplies with count. | Test the smallest and largest list; inspect when the last item becomes usable. |
| Clip-path reveal | Reveal content without changing its layout box; a moving edge can explain more than opacity. | Scrub the reveal and compare with a same-duration fade. |
| Choreographed swipe-down | Sequence layers only when order explains hierarchy and trigger proximity. | Compare choreographed and all-at-once modes, then reverse the trigger. |
| Hold to delete | Friction belongs before a costly decision and should reverse quickly when abandoned. | Press briefly, release, hold to completion, and compare with instant deletion. |
| Toast stack | Transitions retarget as new items arrive; keyframes can jump. | Add several toasts rapidly in both modes and inspect transforms. |
| Drawer with snap points | A sheet follows the finger, damps beyond bounds, and resolves by position and momentum. | Drag slowly, flick, overshoot, scroll content, and open the keyboard. |
| Command menu pages | Stable height, breadcrumbs, filtering, and Backspace/Escape make nested commands coherent. | Filter to zero/one/many results and navigate in and out by keyboard. |
| Focus-trapped modal | Focus enters, cycles, and returns; a dialog role alone is insufficient. | Tab forward/backward, escape, and compare with the trap disabled. |
| Theme flash | Theme must be known before first paint; color transitions should be disabled for the swap. | Delay hydration with stored dark preference and replay initial paint. |
| Fluid type | `clamp()` has minimum, fluid, and maximum regimes that must all be intentional. | Sweep viewport width and browser font settings through all regimes. |
| HTML view transition | Navigation can remain real HTML while view transitions progressively preserve continuity. | Disable the effect and confirm the same URL/history flow still works. |
| Focus-ring techniques | The ring must follow shape, contrast, overflow, and platform behavior. | Tab through different radii and overflow containers in Safari and high contrast. |
| Novelty ticks | One contrast directs attention; many contrasts cancel hierarchy. | Compare equal, one-emphasized, one-rotated, and all-different states. |
| Judgement comparisons | Choose before reading the rationale, then articulate the reason. | Replay at normal and slow speed and record the observed difference. |
| Gear pair | A figure should expose the relationship it teaches, not merely animate. | Change tooth counts and verify the ratio and rotation counters together. |
| Pressure-sensitive stroke | Geometry can be recomputed from the same input under different pressure and smoothing rules. | Draw once, vary thinning and streamline, and display raw versus outline points. |
| Panning and zooming canvas | Preserve the world point under the cursor and make pan speed independent of zoom. | Zoom repeatedly toward a marked point and check it remains anchored. |
| Handoff artifact field | Outcome ownership collapses redundant artifacts and keeps review in the real medium. | Compare artifact count with a runnable prototype and list what each artifact still proves. |

## What the example set has in common

Each strong figure isolates one variable or invariant, exposes the internal state, offers direct manipulation plus an accessible control, keeps the surrounding page stable, and labels whether numbers are sourced or illustrative. Use that structure when building a new explorable figure or debugging an interaction.
