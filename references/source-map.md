# Learn UI source map

Use this reference for citations, source provenance, or a fresh reading of Learn UI. The skill is self-contained for ordinary work and does not require network access.

## Primary source

- Site: [Learn UI](https://learn-ui.com/)
- Developer guide: [Learn UI for developers and agents](https://learn-ui.com/developers)
- Complete machine-readable text: [llms-full.txt](https://learn-ui.com/llms-full.txt)
- Page index: [llms.txt](https://learn-ui.com/llms.txt)
- OpenAPI description: [openapi.json](https://learn-ui.com/openapi.json)
- Read-only chapter API: `GET https://learn-ui.com/api/v1/chapters`
- Read-only chapter detail: `GET https://learn-ui.com/api/v1/chapters/{slug}`
- Remote MCP endpoint: `https://learn-ui.com/api/mcp`

The site states that every page is available as Markdown by appending `.md` or sending `Accept: text/markdown`. The API and MCP surface expose the chapter index, not the full prose.

This synthesis was reviewed against the live site, all nine main chapters, the appendices and developer page, 94 figure/code examples, and 26 operable figures on 2026-08-31. Treat that date as provenance, not a guarantee that the site will remain unchanged.

## Supplementary method source

The brand-context and evaluation workflow also draws on Vercel's public description of how it developed and evaluates `design.md`:

- Article: [How our agents build on-brand pages with design.md](https://vercel.com/blog/how-our-agents-build-on-brand-pages-with-design-md)
- Public guidance file: [Vercel design.md](https://vercel.com/design.md)
- Documented primitive stylesheet: [Vercel brand CSS](https://vercel.com/geist/vercel-brand.css)

These sources were reviewed on 2026-09-01. The skill transfers the separation of design judgement, reusable mechanics, deterministic checks, and evaluation harnesses. It does not import Vercel's brand, composition rules, class names, or visual prohibitions as universal guidance.

## Topic routes

### Start and mental model

- [Introduction](https://learn-ui.com/chapters/introduction)
- [A role between two rooms](https://learn-ui.com/chapters/introduction/a-role-between-two-rooms)
- [Why the details are invisible](https://learn-ui.com/chapters/introduction/why-the-details-are-invisible)
- [How to read this book](https://learn-ui.com/chapters/introduction/how-to-read-this-book)

### Interaction feel

- [Invisible details](https://learn-ui.com/chapters/invisible-details)
- [Metaphors and learned gestures](https://learn-ui.com/chapters/invisible-details/metaphors)
- [Kinetic physics and swipe gestures](https://learn-ui.com/chapters/invisible-details/kinetic-physics)
- [Responsive gestures](https://learn-ui.com/chapters/invisible-details/responsive-gestures)
- [Spatial consistency and fluid morphing](https://learn-ui.com/chapters/invisible-details/spatial-consistency)
- [Frequency and novelty](https://learn-ui.com/chapters/invisible-details/frequency-and-novelty)
- [Fitts's law](https://learn-ui.com/chapters/invisible-details/fitts-law)
- [Touch, context, and fidgetability](https://learn-ui.com/chapters/invisible-details/touch-and-context)

### Motion

- [Motion](https://learn-ui.com/chapters/motion)
- [You don't need animations](https://learn-ui.com/chapters/motion/you-dont-need-animations)
- [Easing: where the speed goes](https://learn-ui.com/chapters/motion/easing)
- [Springs and duration](https://learn-ui.com/chapters/motion/springs)
- [Practical tips](https://learn-ui.com/chapters/motion/practical-tips)
- [The magic of clip-path](https://learn-ui.com/chapters/motion/clip-path)
- [Choreography and depth](https://learn-ui.com/chapters/motion/choreography-and-depth)
- [Friction as a feature](https://learn-ui.com/chapters/motion/friction)

### Components

- [Components](https://learn-ui.com/chapters/components)
- [A toast that stacks](https://learn-ui.com/chapters/components/toast)
- [A drawer that follows the finger](https://learn-ui.com/chapters/components/drawer)
- [A command menu with pages](https://learn-ui.com/chapters/components/command-menu)
- [A modal that respects focus](https://learn-ui.com/chapters/components/modal)
- [Dark mode without the flash](https://learn-ui.com/chapters/components/dark-mode)

### Web craft

- [Craft](https://learn-ui.com/chapters/craft)
- [Coding is designing](https://learn-ui.com/chapters/craft/coding-is-designing)
- [HTML first](https://learn-ui.com/chapters/craft/html-first)
- [Sanding the interface](https://learn-ui.com/chapters/craft/sanding-ui)
- [Grids and fluid type](https://learn-ui.com/chapters/craft/grids-and-type)
- [Accessibility as craft](https://learn-ui.com/chapters/craft/accessibility)
- [Performance and reduced motion](https://learn-ui.com/chapters/craft/performance-and-reduced-motion)

### Judgement and generated UI

- [Taste](https://learn-ui.com/chapters/taste)
- [Developing taste](https://learn-ui.com/chapters/taste/developing-taste)
- [Training judgement](https://learn-ui.com/chapters/taste/training-judgement)
- [Novelty and contrast](https://learn-ui.com/chapters/taste/novelty-and-contrast)
- [The AI aesthetic](https://learn-ui.com/chapters/taste/the-ai-aesthetic)

### Explanations and tools

- [Explaining with interaction](https://learn-ui.com/chapters/explaining)
- [Explorable explanations](https://learn-ui.com/chapters/explaining/explorable-explanations)
- [Data into meaning](https://learn-ui.com/chapters/explaining/data-into-meaning)
- [Digital gardens and visual essays](https://learn-ui.com/chapters/explaining/digital-gardens)
- [Interface patterns worth knowing](https://learn-ui.com/chapters/explaining/interface-patterns)
- [Canvases and tools for thought](https://learn-ui.com/chapters/canvases)
- [Prototypes that become products](https://learn-ui.com/chapters/canvases/prototypes-to-products)
- [Drawing a perfect stroke](https://learn-ui.com/chapters/canvases/perfect-stroke)
- [The canvas meets the model](https://learn-ui.com/chapters/canvases/canvas-and-models)
- [Tools for thought as cultural practices](https://learn-ui.com/chapters/canvases/tools-for-thought)

### Practice and career

- [The career](https://learn-ui.com/chapters/career)
- [The attributes of a design engineer](https://learn-ui.com/chapters/career/attributes)
- [Where the role lives](https://learn-ui.com/chapters/career/where-the-role-lives)
- [The case for design engineers](https://learn-ui.com/chapters/career/the-case)
- [Your own site as proof](https://learn-ui.com/chapters/career/your-own-site)
- [Where to go next](https://learn-ui.com/chapters/career/where-to-go-next)

### Attribution and deeper reading

- [People](https://learn-ui.com/chapters/people)
- [Glossary](https://learn-ui.com/chapters/glossary)
- [Further reading](https://learn-ui.com/chapters/reading)

## Refresh procedure

When a task needs current source detail:

1. Fetch the chapter list and compare slugs and section counts.
2. Read the specific page as Markdown, not the whole book by default.
3. Operate the relevant live figure when behavior matters.
4. Distinguish the site's synthesis from its linked primary source.
5. If an exact number or claim will be reused, follow the page's source link and verify the primary source.
6. Update the narrow reference that changed; do not paste the book into this skill.

Example read-only requests:

```bash
curl -fsSL https://learn-ui.com/api/v1/chapters
curl -fsSL https://learn-ui.com/api/v1/chapters/motion
curl -fsSL https://learn-ui.com/chapters/motion/easing.md
```

The API publishes rate-limit headers and a stable JSON error shape. No API key is required according to the developer page.

## Attribution boundary

Learn UI synthesizes work by Rauno Freiberg, Emil Kowalski, Maggie Appleton, Bartosz Ciechanowski, Kathryn Gonzalez, Jim Nielsen, Paco Coursey, Steve Ruiz, Amelia Wattenberger, Andrew Swank, and others linked in the site. This skill paraphrases decision principles and points back to Learn UI. It does not replace the original essays, implementations, or the site's glossary.
