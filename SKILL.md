---
name: golden-unslop
description: Design and review interfaces built with AI so they both work well and look designed. Combines Shneiderman's eight golden rules of interface design (consistency, shortcuts, feedback, closure, error handling, reversal, locus of control, memory load) with the unslop method for removing the look of vibecoded, AI-generated UI. Use this skill whenever the user is designing, generating, reviewing, polishing or redesigning a screen, dashboard, app, landing page or flow with AI help, asks for UX or usability principles, a heuristic review or design critique, wants their AI-built UI to stop looking generic or "AI-made", or shows tells like purple gradients, glows, emoji labels, vague error messages, missing loading or empty states, inconsistent buttons or no undo. Use it even when the user only says "make this UI better", "review my design" or "design this page", and before generating any new interface from scratch.
license: CC-BY-4.0
metadata:
  principles: Ben Shneiderman, Eight Golden Rules of Interface Design
  visual-method: unslop by Damir Sokolovsky (@heydamir), https://github.com/heydamir/unslop
---

# Golden Unslop

This skill merges two things that belong together when an AI helps design an interface.

- **Shneiderman's eight golden rules** make the interface behave well: consistent, fast for experts, clear about what is happening, forgiving of mistakes, and light on the memory. They are in [references/golden-rules.md](references/golden-rules.md).
- **Unslop** makes the interface look like someone designed it for this product, instead of looking like the average of every template. The method is in [references/visual-passes.md](references/visual-passes.md).

AI output fails both ways at once. A model writes the happy path of one screen at a time, so it skips states, renames the same action on every page and shows `Something went wrong`. It also reaches for gradients, glows, emoji labels and shouty copy. Fixing only the look leaves a pretty screen that frustrates people. Fixing only the behavior leaves a usable screen that could belong to any product. This skill fixes behavior first and craft second, because the visual passes should land on a structure that already works.

## Credits and license

The golden rules are Ben Shneiderman's, from *Designing the User Interface*, as summarized by the Interaction Design Foundation. The visual method and its reference files are adapted from unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), https://github.com/heydamir/unslop, CC BY 4.0. This merged skill is shared under the same license, so keep these credits in any copy or adaptation.

## Scope and precedence

Preserve explicit user choices, established product branding, functionality, accessibility, and platform conventions when they conflict with generic visual guidance in this skill or its references. Match the work to the user's current scope and authorization.

## Pick the mode

| The user wants | Mode |
|---|---|
| A new screen, flow or app designed with AI | **Build**: brief first, then build in layers |
| An existing UI reviewed or improved | **Review and fix**: audit, direction, fix in layers |
| Only a critique, no edits | **Audit only**: report findings, change nothing |
| A screen that already looks designed and works | Say so plainly, list two or three small refinements with exact values, and stop |

Never change a good screen only to make it different.

## The workflow

1. **Look at the real thing.** Find the files that render the screen. If you can run it, render it and take a screenshot, at desktop width and at a narrow width. Judge what people see, not only the code. If you only have a live URL, save the page with `node scripts/snapshot.mjs <url> golden-unslop/original.html` and work on the copy. If you only have a screenshot, rebuild it as one static HTML file first. Say in the report that the result is code for whoever owns the real site.

2. **Understand the people and the task.** Write three short lines before judging anything.
   - *Who* uses this and how often.
   - *Main task*: the one thing most people come to do.
   - *Frequent task*: what daily users repeat, which decides where shortcuts matter.
   Take these from the product and the user's words. If something decisive is missing and cannot be inferred, ask one question.

3. **Run both audits.** Keep them separate so the findings stay clear.
   - **Behavior audit.** Go through the eight rules in [references/golden-rules.md](references/golden-rules.md), and fill the state matrix there. Log each finding as one line: rule number, where it lives, severity (blocker, major, minor).
   - **Slop audit.** Go through [references/signs.md](references/signs.md) and list every sign with where it lives. If the screen is in Arabic, Persian, Urdu or Hebrew, or should be, read [references/rtl.md](references/rtl.md) first. If it is Korean, Japanese or Chinese, read [references/cjk.md](references/cjk.md) first.

4. **Decide how much to change.**
   - Heavy problems in either audit: run the full process below.
   - Light problems: polish mode. Fix only what the audits found, keep the palette, type and layout, and put bigger ideas in the report as suggestions.
   - No real problems: say so and stop, as in the mode table.

5. **Write the direction and the interaction contract, then stop.** Show the audits and both pieces to the user and wait for their answer before editing. Changing the direction later means redoing everything. If you have a tool for asking questions, use it, otherwise ask in plain text. Skip the wait only if the user already said to just do it.
   - **Direction**: the five lines from the unslop method (product, character, world, moments, signature), described in [references/visual-passes.md](references/visual-passes.md). Character words like clean, modern, sleek and premium are not allowed, because they describe every template.
   - **Interaction contract**: the small set of decisions that keep behavior consistent. Write each in one line.
     - *Components*: the reusable set, such as button, input, card, row, dialog, toast, empty state.
     - *Vocabulary*: one verb per action and one term per object.
     - *Feedback*: where progress, success and errors appear.
     - *Undo policy*: which actions undo, which need a confirmation that names the loss.
     - *Error voice*: calm, says what happened and what to do, never blames.
     - *Shortcuts*: the two or three fast paths that matter for the frequent task.

