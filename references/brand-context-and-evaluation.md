# Brand context and repeatable evaluation

Use this reference for landing pages, reports, generated page systems, brand translation, design context files, recurring visual feedback, or repeatable design evaluations.

This workflow adapts the durable method described in Vercel's article about `design.md`. It does not import Vercel's visual rules. Preserve the current product's own identity, audience, primitives, and constraints.

## Reconstruct the environment, not a mood

An agent inside a mature product repository can learn from several kinds of evidence at once:

- product and repository instructions;
- a design or brand context document such as `DESIGN.md`;
- implemented tokens, components, styles, and interaction conventions;
- shipped pages that show how those parts are composed;
- review history that names what repeatedly succeeds or fails.

A remote prompt often loses most of that environment. Adjectives such as clean, premium, calm, or playful cannot replace it because different agents interpret them differently.

Before making visual decisions, locate the strongest available evidence and state any conflict. Prefer an implemented token or established primitive over a vague adjective. Prefer multiple shipped examples over one isolated screenshot. Treat screenshots as evidence of relationships, not as an instruction to copy pixels.

Do not turn a contained page request into an unauthorized design-system project. If durable brand context is missing, use a compact working brief for the task. Propose a maintained design context or primitive layer only when the need recurs or the user asks for it.

## Frame the reader's job before choosing a layout

Privately answer:

1. Who opens this, in what context, to do, decide, or understand what?
2. What is the strongest supported answer or next action?
3. What evidence earns that answer?
4. What uncertainty, tradeoff, or caveat changes its meaning?
5. What detail must remain available without dominating the first read?

Order the page around those answers, not around the source document or a familiar page template. The first viewport should establish the reader's question and the dominant relationship, evidence, or tool. A page may support two reading speeds:

- a quick path through identity, headings, decisive values, captions, and conclusion;
- an audit path through exact detail, assumptions, caveats, methodology, and sources.

Choose geometry before components. Put alternatives on a common basis, give primary evidence the width it needs, and let an interactive tool lead when changing inputs is the reader's main job. Compose the page as a field of relationships rather than a stack of interchangeable cards.

## Create a compact design context

When a reusable context file is in scope, keep it concise and operational. Include only decisions that change output:

- **Scope:** what kinds of interfaces or artifacts the guidance governs and what it does not.
- **Reader and task:** the audience, decision, evidence hierarchy, and trust boundaries.
- **Visual grammar:** type roles, spacing relationships, grid and alignment rules, color roles, surfaces, imagery, and motion purpose.
- **Available primitives:** exact tokens, components, classes, assets, and their intended semantics.
- **Composition rules:** how to choose hierarchy and topology from the material instead of applying one template.
- **Named failure patterns:** recurring generated defaults the team rejects, stated observably.
- **Responsive and access rules:** source order, reflow, focus, contrast, motion preferences, and content extremes.
- **Verification:** deterministic checks and human-review questions that prove the rules survived implementation.

Avoid a catalog of subjective aspirations. A useful rule names its context, desired relationship, reason, boundary, and verification method.

## Separate judgement, mechanics, and checks

Land each accepted correction in the narrowest layer that can enforce it reliably:

| Correction type | Durable home |
| --- | --- |
| Reader framing, hierarchy, composition, copy judgement, or a named anti-pattern | Design guidance |
| Repeated type, spacing, grid, component, state, or data-visualization mechanics | Tokens, components, or a documented stylesheet API |
| Observable layout, semantic, responsive, accessibility, or data-encoding failure | Deterministic check |
| Screenshot capture, fixture, viewport, or runner failure | Evaluation harness |

Keep the public primitive vocabulary bounded and documented. When the host already provides primitives, use their public API instead of reverse-engineering implementation details or inventing parallel tokens. This saves context and reduces one-off CSS. Page-specific topology may still need local composition code; it should not silently redefine shared primitives.

Do not solve every failure with more prose. If agents repeatedly invent spacing, type, or layout mechanics, constrain those mechanics in code. If a failure is mechanically observable, add a check. Keep human judgement for hierarchy, composition, meaning, and product fit.

## Name recurring generated-design failures

Names make patterns easier to recognize and discuss. Use product-relevant names and observable definitions, for example:

- **card confetti:** unrelated content is flattened into equal rounded containers;
- **metadata frosting:** pills, labels, or icons are added without helping comprehension or action;
- **hero ceremony:** the first viewport spends its space on mood before showing the central evidence or tool;
- **orphan rail:** a narrow text column leaves usable space empty beside evidence that needs width;
- **alignment drift:** equivalent roles start on different baselines or use inconsistent internal tracks;
- **effect substitution:** gradients, shadows, motion, or texture compensate for weak hierarchy or thin content.

These names are diagnostic, not universal prohibitions. Keep a pattern only when it recurs and the product context supports the correction. Do not encode one disliked screenshot as a global law.

## Run matched evaluations

Use a repeatable evaluation when guidance is intended to improve future first attempts rather than one page only.

### Establish the scenario

Freeze a realistic prompt together with its inputs, fixtures, viewport, theme, model configuration, and relevant repository state. Write a short rubric before generating. It should check:

- supplied facts and constraints survive;
- the reader's task and dominant relationship are clear;
- the targeted recurring failure is absent;
- functionality, semantics, responsiveness, and accessibility remain intact.

Save the first baseline without the proposed guidance. Do not reroll an inconvenient result unless the harness failed.

### Compare one change at a time

Generate again with the same scenario after the guidance change. Keep the model, inputs, viewport, and tooling fixed so the guidance is the meaningful variable. When practical, shuffle the outputs and review them blind.

Use deterministic checks for known mechanical failures and human review for hierarchy, composition, legibility, and brand fit. A model critique may help discover issues, but it does not replace human judgement.

For reliability claims, run multiple independent first attempts. Keep at least one holdout scenario when the guidance is broad enough to overfit. Include cases where the guidance should not apply.

### Record and learn

Store or note the prompt, inputs, configuration, guidance version, render, checks, and reviewer feedback. Track whether the same complaint becomes less frequent after the change. If it does not, diagnose the layer:

- the rule may be unclear or not loaded;
- the primitive system may be unable to express it;
- the failure may need a deterministic check;
- the correction may be overfit or placed in the wrong layer.

Rerun affected scenarios after a narrow change and broader rounds at milestones. Revert guidance that fixes one artifact while degrading others.

## Evaluate structure, not only styling

Review the first viewport, the full page, constrained widths, content extremes, and relevant themes. Ask:

- If only the first viewport were visible, what relationship, decision, or tool would the reader remember?
- With the words blurred, are hierarchy, grouping, and reading order still legible?
- Does every major section answer a new reader question?
- Does open space amplify a focal object, or expose an underfilled layout?
- Are true peers aligned and styled as peers while unequal findings receive unequal consequence?
- Can a surface, rule, pill, icon, label, effect, or paragraph be removed without losing meaning or affordance?
- Did the design context improve first-attempt quality without pushing unrelated artifacts into one template?

Passing known checks only proves that named failures stayed gone. It does not prove that the interface is well designed. Keep final changes human-reviewed.
