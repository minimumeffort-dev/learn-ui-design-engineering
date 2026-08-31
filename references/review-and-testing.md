# Review and testing

Use this reference for audits, implementation verification, and acceptance criteria.

## Audit in layers

Review in this order so foundational failures are not hidden by aesthetic notes.

### 1. Task and structure

- Can the primary task be completed without guessing?
- Are hierarchy, labels, URLs, history, and state ownership coherent?
- Is the running interface the source of truth, or does behavior depend on an unimplemented mock assumption?

### 2. Interaction

- Does feedback start immediately?
- Are commitment and cancellation appropriate to the cost of error?
- Can gestures reverse and animations retarget?
- Do keyboard, pointer, and touch paths produce equivalent outcomes?
- Are targets large and near enough for their frequency and importance?

### 3. Motion and spatial logic

- Does every animation have a stated job?
- Is frequent or keyboard-driven work immediate?
- Do origin, direction, hierarchy, and active layers remain legible?
- Does motion survive rapid toggling without jumps?
- Does reduced motion preserve comprehension and control?

### 4. Accessibility

- Is HTML semantic before ARIA is added?
- Is focus visible, ordered, contained where needed, and restored?
- Are names, roles, values, errors, and status changes available to assistive technology?
- Is functionality independent of hover, drag, color, animation, and sound?
- Are hit areas, zoom, contrast, and reflow adequate?

### 5. Performance and resilience

- Does meaningful content paint early and remain stable?
- Are animation and input responsive on representative hardware?
- Do long content, localization, slow network, no saved state, and delayed JavaScript work?
- Do browser and device-specific paths have tested fallbacks?

### 6. Taste and product fit

- Is novelty concentrated or competing everywhere?
- Does the visual language express the product rather than a generic generated bundle?
- Are repeated decisions tokens or primitives instead of one-off values?
- Can each major aesthetic choice be explained in product context?

## Severity model

Use impact, not personal preference:

- **Critical:** prevents completion, causes data loss, creates a serious accessibility barrier, or misrepresents a high-stakes action.
- **High:** breaks a major input path, focus contract, theme initialization, or common workflow.
- **Medium:** causes repeated friction, spatial confusion, layout instability, or measurable performance loss.
- **Low:** local inconsistency or polish issue with limited task impact.
- **Observation:** taste or future opportunity that is not a defect.

## Test matrix

Choose relevant rows; do not run a ceremonial checklist with no connection to the component.

| Dimension | Minimum useful checks |
| --- | --- |
| Keyboard | Tab order, Enter/Space, Escape, arrows, shortcut context, focus return |
| Pointer | slow drag, fast flick, reversal, leaving bounds, rapid repeat |
| Touch | scroll arbitration, second finger, browser chrome, soft keyboard, overscroll |
| Motion | normal, rapid retarget, interrupted exit, reduced motion, background tab |
| Content | empty, one item, maximum count, long labels, errors, localization |
| Viewport | narrow, wide, 200% zoom, browser font-size change, container resize |
| Theme | first paint, stored theme, system theme, toggle, cross-tab if supported |
| Assistive tech | names/roles/values, dialog announcement, live feedback, reading order |
| Performance | input latency, frames during gesture, layout shift, style recalculation |
| Resilience | delayed JavaScript, unsupported enhancement, refresh, history navigation |

## Evaluate reusable design guidance

When the deliverable includes a design context, agent rule, or reusable visual primitive, test the guidance as a system rather than proofreading its prose.

1. Freeze a realistic prompt, inputs, viewport, theme, model configuration, and rubric.
2. Save the first baseline without the proposed change.
3. Generate a matched first attempt with the change; do not reroll either side unless the harness failed.
4. Use deterministic checks for mechanical failures and blind human comparison for hierarchy, composition, legibility, and product fit when practical.
5. Rerun the affected scenario after narrow edits and a broader set at milestones.
6. Track whether the targeted complaint becomes less frequent without introducing regressions elsewhere.

Keep the prompt, fixtures, configuration, guidance version, screenshots, check results, and reviewer feedback together. Passing a known-failure check does not establish overall design quality. Read [brand-context-and-evaluation.md](brand-context-and-evaluation.md) for scenario design, placement of corrections, and holdout guidance.

## Component acceptance examples

### Gesture

- Movement is visible from the first meaningful pointer delta.
- Crossing a threshold previews the result without committing a destructive action.
- Reversing before release cancels the pending action.
- Releasing below distance and velocity thresholds restores the initial state.
- Keyboard controls reach the same final states.

### Dialog

- Opening moves focus to the intended first control.
- Tab and Shift+Tab cycle inside.
- Escape and the visible close control dismiss.
- Closing restores focus to the opener.
- Background content cannot scroll or receive focus while open.
- Long content remains usable with the software keyboard and at 200% zoom.

### Theme

- Stored or system preference is correct at first content paint.
- Hydration produces no mismatch warning.
- Toggling does not smear independent color transitions.
- Native controls, images, icons, syntax, and favicon remain appropriate.

### Explorable figure

- The initial state communicates what can be manipulated.
- Every control has a visible label and keyboard path.
- The observed quantity updates with the model.
- The figure does not shift surrounding content.
- Reset is available.
- Constants and illustrative values are labeled.

## Evidence format for an audit

Use a compact table or equivalent structure:

| Priority | Finding | Observable evidence | Violated invariant | Correction | Verification |
| --- | --- | --- | --- | --- | --- |

Keep line-level code comments tight when the review surface supports them. Do not report a finding only as "feels off." Explain the behavior that creates the feeling.

## Completion note

State:

- what was tested automatically;
- what was inspected manually;
- which devices, browsers, or assistive technologies were unavailable;
- any numeric choices that remain illustrative or require product validation.