6. **Fix in two layers, in order.** Finish a layer across the whole product before starting the next.
   - **Layer A, behavior.** Apply the eight rules. Do blockers first, then majors. Build or repair the shared components, then the states, then the flows. Details and fixes per rule are in the golden-rules file.
   - **Layer B, craft.** Apply the nine passes in order: spacing, color, icons, copy, type, layout, details, visuals, motion. The rules and the reasons for the order are in [references/visual-passes.md](references/visual-passes.md), and exact values in [references/tokens.md](references/tokens.md). Before the visuals pass, read [references/visuals.md](references/visuals.md) and look at [references/refs.md](references/refs.md).
   Layer A comes first because a screen whose structure will change is wasted polish. Copy sits in both layers: the error voice and vocabulary from the contract decide the words, and the copy pass then cleans tone and length.

7. **Check.** Render again and compare with both audit lists. Run the combined checklist below. Anything still on a list gets fixed. Keep to a few renders so the run stays quick.

8. **Report.** Give the direction and the contract, then a few lines per layer saying what changed, then anything you suggested but did not change, and any image prompts. Name any claim or statistic you removed because it could not be verified.

## Building from scratch with AI

When there is no screen yet, do not generate one and fix it afterward. Prevent the failures instead.

1. Write the brief: people, main task, frequent task, direction, interaction contract, tokens. A template and prompt patterns are in [references/working-with-ai.md](references/working-with-ai.md).
2. Build the component set on one review page, check it, then reuse only those components.
3. Build the main flow end to end with every state, including the completion state.
4. Add the frequent-user paths.
5. Apply the craft passes across everything.
6. Run the checklist.

If the user is prompting another AI themselves, give them the brief template and the prompt patterns from that file, and tell them to re-paste the contract whenever a screen is regenerated, since regeneration is where consistency usually breaks.

## Where the two halves pull against each other

The short version, with the full table in [references/golden-rules.md](references/golden-rules.md):

- Consistency governs components and behavior. Variation governs the rhythm of the layout.
- Remove decorative icons, but label every icon that carries navigation or an action.
- Keep motion that reports state, remove motion that only decorates.
- Show shortcuts as small muted keycaps, not extra buttons.
- Semantic colors for error and success are fine when toned into the palette and paired with text or an icon.
- Confirm completion plainly. Clarity is the reward, so no exclamation marks and no celebration emoji.

## Do not

- Do not rename the product, change what it does, or reorder its sections unless asked.
- Do not invent features, claims or data. Placeholder content that means nothing may be replaced with content that does.
- Do not replace removed decoration with new decoration, and do not swap one trend for another, such as glass, grain, neon or bento grids.
- Do not add confirmation dialogs everywhere to satisfy the reversal rule. Prefer undo for reversible actions and keep dialogs for losses that cannot be undone.
- Do not hide the rules behind jargon when talking to the user. Name the rule by its plain meaning, such as "no feedback while saving", with the rule number in brackets.
- Do not fall back to the same look for every product. The direction decides tint, type and visual, not habit.

## Combined checklist

Behavior (golden rules)

- [ ] Same action, same word and same style everywhere; one component per job
- [ ] The main task works from the keyboard; the frequent task has a fast path; long lists have search or filter
- [ ] Every action shows a response; async buttons show busy and block double submission; multi-step flows show the current step; navigation shows where you are
- [ ] Every flow ends in a completion state that says what was done and what happens next
- [ ] Errors are prevented first, then shown inline with cause and fix, with entered data kept; network and server failures are handled
- [ ] Destructive actions have undo or a confirmation that names the loss; Back keeps entered data
- [ ] Nothing moves, opens, plays or submits without the person's action; every overlay can be closed
- [ ] Icons carry labels; inputs have persistent labels; nothing needed later must be remembered from an earlier screen
- [ ] State matrix complete: loading, empty (first use and no results), validation error, network error, success, disabled, busy, focus

Craft (unslop)

- [ ] Direction written and every pass follows it
- [ ] Spacing on the 4px scale, equal things equal, icons, labels and numbers in aligned columns
- [ ] One tinted neutral ramp, three text roles, one accent with enough contrast, no hue gradients, glows or color blobs
- [ ] No emoji in the interface, one icon set at one size and stroke
- [ ] No exclamation marks, hype words, greeting headlines or unverified claims; numbers in one format with tabular figures
- [ ] Type chosen for the character, weights 400 to 600, sentence case, no italic emphasis
- [ ] Nested radii add up; charts have one accent and one clear hierarchy
- [ ] Hero or key screen has a real visual or product preview with at least one moment, never filler
- [ ] No looping or bouncy motion, one easing curve, no animated layout properties
- [ ] Right to left and CJK screens follow their reference files
- [ ] Template test: if you swapped in another product's name, would the screen still fit? If yes, push the direction harder in the copy, the visual and the signature detail

The full visual checklist is at the end of [references/visual-passes.md](references/visual-passes.md).

## Files in this skill

- [references/golden-rules.md](references/golden-rules.md): the eight rules, AI failure modes, audit questions, fixes, state matrix, severity scale
- [references/working-with-ai.md](references/working-with-ai.md): brief template, prompt patterns, build order, review loop
- [references/visual-passes.md](references/visual-passes.md): direction, nine passes, do-not list, visual checklist
- [references/signs.md](references/signs.md): the signs of slop to audit against
- [references/tokens.md](references/tokens.md): exact values for spacing, color, type, radius, motion
- [references/visuals.md](references/visuals.md), [references/refs.md](references/refs.md), [references/effects.md](references/effects.md): visual styles, finished examples, code treatments
- [references/rtl.md](references/rtl.md), [references/cjk.md](references/cjk.md): right-to-left and CJK screens
- [scripts/snapshot.mjs](scripts/snapshot.mjs): saves a live page to a local HTML file (needs Playwright and Chromium)
