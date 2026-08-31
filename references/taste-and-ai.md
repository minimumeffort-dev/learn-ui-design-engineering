# Taste, novelty, and AI-generated UI

Use this reference for aesthetic direction, generated interfaces, novelty, design-system rules, and judgement review.

## Taste is analysis plus practice

Build judgement through a repeatable loop:

1. Collect strong references from people whose work is respected in the relevant domain.
2. Study the details instead of passively using the product.
3. Describe why a choice works before reading someone else's explanation.
4. Rebuild or compare a small part in the real medium.
5. Ask for critique from someone with relevant domain judgement.
6. Write down the reason behind a rule that survives repeated review.

The gap between what you can recognize and what you can make is expected. Treat dissatisfaction as information, then practice the missing capability.

## Review without taste theater

Do not label an interface good, bad, clean, modern, delightful, or premium without identifying the observable relationship behind the judgment.

Useful explanations sound like:

- the highlight trails the pointer, so feedback arrives after intent;
- five elements compete for emphasis, so none establishes hierarchy;
- the panel scales from its own center instead of the trigger, so origin is unclear;
- the serif and warm neutral palette reproduce a familiar generated-app idiom without supporting the product's subject;
- the pressed state moves the label by one pixel, so the whole heading appears unstable.

When the reason depends on brand, audience, or context, state that dependency.

## Novelty as contrast

Use the 90-percent familiar / 10-percent novel framing only as a heuristic. The exact ratio is not a measurement.

- Spend novelty on a clear product idea, first contact, rare explanatory moment, or audience expectation.
- Keep frequent paths familiar and fast.
- Separate high-novelty moments with quieter sections so contrast can recover.
- Change one meaningful property at a time when directing attention.
- When everything is unique, hierarchy and muscle memory disappear.

Intent changes the budget. A playful creative tool can support more novelty than a finance or operations interface. New interaction grammar imposes a learning tax; earn it with a benefit that familiar controls cannot provide.

## Avoid the generic AI aesthetic

Generated UI often converges on the same unexamined bundle: warm beige surfaces, orange accents, editorial serifs, sparkles, oversized gradient headlines, glass cards, tiny thin icons, shimmering text, and controls that jump location after every state change.

These are not forbidden. They are evidence that a decision may be inherited from the model rather than the product. For each distinctive choice, ask:

- What content or brand idea does it serve?
- Does it improve hierarchy, comprehension, or action?
- Is it compatible with platform conventions and accessibility?
- Would the interface still be recognizable if the fashionable effect disappeared?

Remove decorative bundles that cannot answer those questions. Prefer a small number of product-specific motifs expressed consistently.

## Turn expertise into rules

Stable taste decisions can become design-system tokens or agent instructions when they include:

- the trigger or context;
- the preferred behavior;
- the reason;
- an exception or boundary;
- a way to verify the result.

Example:

> For keyboard-opened command surfaces, render the open state immediately. These paths are repeated frequently and the shortcut already establishes context. Verify that focus lands in the query field in the same frame and that reduced motion does not alter behavior.

Avoid rules that only encode one screenshot or personal preference. A rule should improve decisions in more than one instance without erasing product context.

## Give repeated failures names

When the same generated-design failure recurs, name it with an observable definition. A shared name such as card confetti, orphan rail, alignment drift, or effect substitution helps reviewers point to a relationship instead of repeating a vague aesthetic complaint.

Do not promote a name into guidance after one disliked result. Confirm the pattern across comparable work, state why it harms the product, and place the correction in the narrowest durable layer. Read [brand-context-and-evaluation.md](brand-context-and-evaluation.md) when the team needs a repeatable brand context or evaluation loop.

## AI needs a validation loop

Fast generation makes review more important, not less.

- Compare variants only when the comparison can answer a real question.
- Delete rejected variants; do not ship every option because they were cheap to generate.
- Test generated interactions under repetition, interruption, content extremes, and accessibility settings.
- Keep the person with product and domain context responsible for the final choice.
- Use specialized reviews for motion, accessibility, performance, and copy when the risk warrants them.
- Preserve fixed prompts, inputs, viewports, and first attempts when evaluating a guidance change. Compare matched outputs rather than judging a polished reroll against a rough baseline.

The skill amplifies domain expertise; it does not replace learning the product, platform, or audience.
