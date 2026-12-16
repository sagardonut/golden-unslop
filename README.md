# Golden Unslop

**Better behavior. Deliberate design.**

Give your AI assistant a practical design process: make the interface work for people, then make every visual choice fit the product.

Golden Unslop combines **Shneiderman’s eight golden rules** with **Unslop’s nine visual passes**. Use it to build a new flow, improve an existing screen, or get an honest review before changing anything.

**[Install the skill](#install)** · [See visual examples](#visual-examples) · [Try a prompt](#use-it) · [Read the instructions](SKILL.md)

Works through Markdown instructions and supporting references. No build step or npm install is needed for the core skill.

---

## Start here

| What brings you here? | Your next step |
| --- | --- |
| “I want to try it.” | [Install for your assistant](#install) |
| “Show me the visual approach.” | [Explore four design references](#visual-examples) |
| “My UI needs work.” | [Choose a ready-to-use prompt](#use-it) |
| “What makes this different?” | [Meet the two foundations](#concept-and-how-it-was-assembled) |
| “I want to understand the process.” | [Follow the workflow](#the-workflow) |

<details>
<summary>Explore the full guide</summary>

- [Visual examples](#visual-examples)
- [Why this exists](#why-this-exists)
- [Concept and how it was assembled](#concept-and-how-it-was-assembled)
- [What the skill does](#what-the-skill-does)
- [Install](#install)
- [Use it](#use-it)
- [The workflow](#the-workflow)
- [Optional page snapshots](#optional-page-snapshots)
- [Repository map](#repository-map)
- [Scope and limitations](#scope-and-limitations)
- [Contributing and checks](#contributing-and-checks)
- [Publishing this repository](#publishing-this-repository)
- [Contributors](#contributors)
- [Credits and license](#credits-and-license)

</details>

## Visual examples

These four screens show the visual side of the method: clear hierarchy, a product-specific idea, and room for the content to breathe. **Designs by [Damir Sokolovsky (@heydamir)](https://github.com/heydamir/unslop), from Unslop, CC BY 4.0.** They are upstream references, not Golden Unslop results or before-and-after comparisons.

Click an image to inspect it at full size. Open the additional examples for different visual directions.

### A landing page that explains the product

[![Ember invoicing landing page with a paper plane made of currency symbols, invoice status labels, and a dashboard preview](references/refs/unslop-hero-after.webp)](references/refs/unslop-hero-after.webp)

**Notice:** the headline describes the job, the invoice labels connect the illustration to that job, and a product preview grounds the promise in an interface.

**Apply the idea:** choose a visual that helps explain your own product. Keep the main action easy to find and leave enough quiet space for the message.

<details>
<summary><strong>Explore an app dashboard: hierarchy and readable data</strong></summary>

[![Ember dashboard detail showing labeled navigation, a keyboard shortcut, payment cards, revenue figures, and a multiseries chart](references/refs/unslop-dashboard-after.webp)](references/refs/unslop-dashboard-after.webp)

**Notice:** navigation labels align, the search shortcut is visible, and the figures stand apart from their supporting text. Color is concentrated in the chart and plan markers.

**Apply the idea:** establish a reading order before adding detail. For an actual dashboard, also verify that chart series are identifiable and that loading, empty, and error states work; a screenshot cannot demonstrate those behaviors.

</details>

<details>
<summary><strong>Explore an editorial direction: Beacon</strong></summary>

[![Beacon incident-monitoring landing page with a blue engraved lighthouse, serif headline, and two clear calls to action](references/refs/beacon-engraving.webp)](references/refs/beacon-engraving.webp)

**Notice:** the lighthouse, blue ink, and serif headline belong to one coherent visual idea. The illustration leaves open space for the message and actions.

**Apply the idea:** carry a chosen visual language through type, imagery, and copy. Derive the subject from your product rather than borrowing the lighthouse.

</details>

<details>
<summary><strong>Explore a softer direction: Meadow</strong></summary>

[![Meadow footer with a large wordmark behind grassy hills and navigation links arranged against an open sky](references/refs/meadow-3d.webp)](references/refs/meadow-3d.webp)

**Notice:** the landscape and oversized wordmark form a memorable closing scene while the navigation stays grouped and readable above it.

**Apply the idea:** reserve expressive imagery for a place where it supports the product’s character. It does not mean every section needs a scene or decorative objects.

</details>

**The behavior layer still comes first.** Use these images to study composition, not as proof of usability or templates to copy. [Read the behavior checklist](references/golden-rules.md) and [explore the visual reference notes](references/refs.md).

## Why this exists

An interface can look polished while leaving people unsure whether a save worked. It can also handle errors correctly while looking like a generic template.

AI-assisted development makes both problems easy to miss. A prompt often describes the populated screen but leaves out loading, empty results, failed requests, keyboard behavior, and recovery. Visual decisions can drift toward repeated patterns that have little connection to the actual product.

Golden Unslop treats behavior and appearance as connected work, with a deliberate order:

> Fix the interaction structure before polishing the surfaces built on top of it.

For example, improving an orders page means checking whether a failed request preserves filters and offers recovery, whether a destructive action can be reversed, and whether completion is clear. Once those behaviors work, spacing, typography, color, and hierarchy can make the page easier to read.

## Concept and how it was assembled

The name describes the two foundations: **Golden** refers to the golden rules of interface design; **Unslop** refers to Damir Sokolovsky’s method for refining AI-generated UI.

The idea is straightforward: combine guidance about how an interface behaves with guidance about how it looks. The contribution here is the shared workflow that makes those two methods work together. This is an adaptation of credited sources; the account below explains its construction, not an undocumented development history.

### Foundation 1: interaction behavior

<a href="https://www.cs.umd.edu/~ben/goldenrules.html">
  <img src="assets/ben-shneiderman.jpg" alt="Ben Shneiderman smiling during a visit to UNC Charlotte in 2011" width="160">
</a>

**Ben Shneiderman · The eight golden rules**

Think of the person using your interface: can they tell what happened, recover from a mistake, and finish without remembering information from another screen? Shneiderman’s rules provide the starting point for those questions.

<sub>Photo: Robert Kosara, UNC Charlotte, 2011. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Ben_Shneiderman_at_UNCC_%283x4_cropped%29.jpg), [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Existing crop by Wabbuh; displayed without further editing.</sub>


[Shneiderman’s golden rules](https://www.cs.umd.edu/~ben/goldenrules.html) provide the behavioral foundation. This skill uses the shortcuts-focused formulation represented in its source material. Later formulations broaden rule 2 to universal usability and emphasize error prevention in rule 5; the wording here is not presented as a verbatim reproduction of the latest edition.

<details>
<summary>Explore the eight rules and what they mean in practice</summary>

The repository turns each rule into practical questions, common AI-output failures, and corrective actions:

| Rule used here | Practical focus |
| --- | --- |
| Consistency | Reuse components, vocabulary, and action patterns |
| Shortcuts for frequent users | Make repeated tasks efficient without removing beginner paths |
| Informative feedback | Show progress, location, and the result of actions |
| Closure | Make completion and the next step clear |
| Error handling | Prevent mistakes, explain failures, and preserve input |
| Reversal | Support undo, cancellation, and safe recovery |
| User control | Avoid surprises and make flows dismissible |
| Reduced memory load | Keep labels, choices, and needed information visible |

These are applied heuristics, not a substitute for studying real users or testing accessibility.

</details>

### Foundation 2: visual craft

[Unslop by Damir Sokolovsky](https://github.com/heydamir/unslop) supplies the visual method and adapted reference material. Its contribution is a concrete direction for the product followed by nine passes: spacing, color, icons, copy, type, layout, details, visuals, and motion.

The reference images are credited examples from Unslop. They demonstrate composition and visual treatment; they are not before-and-after results produced by Golden Unslop.

### The integration in this repository

Golden Unslop brings the two foundations together through:

- Separate behavior and visual audits, so a cosmetic improvement cannot hide an interaction problem.
- An **interaction contract** recording components, vocabulary, feedback, undo, error language, and shortcuts.
- A **state matrix** covering loading, empty results, errors, success, busy controls, overflow, and keyboard focus where applicable.
- A severity scale that puts task blockers and major friction ahead of polish.
- A two-layer implementation sequence: behavior first, visual craft second.
- Guidance for resolving tensions, such as consistent components within varied layouts and useful feedback motion within a restrained visual system.
- A brief and review loop for generating new interfaces with AI, including what to preserve during regeneration.

The original Unslop story-video workflow is intentionally not included. This package focuses on interface work and static capture.

## What the skill does

| Situation | Mode | Expected result |
| --- | --- | --- |
| Starting a new screen or flow | Build | Brief, shared components, complete flow states, then visual refinement |
| Improving an existing interface | Review and fix | Separate audits followed by scoped changes and verification |
| Requesting feedback without edits | Audit only | Findings with locations, severity, and suggested corrections |
| Reviewing an already effective interface | Light refinement or stop | Acknowledge what works and avoid unnecessary redesign |

Use it for apps, dashboards, forms, landing pages, and multi-step flows. The assistant still needs access to the relevant source files, screenshots, or running interface to make a grounded assessment.

## Install

The core skill needs no npm installation. Keep `SKILL.md`, `references/`, and `scripts/` together so relative paths continue to work. Keep `LICENSE` and the credits with redistributed copies.

Download this repository using GitHub’s **Code → Download ZIP**, then extract it, or clone it:

```bash
git clone https://github.com/sagardonut/golden-unslop.git
cd golden-unslop
```

<details>
<summary><strong>Claude Code</strong></summary>

From the extracted repository directory, copy the skill into a new personal skill folder:

```bash
mkdir -p "$HOME/.claude/skills/golden-unslop"
cp -R SKILL.md LICENSE README.md CONTRIBUTING.md references scripts assets "$HOME/.claude/skills/golden-unslop/"
```

For a project-specific installation, use `.claude/skills/golden-unslop/` inside the target project instead. If a folder already exists, review its contents before replacing files.

Invoke it with:

```text
/golden-unslop Review the checkout flow. Audit only; do not edit files.
```

See the [Claude Code skills documentation](https://code.claude.com/docs/en/skills) for discovery, scope, and environment-specific behavior.

</details>


<details>
<summary><strong>Codex</strong></summary>

Current Codex documentation lists `~/.agents/skills/` for personal skills and `.agents/skills/` for repository skills. From the extracted repository:

```bash
mkdir -p "$HOME/.agents/skills/golden-unslop"
cp -R SKILL.md LICENSE README.md CONTRIBUTING.md references scripts assets "$HOME/.agents/skills/golden-unslop/"
```

Invoke the skill by name, for example:

```text
Use $golden-unslop to review the settings page. Preserve the existing brand and functionality.
```

Use your client’s skill selector to confirm discovery. Installation paths can differ in older or managed environments; consult the [Codex skill documentation](https://developers.openai.com/codex/skills) for your setup.

</details>


<details>
<summary><strong>Other assistants</strong></summary>

For an assistant that can read files, point it to `SKILL.md` and make the referenced files available. For a chat-only tool, provide the entry point and the references relevant to your task. Automatic invocation, browser access, and script execution depend on the host; they are not guaranteed by this repository.

</details>

## Use it

Open the example closest to your task, copy it, and replace the product details with your own.

Give the assistant the actual screen or source path, the people using it, their main task, and what must stay unchanged. Explicitly say whether you want critique, implementation, or both.

<details>
<summary><strong>Review without edits</strong></summary>

```text
Use Golden Unslop to audit our orders page.
Staff use it throughout the day to find orders and update their status.
Report behavior and visual findings separately, with severity and file locations.
Do not edit files.
```

</details>


<details>
<summary><strong>Improve an existing flow</strong></summary>

```text
Use Golden Unslop to improve the account settings flow.
Preserve the logo, brand palette, features, and section order.
Check saving, validation, network failure, cancellation, and keyboard use.
Show the direction and interaction contract before implementing changes.
```

</details>


<details>
<summary><strong>Build a new interface</strong></summary>

```text
Use Golden Unslop to build a booking form in the current project.
People book one appointment on mobile; returning users repeat the same booking.
Start with a brief and reusable controls, then build the complete flow.
Include loading, unavailable slots, validation errors, and booking confirmation.
Use the existing stack and design tokens.
```

</details>


<details>
<summary><strong>Authorize implementation up front</strong></summary>

```text
Use Golden Unslop to audit and fix this dashboard.
Proceed with the necessary edits without a separate direction approval.
Keep the product branding, existing features, and accessibility conventions.
Report what changed and distinguish tested behavior from unverified behavior.
```

</details>

The skill normally pauses after presenting the direction and contract. Its instructions allow that wait to be skipped when the user has already authorized proceeding.

## The workflow

```mermaid
flowchart TD
    A[Understand the people and task] --> B[Audit behavior and appearance]
    B --> C[Agree on direction and scope]
    C --> D[Fix behavior]
    D --> E[Refine visual craft]
    E --> F[Verify the flow and report]
```

<details>
<summary>Walk through the process, step by step</summary>

1. **Inspect the real interface.** Read the rendering code and, when tools permit, inspect desktop and narrow-width renders.
2. **Understand usage.** Identify the people, main task, and frequently repeated task.
3. **Audit both layers.** Record behavioral findings and visual signs separately. Use relevant language references for RTL or CJK screens.
4. **Choose the scope.** Match the amount of change to the actual problems.
5. **Define the direction and contract.** Establish a product-specific visual direction and consistent interaction decisions.
6. **Implement behavior.** Resolve blockers and major problems across components, states, and flows.
7. **Apply visual passes.** Work through the nine passes in order, using the tokens and references as guidance.
8. **Verify and report.** Revisit the findings, exercise the flow, and explain remaining limitations.

A useful final report includes the direction, interaction contract, changes in each layer, verification performed, and suggestions left outside the agreed scope. A screenshot alone does not demonstrate that error handling or undo works.

</details>

## Optional page snapshots

[`scripts/snapshot.mjs`](scripts/snapshot.mjs) opens a URL or local HTML file in Chromium, captures the rendered DOM, embeds readable styles and eligible assets where possible, removes script elements, and writes HTML plus a viewport screenshot.

<details>
<summary>Set up snapshots, see commands, and understand capture limits</summary>

### Dependencies

Use a Node.js environment supported by your installed Playwright version. Install Playwright in the project from which you will run the command:

```bash
npm install --save-dev playwright
npx playwright install chromium
```

This dependency is only for snapshots. There is no package manifest because the skill itself is a document package. The script can resolve Playwright from the current project or its own location. It also accepts `playwright-core` when you supply an available browser.

### Commands

Run from this repository after making Playwright available, or replace the script path with the absolute path to the installed skill:

```bash
node scripts/snapshot.mjs https://example.com snapshots/original.html
node scripts/snapshot.mjs ./page.html snapshots/mobile.html "Before" --width 390 --height 844
node scripts/snapshot.mjs ./page.html snapshots/dark.html "After" --dark --width 1440 --height 810
```

| Argument | Purpose | Default |
| --- | --- | --- |
| First positional | URL or existing local HTML file | Required |
| Second positional | Output HTML path | Required |
| Third positional | Optional pass label saved in metadata | None |
| `--width` | Positive integer viewport width | `1440` |
| `--height` | Positive integer viewport height | `810` |
| `--dark` or `--light` | Requested color scheme; choose one | No preference |
| `CHROME_PATH` environment variable | Path to an existing browser executable | Auto-detection or Playwright Chromium |

An output named `snapshots/original.html` also produces `snapshots/original.live.png`. The script scrolls to encourage lazy loading, then returns to the top for the screenshot. It is a viewport capture, not a full-page image. Reusing the same output path overwrites those files.

### Capture limitations

- Captures are static editing references; JavaScript-driven application behavior is not preserved.
- Assets below 3 MB are candidates for embedding. Failed or blocked requests can remain external, so the result is not guaranteed to work offline.
- Authentication is not inherited from your normal browser profile; the script launches a new browser context.
- Pages with persistent network activity may fail the network-idle wait.
- Canvas, shadow DOM, dynamic form state, and complex embedded content may not serialize faithfully.
- Local stylesheets have a disk-reading fallback, but local image and font assets can still depend on their original paths.
- Capturing a page loads it and executes its scripts. Inspect the resulting content before sharing it, particularly if it includes private data.

</details>

## Repository map

<details>
<summary>Browse the files and what each one does</summary>

```text
golden-unslop/
├── README.md                       Public overview, setup, concepts, and usage
├── SKILL.md                        Agent entry point and combined workflow
├── LICENSE                         CC BY 4.0 license text
├── CONTRIBUTING.md                 Contribution scope and verification guidance
├── .gitignore                      Local files and generated output exclusions
├── assets/                         README portrait and source credits
├── references/
│   ├── golden-rules.md             Behavior rules, state matrix, severity scale
│   ├── working-with-ai.md          Brief template and prompt/review patterns
│   ├── visual-passes.md            Direction and nine visual passes
│   ├── signs.md                    Visual audit checklist
│   ├── tokens.md                   Spacing, color, type, radius, motion values
│   ├── visuals.md                  Image subjects, prompts, and placement
│   ├── effects.md                  Code-based visual treatments
│   ├── refs.md                     Credited visual reference index
│   ├── rtl.md                      Right-to-left interface guidance
│   ├── cjk.md                      Chinese, Japanese, and Korean guidance
│   └── refs/                       Four upstream visual reference images
└── scripts/
    └── snapshot.mjs                Optional Playwright capture utility
```

</details>

## Scope and limitations

- This is an opinionated workflow, not a guarantee of good design or compliance with an accessibility standard.
- Explicit user choices, established branding, functionality, accessibility, and platform conventions take priority over generic visual preferences.
- Browser, image-generation, and code-editing capabilities come from the host assistant. The skill does not provision them.
- A static reconstruction of a screenshot or URL is a separate artifact. It does not update the original application.
- There are no bundled application demos, automated usability evaluations, or measured claims of improved conversion or task completion.
- The four visual references are upstream examples, not evidence that this combined skill has been evaluated on those products.
- Story-video generation from the original Unslop project is outside this package.

## Contributing and checks

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution process. Useful contributions include demonstrated workflow fixes, clearer examples, language guidance, and reproducible snapshot fixes.

A basic script syntax check is:

```bash
node --check scripts/snapshot.mjs
```

Also check local Markdown links, required skill frontmatter, and attribution. For changes to browser capture, run an actual local fixture through Playwright and inspect both the HTML and screenshot. Syntax checks do not verify rendering fidelity.

## Publishing this repository

<details>
<summary>Maintainer notes: publish a fork or a fresh copy</summary>

Create an empty GitHub repository, then run the following from your local copy if it has not already been initialized. The commands below use this project’s GitHub remote:

```bash
git init -b main
git add README.md SKILL.md LICENSE CONTRIBUTING.md .gitignore references scripts assets
git diff --cached --stat
git diff --cached --check
git commit -m "Prepare Golden Unslop skill for sharing"
git remote add origin https://github.com/sagardonut/golden-unslop.git
git push -u origin main
```

For an existing Git checkout, keep its history and branch conventions; skip initialization and use its existing remote where appropriate. Review the staged changes before committing. An existing remote with commits may require reconciliation before the first push.

Suggested GitHub description:

> An AI interface design skill combining Shneiderman’s golden rules with Unslop: behavior first, visual craft second.

Suggested topics: `agent-skills`, `claude-code`, `codex`, `ui-design`, `ux-design`, `design-review`, `human-computer-interaction`.

</details>

## Contributors

Golden Unslop is maintained by [Sagar (@sagardonut)](https://github.com/sagardonut), with AI assistance from **OpenAI Codex** and **Anthropic Claude**.

| Contributor | Role |
| --- | --- |
| Sagar | Project direction and maintenance |
| OpenAI Codex | AI contributor |
| Anthropic Claude | AI contributor |

These credits acknowledge AI-assisted development. They do not imply endorsement by OpenAI or Anthropic. The original design methods and their authors are credited below.

## Credits and license

- **Ben Shneiderman:** the eight golden rules of interface design, associated with *Designing the User Interface*. See the [author’s reference page](https://www.cs.umd.edu/~ben/goldenrules.html). The existing skill also credits the Interaction Design Foundation summary as background.
- **Damir Sokolovsky (@heydamir):** [Unslop](https://github.com/heydamir/unslop), the source of the adapted visual method and credited visual references. The bundled snapshot utility is included with that adaptation.
- **Golden Unslop:** combines these foundations into the workflow, interaction contract, state-based audits, and AI briefing guidance described above. This adaptation does not imply endorsement by the source authors.

The portrait of Ben Shneiderman is a separate CC0 asset; its provenance is recorded in [assets/README.md](assets/README.md).

The skill and documentation in this repository are distributed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**; see [LICENSE](LICENSE). Retain the attribution and license notices when sharing or adapting it, link to the sources, and identify your changes. The license on this repository does not grant rights to unrelated websites captured with the snapshot utility.

---

[Back to top](#golden-unslop) · [Report an issue](https://github.com/sagardonut/golden-unslop/issues) · [Contribute](CONTRIBUTING.md)
