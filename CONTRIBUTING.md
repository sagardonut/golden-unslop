# Contributing to Golden Unslop

Contributions should make the skill easier to follow, more accurate, or more reliable in a demonstrated use case. Keep the central order: resolve interaction problems before visual refinement.

## Propose a focused change

For a workflow issue, describe the task, the relevant instruction, what the assistant did, and what should have happened. Include a small anonymized example where possible. For a snapshot issue, include the Node.js and Playwright versions, operating system, command, and a minimal HTML fixture that reproduces it.

Discuss broad changes to the design method before rewriting multiple references. Preserve explicit user choices, branding, accessibility, platform conventions, and the scope of the user's request.

## Where changes belong

- `SKILL.md`: shared workflow, mode selection, and essential constraints.
- `references/`: detailed guidance loaded only when relevant.
- `scripts/snapshot.mjs`: browser capture behavior.
- `README.md`: public explanation, installation, usage, and limitations.

Keep guidance in one primary location and link to it. Avoid adding universal rules for one isolated failure. Do not add real credentials, private screenshots, browser profiles, or captured customer data.

## Before opening a pull request

1. Check that all local Markdown links and image paths resolve.
2. Keep the `name`, `description`, license, and source attribution valid in `SKILL.md`.
3. Run `node --check scripts/snapshot.mjs` if changing JavaScript.
4. For capture changes, run a local HTML fixture with Playwright and inspect the saved HTML and screenshot. Include relevant failures such as missing assets or inaccessible stylesheets.
5. For behavior guidance, try a realistic task and report whether the assistant preserved scope and followed the intended workflow.
6. Explain the problem, resulting behavior, checks performed, and anything still unverified.

Documentation-only changes do not require installing Playwright. Do not describe a syntax check as an end-to-end browser test.

## Attribution

This project adapts Unslop by Damir Sokolovsky and applies Shneiderman's golden rules. Keep the existing credits and CC BY 4.0 notices. Identify substantive adaptations and the sources of new third-party material. Contributions are shared under the repository's [CC BY 4.0 license](LICENSE).
