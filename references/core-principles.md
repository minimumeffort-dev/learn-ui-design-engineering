# Core principles

Use this reference for every task. It is the shared decision model behind the more specialized guidance.

## Design engineering is outcome ownership

The deliverable is not a mock, component file, or animation in isolation. It is the experience that ships: behavior, appearance, accessibility, speed, browser behavior, input support, and edge cases together.

Work in the highest-fidelity medium that can answer the current question. Static exploration is useful for composition and direction; code is necessary when the question involves timing, focus, input, interruption, layout under real content, or browser behavior.

Prefer one owned outcome over a chain of artifacts that each approximate the next. When multiple people are involved, preserve a shared, runnable source of truth and make handoffs about constraints and intent rather than screenshots alone.

## Start from intent and invariants

For each interaction, write two sentences:

1. The person is trying to _do what_?
2. During that action, _what must not unexpectedly change_?

Common invariants include:

- focus remains inside a modal and returns to the opener;
- the point under the pointer remains under the pointer while zooming;
- a dragged object's initial offset from the pointer remains constant;
- content below a figure does not move when the figure changes state;
- a theme is correct at first paint, before hydration;
- a destructive preview remains reversible until release;
- a surface that looks interactive stays interactive;
- DOM order and reading order remain meaningful;
- a screen-space hit area remains usable across zoom levels.

Implementation becomes clearer when it is organized around the invariant rather than around an animation library or component API.

## Reuse learned properties

Familiar interactions carry expectations from their metaphors and platform conventions. A page swipe implies direct manipulation and interruption. A sheet implies a layer with a source and a dismissal direction. A zoom implies an anchor. A physical boundary implies damping rather than a sudden stop.

Borrow the useful property, not a decorative imitation. If the interface looks like a card but cannot be interrupted like a card in the hand, the metaphor is working against the user.

## Feedback, commitment, and cost

Separate three moments:

- **Feedback:** the interface acknowledges input immediately.
- **Threshold:** the interface has enough evidence to preview or choose a likely result.
- **Commitment:** the action becomes real.

The cost of a wrong commitment determines its timing:

- Cheap and reversible: preview or commit during the gesture when the logical position is reached.
- Destructive, private, expensive, or hard to undo: keep the gesture reversible and commit on release or explicit confirmation.
- Velocity-sensitive dismissal: consider both distance and velocity, while protecting against accidental flicks and providing an undo where appropriate.

## Frequency governs novelty

Estimate how often one person performs the action:

- Hundreds of times a day or keyboard-driven: optimize for immediacy; usually no entrance animation.
- Tens of times a day: restrained feedback, short transitions, little novelty.
- Occasional: spatial explanation and modest delight can help.
- First-run, marketing, or explanatory: more choreography may be justified, but never at the cost of comprehension, control, or accessibility.

The familiar/novel split is a heuristic, not a metric. Use novelty as contrast. If every element asks for attention, hierarchy has collapsed.

## Friction has one legitimate place

Remove friction from routine work. Add deliberate friction only when it helps someone notice or reconsider a meaningful decision. Examples include a reversible hold-to-delete or a confirmation for a high-cost action.

The timing should be asymmetric: slower while the person is deciding, fast once the system is responding or undoing an incomplete attempt.

## Craft is the accumulated invisible work

Small details compound:

- meaningful HTML and resilient navigation;
- stable layout and readable type;
- complete focus behavior;
- correct theme before first paint;
- hit areas that exceed the visible icon;
- interruption and cancellation;
- cross-browser and real-device testing;
- reduced motion and sensible performance;
- copy and status feedback for edge cases.

Do not defer these as polish. They are what makes a product hard to imitate with a superficial prompt and safe to trust in repeated use.

## Taste is a trainable review loop

Taste is not a license for unexplained preference. Train it through:

1. Exposure to strong work.
2. Analysis without immediately labeling the work good or bad.
3. Reconstruction and practice.
4. Feedback from people with relevant judgement.
5. Writing down the reason behind repeated decisions.

When a preference can be stated as a stable, useful rule with a reason, place it in the product's design system or agent guidance. When it cannot, treat it as a hypothesis and compare variants in context.

## Numbers need provenance

Classify every non-obvious value:

- **Platform or source constant:** copied from an implementation or documented convention.
- **Product token:** chosen for cohesion across this product.
- **Measured value:** derived from profiling, usability testing, or device constraints.
- **Illustrative value:** selected to make a demo or explanation legible.

Do not present an illustrative value as research or a product invariant. Preserve source links when an exact constant matters.
