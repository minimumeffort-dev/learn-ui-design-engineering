# Learn UI Design Engineering skill

A portable Agent Skills package for designing, implementing, refining, and auditing interfaces that feel responsive, intentional, accessible, and structurally coherent.

The skill is an original, agent-oriented synthesis of [Learn UI](https://learn-ui.com/): nine chapters, the appendices and developer material, 94 figure/code examples, and 26 operable figures reviewed on 2026-08-31. It transfers the reasoning behind the examples rather than copying the site's visual design.

## What it covers

- direct manipulation, gesture commitment, cancellation, momentum, and pointer anchoring;
- motion purpose, frequency, easing, springs, interruption, stagger, choreography, and reduced motion;
- toasts, drawers, command menus, dialogs, and theme initialization;
- semantic HTML, progressive enhancement, focus, hit areas, screen-reader feedback, typography, layout stability, and performance;
- taste training, novelty budgets, generated-UI review, and product-specific design rules;
- brand-context translation, reader-first page composition, named failure patterns, and matched design evaluations;
- explorable explanations, observable models, canvases, drawing geometry, and tools for thought;
- a behavior-first audit and verification method.

It is instruction-only: no executable scripts, credentials, network access, or framework dependency are required. Optional links in `references/source-map.md` let an agent refresh the source material when internet access is available.

## Package layout

```text
learn-ui-design-engineering/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── core-principles.md
    ├── interaction-and-motion.md
    ├── components.md
    ├── craft-accessibility-performance.md
    ├── taste-and-ai.md
    ├── brand-context-and-evaluation.md
    ├── explanations-and-canvases.md
    ├── review-and-testing.md
    ├── example-patterns.md
    └── source-map.md
```

`SKILL.md` is the portable entrypoint. It contains only cross-agent Markdown and standard YAML frontmatter. The `agents/openai.yaml` file adds optional OpenAI UI metadata and is safely ignored by other clients.

## Compatibility model

The package follows the open [Agent Skills specification](https://agentskills.io/specification): the folder name matches the `name` field, the `SKILL.md` frontmatter starts on the first line, and conditional detail lives in `references/` for progressive disclosure.

It works in three ways:

1. **Native discovery:** install the whole folder in a client's skills directory.
2. **Linked discovery:** keep one canonical copy and symlink or link it into each client's directory.
3. **Manual fallback:** tell any file-capable agent to read `SKILL.md`, then the references it routes to, before doing the UI task.

Native discovery paths and commands evolve. The instructions below were checked against the current official [Codex skill documentation](https://developers.openai.com/codex/skills), [Claude Code skill documentation](https://docs.anthropic.com/en/docs/claude-code/skills), and [Gemini CLI skill documentation](https://geminicli.com/docs/cli/using-agent-skills/) on 2026-08-31.

## Quick start in this repository

The canonical package already lives at:

```text
.agents/skills/learn-ui-design-engineering/
```

Current Codex and Gemini CLI builds discover that shared project location. Start a new session if the skill list was initialized before the directory existed, then ask:

```text
Use the learn-ui-design-engineering skill to audit this interface. Prioritize interaction, focus, reduced motion, and layout stability, then implement the high-impact fixes and verify them.
```

For Claude Code in the same repository, either copy the package or create a project symlink:

```bash
mkdir -p .claude/skills
ln -s ../../.agents/skills/learn-ui-design-engineering \
  .claude/skills/learn-ui-design-engineering
```

If your platform or checkout does not preserve symlinks, copy the folder instead:

```bash
mkdir -p .claude/skills
cp -R .agents/skills/learn-ui-design-engineering .claude/skills/
```

## Install once for Codex, Gemini CLI, and Claude Code

On macOS or Linux, use `~/.agents/skills` as the shared canonical copy because current Codex and Gemini CLI both scan it. Then symlink Claude Code to the same folder.

From the directory that contains the downloaded `learn-ui-design-engineering` folder:

```bash
mkdir -p "$HOME/.agents/skills"
cp -R learn-ui-design-engineering "$HOME/.agents/skills/"

mkdir -p "$HOME/.claude/skills"
ln -s "$HOME/.agents/skills/learn-ui-design-engineering" \
  "$HOME/.claude/skills/learn-ui-design-engineering"
```

If the destination already exists, inspect it before replacing or linking it. Do not overwrite a modified local copy.

For Windows PowerShell, copying avoids symbolic-link permission differences:

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse ".\learn-ui-design-engineering" "$HOME\.agents\skills\"

New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse ".\learn-ui-design-engineering" "$HOME\.claude\skills\"
```

Copies can drift. Prefer a symlink, junction, or the client's link command when your environment supports one canonical source.

## Codex installation and use

Current Codex documentation lists these authoring and discovery locations:

- Project: `.agents/skills/learn-ui-design-engineering/`
- User: `$HOME/.agents/skills/learn-ui-design-engineering/`
- Administrator: `/etc/codex/skills/learn-ui-design-engineering/`

Codex scans project `.agents/skills` directories from the current working directory up to the repository root and follows symlinked skill folders.

Verify and invoke:

1. Start Codex in the project.
2. Type `$` or use `/skills` and look for `learn-ui-design-engineering`.
3. Invoke explicitly with:

   ```text
   $learn-ui-design-engineering refine the drawer interaction and test interruption, focus, touch scrolling, and reduced motion.
   ```

4. Or ask a matching UI question and let the `description` trigger the skill implicitly.

Codex detects changes automatically; restart if a new or changed skill does not appear. Some older or existing desktop installations expose personal skills under `~/.codex/skills`. If your build does not scan the documented `~/.agents/skills` path, link the same canonical folder into that legacy location and restart rather than maintaining a second copy.

The optional `agents/openai.yaml` supplies a display name, short description, and default prompt in OpenAI clients. It does not change the portable behavior.

## Claude Code installation and use

Claude Code documents these locations:

- Project: `.claude/skills/learn-ui-design-engineering/SKILL.md`
- Personal: `~/.claude/skills/learn-ui-design-engineering/SKILL.md`
- Plugin: `<plugin>/skills/learn-ui-design-engineering/SKILL.md`

Claude Code supports a skill directory that is a symlink to a canonical folder. It watches existing skill directories for `SKILL.md` changes; restart if the top-level skills directory did not exist when the session started.

Verify and invoke:

1. Start `claude` in a project.
2. Run `/skills` and confirm the skill appears.
3. Invoke directly:

   ```text
   /learn-ui-design-engineering Audit the command menu and modal. Fix keyboard, focus, spatial, and motion issues, then verify the flows.
   ```

4. Or ask a matching task and allow Claude to select it from the description.

Claude-specific dynamic-context syntax is intentionally absent, so the same `SKILL.md` remains portable.

## Gemini CLI installation and use

Gemini CLI currently discovers:

- Workspace: `.gemini/skills/` or `.agents/skills/`
- User: `~/.gemini/skills/` or `~/.agents/skills/`

You can keep this repository layout unchanged because it already uses `.agents/skills`.

To link a development copy through the interactive Gemini CLI with workspace scope:

```text
/skills link ./.agents/skills/learn-ui-design-engineering --scope workspace
```

The documented terminal form links a local folder with:

```bash
gemini skills link ./.agents/skills/learn-ui-design-engineering
```

To install directly from this repository:

```bash
gemini skills install https://github.com/minimumeffort-dev/learn-ui-design-engineering --scope workspace
```

Verify and use:

1. Run `/skills list` inside Gemini CLI.
2. Run `/skills reload` after local changes if necessary.
3. Prompt explicitly:

   ```text
   Use the learn-ui-design-engineering skill to implement this explorable figure. Keep the model observable, keyboard accessible, stable in layout, and clear about sourced versus illustrative values.
   ```

Gemini CLI may ask for activation consent before granting a skill access to its resources. This package contains only readable Markdown, but review the package before accepting any third-party skill.

## Other skill-compatible agents

For Cursor, VS Code agents, GitHub Copilot, OpenCode, Windsurf, or another Agent Skills client:

1. Find the client's project or user skills root in its current documentation.
2. Copy or link the entire `learn-ui-design-engineering` folder one level below that root.
3. Confirm that the client discovers a file exactly named `SKILL.md`.
4. Ask the client to list skills or restart/reload discovery.
5. Invoke by name or ask a task matching the description.

Do not flatten the references into a single prompt. Progressive disclosure is part of the package: the entrypoint tells the agent which detailed file to read for the current UI problem.

## Agents without native skill support

Any agent that can read files can use the package. Put this in the task prompt or repository instructions:

```text
Before UI work, read /absolute/path/to/learn-ui-design-engineering/SKILL.md completely. Follow its routing instructions and read only the references relevant to this task. Preserve existing repository instructions and product constraints. Report which behavior you verified and what remains unverified.
```

For chat-only agents, attach `SKILL.md` plus only the relevant references. At minimum:

- always attach `core-principles.md`;
- add `interaction-and-motion.md` for behavior and animation;
- add `components.md` for the covered primitives;
- add `craft-accessibility-performance.md` for implementation;
- add `review-and-testing.md` for an audit.

## Optional live Learn UI access

The package does not require a connector, but Learn UI publishes current content for agents:

- Markdown pages by appending `.md`;
- the full book at `https://learn-ui.com/llms-full.txt`;
- a read-only OpenAPI service at `https://learn-ui.com/openapi.json`;
- a no-auth remote MCP endpoint at `https://learn-ui.com/api/mcp` with `list_chapters` and `get_chapter`.

Register the MCP endpoint only if your client supports remote HTTP MCP and you want fresh chapter discovery. The MCP tools expose the chapter index, while page Markdown contains the complete prose. Ordinary UI work should use the bundled references and avoid unnecessary network dependence.

## How to prompt the skill

Good requests name the artifact, the user goal, and the verification boundary.

### Audit

```text
Use learn-ui-design-engineering to audit the checkout drawer. Rank findings by user impact. Include keyboard, focus, swipe commitment, interruption, reduced motion, visual viewport, and first-paint behavior. Implement high-impact fixes and verify the flows.
```

### Build

```text
Use learn-ui-design-engineering to build a nested command menu with stable layout, keyboard navigation, Backspace/Escape page traversal, visible breadcrumbs, and no entrance animation on the shortcut path. Reuse the existing design system and test rapid repeated use.
```

### On-brand page system

```text
Use learn-ui-design-engineering to refine this landing page from the product's existing brand guidance, tokens, primitives, and shipped examples. Frame the reader's job first, name recurring generated-design failures, keep reusable mechanics in the design system, and verify the change with a fixed desktop and mobile comparison.
```

### Motion refinement

```text
Use learn-ui-design-engineering to refine this transition. First state its job, frequency, source, destination, and reduced-motion behavior. Prefer an interruptible transition or spring and prove it survives rapid retargeting.
```

### Explorable explanation

```text
Use learn-ui-design-engineering to turn this concept into an interactive figure. Expose one invariant, give it keyboard-accessible controls, show the internal quantity, keep the page stable, and label every numeric value as sourced, measured, product-defined, or illustrative.
```

### Canvas tool

```text
Use learn-ui-design-engineering to review pan, pointer-centered zoom, drag origin, eraser tunneling, rotation pivot, and screen-space hit areas in this canvas. Add observable tests for each invariant.
```

## Verify the installation

After installation, run a low-risk test:

```text
Use learn-ui-design-engineering to review a modal. List the focus contract, reduced-motion behavior, stacking strategy, scroll-lock risks, and a verification matrix. Do not edit files.
```

A correct activation should:

- read `core-principles.md` and the component/review references;
- lead with behavior and invariants rather than a visual redesign;
- distinguish required checks from unverified checks;
- avoid prescribing a framework change without evidence.

## Maintenance

When Learn UI changes:

1. Follow `references/source-map.md` and fetch the affected chapter Markdown.
2. Operate the changed figure if behavior is relevant.
3. Verify exact constants against the linked primary source.
4. Update the smallest affected reference.
5. Increment `metadata.version` in `SKILL.md` for a material behavioral change.
6. Re-run format validation and the sample prompts above.

When recurring product feedback changes the generated-page guidance, keep the same discipline: preserve a matched baseline, encode the accepted correction in the narrowest durable layer, increment the version for material behavioral changes, and rerun affected plus holdout scenarios.

Do not vendor `llms-full.txt` into the skill. It is large, duplicates the source, and defeats progressive disclosure.

## Attribution

This skill is based on the synthesis and interactive examples published by [Learn UI](https://learn-ui.com/), which in turn cites the original work of Rauno Freiberg, Emil Kowalski, Maggie Appleton, Bartosz Ciechanowski, Kathryn Gonzalez, Jim Nielsen, Paco Coursey, Steve Ruiz, Amelia Wattenberger, Andrew Swank, and others listed in Learn UI's [People](https://learn-ui.com/chapters/people) and [Further reading](https://learn-ui.com/chapters/reading) appendices.

Use the skill as a working guide, then follow the source map when precise attribution or current implementation detail matters.
