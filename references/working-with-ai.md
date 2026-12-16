# Designing with an AI: how to brief it and review its output

This file is for the moments when a person is building an interface with an AI and wants it to follow design principles from the start, instead of fixing a template afterward. It also helps when Claude is the one generating and needs to keep itself honest.

Contents: why AI output drifts, the design brief, prompt patterns, the build order, the review loop, and what to do when the AI regenerates a screen.

## Why AI output drifts

A model writes each screen from the prompt in front of it. It has no memory of the buttons it wrote an hour ago, no sense of the flow around the screen, and a strong pull toward the average of every landing page and dashboard it has seen. That gives two families of failure:

- **Behavior failures.** Missing states, inconsistent components, vague errors, no undo. These are the golden rules in [golden-rules.md](golden-rules.md).
- **Look failures.** Gradients, glows, emoji labels, shouty copy, uneven spacing. These are the signs in [signs.md](signs.md).

Both come from the same cause: the model fills gaps with defaults. The fix is to remove the gaps by writing down decisions first, so the model has less to guess.

## The design brief

Write this before generating any screen, and keep it at the top of the conversation or in a file the AI reads each time. Short answers are fine.

```
Product: what it does and for whom, one sentence
People: who uses it, how often, on what device
Main task: the one thing most people come to do
Frequent task: what daily users repeat (drives shortcuts)
Direction: character (2-3 concrete words), world, moments, signature
Components: the small set that will be reused (button, input, card, row, dialog, toast, empty state)
Vocabulary: one verb per action (Save, Delete, Send), one term per object
Feedback rules: where success, progress and errors appear, and how they read
Undo policy: which actions are undoable, which need a confirmation
Error voice: calm, says what happened and what to do, never blames
Tokens: spacing scale, neutral ramp, one accent, type, radii, easing
Not allowed: gradients on surfaces, glows, emoji icons, exclamation marks, hype words
```

The Direction line comes from the unslop method in the main skill. The Components, Vocabulary, Feedback, Undo and Error lines come from the golden rules. Together they are the "interaction contract" the AI must follow on every screen.

## Prompt patterns that work

**Components first.** Ask for the component set on one page before any real screen. Review it, then say `use only these components`. This is the strongest single fix for rule 1.

**State matrix per screen.** Instead of `build the orders page`, say `build the orders page with loading, empty, no-results, error, and populated states, and show them on one review page so I can compare`. Models skip states they are not asked for.

**Flows, not screens.** Describe a task end to end: where it starts, each step, the failure at each step, and the end. Ask for the completion state explicitly. A prompt that only names screens gets screens that do not connect.

**Name the failure.** Replace `make it user friendly` with specific lines such as `every async button shows a busy state and blocks a second click` or `destructive actions use undo, not a confirm dialog`. Specific instructions are testable. Vague ones are decoration.

**Copy with constraints.** Give the vocabulary and the error voice, then ask for messages in a table: situation, message, fix action. Review the table before it goes into code.

**Ask for the audit before the edit.** `List every place this screen breaks the eight golden rules and every sign of slop, with file and line, before changing anything.` Then pick what to fix. This is the same stop-and-confirm step the main skill uses.

**One layer at a time.** Behavior first, then spacing, color, type, and so on. When everything is changed at once, the person cannot tell which change helped, and the model undoes its own work.

## Build order

1. Brief and direction.
2. Component set, reviewed on one page.
3. The main flow end to end, with all its states.
4. Secondary flows.
5. Frequent-user paths: shortcuts, bulk actions, remembered choices.
6. Visual passes from the main skill, across the whole product.
7. Final check against both checklists.

Doing visuals last matters. Polishing a screen whose structure will change is wasted work.

## The review loop

Run this after every generation, whoever wrote it:

1. Render it. Do not judge from the code alone. Use a real viewport width for desktop and a narrow one for mobile.
2. Click through the main task with a mouse, then with the keyboard.
3. Trigger the failures: empty submit, bad input, network off, slow response.
4. Try to undo, go back and cancel at each step.
5. Compare against the brief: vocabulary, components, tokens.
6. Write down findings with the severity scale from [golden-rules.md](golden-rules.md). Blockers and majors first.
7. Fix one layer, render again, repeat. Limit the loop to a few renders so it stays fast.

## When the AI regenerates a screen

Regeneration is where consistency usually dies, because the model forgets the contract. Before asking for a redo:

- Paste the brief and the component list again.
- Say what must stay: `keep the sidebar, the glossary and the token values exactly`.
- Ask for a diff of what will change, not a full rewrite, when a small change is needed.
- After the redo, re-run the review loop. A screen that passed earlier is not guaranteed to pass now.

## Signs that a person is asking an AI to do too much at once

- One prompt covers a whole app. Split it by flow.
- The prompt names a style (`modern`, `clean`, `premium`) and no decisions. These words describe every template.
- The prompt asks for delight and gives no content. Without content the model invents it, and invented content is where hype copy and fake numbers come from.
- The person keeps saying `make it pop`. Ask what should be noticed first, then make everything else quieter.
