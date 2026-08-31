---
name: learn-ui-design-engineering
description: Design, implement, refine, or audit web interfaces and on-brand pages using design-engineering principles synthesized from Learn UI. Use for interaction, motion, responsive feedback, spatial behavior, component craft, accessibility, themes, performance, explorable explanations, brand-context translation, generated-UI review, or repeatable design evaluation. Do not use for backend-only work or standalone brand-strategy work with no interface deliverable.
metadata:
  source: "https://learn-ui.com/"
  version: "1.1.0"
---

# Learn UI Design Engineering

Build interfaces whose behavior survives close use. Treat design and implementation as one activity: the running interface is the design artifact, and correctness includes how it responds to intent, interruption, input modality, accessibility settings, and imperfect timing.

This skill is a portable synthesis of [Learn UI](https://learn-ui.com/), not a visual style preset. Preserve the product's brand, framework, design system, and user intent.

## Route the task

Load only the references needed for the current work:

- Read [references/core-principles.md](references/core-principles.md) for every task.
- Read [references/interaction-and-motion.md](references/interaction-and-motion.md) for gestures, animation, transitions, direct manipulation, spatial behavior, or motion review.
- Read [references/components.md](references/components.md) for toasts, drawers or sheets, command menus, dialogs, theme switching, or related primitives.
- Read [references/craft-accessibility-performance.md](references/craft-accessibility-performance.md) for implementation, semantic HTML, typography, layout, accessibility, progressive enhancement, reduced motion, or performance.
- Read [references/taste-and-ai.md](references/taste-and-ai.md) for aesthetic direction, generated UI, novelty, design-system rules, or judgement training.
- Read [references/brand-context-and-evaluation.md](references/brand-context-and-evaluation.md) for landing pages, reports, generated page systems, brand translation, design context files, recurring visual feedback, or matched design evaluations.
- Read [references/explanations-and-canvases.md](references/explanations-and-canvases.md) for interactive articles, data explanations, whiteboards, editors, drawing surfaces, zooming, panning, or tools for thought.
- Read [references/review-and-testing.md](references/review-and-testing.md) for audits, implementation verification, or acceptance criteria.
- Read [references/example-patterns.md](references/example-patterns.md) when a concrete Learn UI example would clarify a decision.
- Read [references/source-map.md](references/source-map.md) only when citations, source provenance, or a fresh reading of Learn UI is needed.

## Working method

1. Inspect the real context before proposing changes.
   - Read repository instructions and the relevant framework documentation.
   - Find existing design or brand guidance, tokens, primitives, shipped examples, interaction patterns, and accessibility conventions.
   - Treat prose guidance, reusable mechanics, and observed shipped work as different evidence. Do not reconstruct a brand from adjectives alone when stronger evidence exists.
   - Run or inspect the interface when tools allow. Do not infer behavior from a static screenshot alone.

2. Name the outcome and invariant.
   - State what the person is trying to do.
   - Name what must remain stable: focus, pointer offset, scroll position, spatial origin, selection, layout height, theme at first paint, or another observable invariant.
   - Separate functional requirements from decorative preferences.

3. Define behavior before motion.
   - Specify states, transitions, input methods, cancellation, and commit timing.
   - Make the continuous part of a gesture follow the continuous input immediately.
   - Decide what happens under rapid repetition, interruption, reversal, slow input, and failed input.

4. Build the semantic and accessible path first.
   - Prefer native HTML and navigation where they satisfy the task.
   - Preserve keyboard operation, visible focus, screen-reader semantics, logical DOM order, adequate hit areas, and a reduced-motion path.
   - Enhance rather than replace a working baseline when practical.

5. Add motion only when it has a job.
   - Motion may explain origin, destination, hierarchy, continuity, feedback, or a meaningful state change.
   - Remove motion from high-frequency and keyboard-driven paths unless it conveys information that cannot be conveyed more directly.
   - Prefer transitions or springs when the destination can change mid-flight. Use keyframes for fixed, one-shot sequences whose endpoint will not be retargeted.

6. Tune from evidence.
   - Start with existing product tokens and platform conventions.
   - Treat timing tables and numeric values in the references as starting ranges, not universal laws.
   - Record whether a number comes from a source, the product, a measurement, or an illustrative choice.
   - Put accepted corrections in the narrowest durable layer: judgement in guidance, repeated mechanics in tokens or primitives, mechanical failures in deterministic checks, and harness failures in test tooling.

7. Verify behavior, not just appearance.
   - Test keyboard, pointer, touch where relevant, rapid toggling, cancellation, reduced motion, zoom, theme initialization, content extremes, and at least one constrained viewport.
   - Use real devices for touch-sensitive behavior when available; a narrow desktop window is not equivalent.
   - If a required check cannot be run, say exactly what remains unverified.

## Decision rules

- Respond to intent, not merely events. Cheap, reversible actions may commit during a gesture; destructive or costly actions normally wait for release or explicit confirmation.
- Preserve directness. Feedback starts with the first meaningful movement; a threshold may decide commitment but must not delay all feedback.
- Preserve continuity. A moving object keeps its pointer offset, direction, momentum where appropriate, and spatial relationship to its trigger or destination.
- Preserve interruptibility. Reversal or a new target retunes the current motion instead of forcing the person to wait for an animation to finish.
- Preserve structure. Focus, scroll, layout, theme, and DOM meaning do not jump as a side effect of visual polish.
- Match frequency. The more often a path is used, the less novelty and waiting it should impose.
- Put friction before decisions, not before work. Deliberate delay can protect a destructive choice; it should not slow routine execution.
- Keep novelty legible. One intentional contrast can direct attention; many competing contrasts erase hierarchy.
- Prefer the platform grain. Links, forms, focus, history, system theme, browser font settings, and user preferences are materials to design with.
- Make invisible work observable during development. Add traces, counters, state labels, slow motion, or comparison modes when they help diagnose behavior; remove or hide diagnostic UI in production.

## Implementation boundaries

- Do not change frameworks or add a motion library solely because this skill mentions one. Use the project's existing stack unless a dependency is justified by the required behavior.
- Do not copy Learn UI's visual treatment or examples wholesale. Transfer the reasoning and adapt it to the product.
- Do not invent unsupported performance, accessibility, or timing claims. Measure when the claim matters.
- Do not make drag, hover, animation, color, or sound the only way to understand or operate essential functionality.
- Do not sacrifice platform behavior for a demo that only works in the happy path.

## Completion standard

For a build or refinement task, finish with:

- the implemented behavior;
- the invariant and design rationale;
- the verification performed across inputs and preferences;
- any remaining device, browser, or assistive-technology checks.

For an audit, report issues in user-impact order. Tie each finding to observable evidence, the violated invariant, a concrete correction, and a verification method. Avoid taste-only criticism unless the product goal makes that preference relevant.
