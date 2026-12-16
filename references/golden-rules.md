# Shneiderman's eight golden rules, applied to AI-built interfaces

Ben Shneiderman published these rules in *Designing the User Interface*. They describe how an interface should behave so people feel in control, make fewer mistakes and recover quickly. They are about behavior and structure, not looks, which is why they pair with the visual passes in the main skill.

AI-generated interfaces fail them in predictable ways. A model builds the happy path of one screen at a time, so it tends to skip states, reinvent components between screens and hide the system's status. Each rule below has the same four parts:

- **Rule.** What it asks for.
- **Where AI output breaks it.** The usual failure.
- **Audit.** Questions to answer by reading the code and the rendered screen.
- **Fix.** What to change.

Contents: 1 Consistency, 2 Shortcuts, 3 Feedback, 4 Closure, 5 Error handling, 6 Reversal, 7 Locus of control, 8 Memory load, then the state matrix, severity scale and conflicts with the visual passes.

---

## 1. Strive for consistency

**Rule.** Similar situations get similar icons, colors, menus, calls to action and flows. Once a person learns something in one place, it works everywhere. Consistency covers wording, behavior and placement, not only appearance.

**Where AI output breaks it.** Each generated screen or component is written fresh. The same action is `Save` on one page, `Submit` on another and `Done` on a third. Primary buttons differ in radius, padding and color between pages. Icons come from two sets. Delete sits left of Cancel in one dialog and right of it in the next. Date, currency and number formats drift.

**Audit.**
- List every button label that does the same job under different words.
- Count distinct button styles, input styles and card styles. More than the design needs means drift.
- Do primary, secondary and destructive actions sit in the same position in every dialog and form?
- Is there one icon set, one date format, one currency format?
- Does the same status (paid, pending, failed) always look the same?

**Fix.** Build a small component inventory before building screens: button, input, select, card, row, dialog, toast, empty state, badge. Define each once, with variants, and reuse it. Pick one verb per action and put it in a glossary. Use design tokens from [tokens.md](tokens.md) instead of per-screen values.

---

## 2. Enable frequent users to use shortcuts

**Rule.** People who use a product daily need faster paths: keyboard shortcuts, saved defaults, bulk actions, search and jump, recent items, remembered choices. The slow path stays available for beginners.

**Where AI output breaks it.** Everything is a click path. No keyboard support beyond default tab order, no Enter to submit, no Escape to close, no bulk select, no remembered filters, forms that reset after every use, no search in long lists.

**Audit.**
- Can the main task be done without the mouse? Enter submits, Escape closes, arrows move in lists.
- Is there a way to act on many items at once in any list people manage?
- Does the product remember the last filter, sort, tab or choice?
- Is the most frequent action reachable in one step from where people start?
- In a staff or back-office tool, is there a fast path for the repeated task?

**Fix.** Add keyboard handling for submit, close and list navigation. Add search or filter to any list that can grow past a screen. Add multi-select with a bulk action bar where people process items in volume. Persist the last-used filters and defaults. Show shortcuts as quiet keycaps in the interface, which fits the unslop detail pass. Never make a shortcut the only route.

---

## 3. Offer informative feedback

**Rule.** For every action, the system answers within a reasonable time in words and visuals people understand. People always know where they are and what is happening.

**Where AI output breaks it.** Buttons that do nothing visible while a request runs, so people click twice. No loading state, so the screen is blank or frozen. Optimistic updates with no confirmation. Multi-step flows with no step indicator. No current-page marker in navigation. Status shown only by color.

**Audit.**
- Click every action. Is there a visible response within about 100 ms (pressed state) and a progress indicator for anything over about a second?
- Does each async button show a busy state and block double submission?
- In multi-step flows, can a person say which step they are on and how many remain?
- Does navigation show the current location?
- Is status expressed with text or an icon as well as color?

**Fix.** Give every interactive element hover, focus, active, disabled and busy states. Add skeletons or spinners for loading, a step indicator for sequences, and a current marker in navigation. Use toasts or inline messages for completed background actions. Write feedback in plain language that says what happened. Motion is allowed here because it explains something, which matches the unslop motion pass.

---

## 4. Design dialogue to yield closure

**Rule.** Sequences of actions have a beginning, a middle and an end. At the end, tell people it worked and what happens next, so they can let go of the task.

**Where AI output breaks it.** A form submits and the page reloads to the same state. An order is placed with no receipt, no reference number and no next step. A wizard's last step looks like any other step. Saving gives no sign that data was stored.

**Audit.**
- After each completed task, is there an explicit confirmation that names what was done?
- Does it say what happens next, such as an estimated time, an email, or where to find the result?
- Is there proof, like a reference number, receipt or summary, for anything with consequences?
- Does the interface return people to a sensible place afterward?

**Fix.** Add a completion state to every flow: a summary of what was submitted, a reference, the next step and one clear forward action. Keep the tone plain. Per unslop's copy pass, no exclamation marks or celebratory emoji.

---

## 5. Offer simple error handling

**Rule.** Prevent errors where possible. When they happen, say what went wrong in plain words and give the shortest path to fix it. Never blame the person.

**Where AI output breaks it.** The only error is `Something went wrong`. Validation runs only on submit and shows one alert for the whole form. Error codes or raw exceptions reach the screen. Required fields are not marked. Inputs accept impossible values, then the server rejects them. Network failure is not handled at all. Fatal or terminated language appears for minor problems.

**Audit.**
- Submit each form empty, with bad input, and with the network off. What appears?
- Does the message name the field, say what is wrong and say how to fix it?
- Is the field itself marked, with focus moved to the first problem?
- Are errors prevented first: input types, constraints, sensible defaults, disabled impossible choices, inline hints?
- Is the tone calm, and is severity matched to the message (inline for small, banner or dialog only for serious)?

**Fix.** Validate inline on blur and again on submit. Mark required fields up front. Write each message as cause plus fix, like `Enter a phone number with 10 digits`. Keep entered data after an error. Add a fallback for network and server failures with a retry action. Match the control to the data (date picker, stepper, constrained select) so bad input is hard to produce.

---

## 6. Permit easy reversal of actions

**Rule.** People should be able to undo actions at every scale: a single edit, a data entry, a whole sequence. Knowing mistakes can be undone makes people willing to explore.

**Where AI output breaks it.** Delete is immediate and permanent. Multi-step flows have no Back button or lose data when going back. Edits save with no undo. Destructive buttons sit next to common ones and look the same. Cancel discards everything silently.

**Audit.**
- List every destructive or hard-to-reverse action. Does each one have undo, a soft delete, or a clear confirmation that names the consequence?
- In flows, does Back keep what was entered?
- Can edits be cancelled without losing the original?
- Is a destructive action visually distinct from and spaced away from safe ones?

**Fix.** Prefer undo over confirmation dialogs for reversible things: perform the action, then show a toast with Undo. Use a confirmation that names what will be lost only for irreversible actions. Add soft delete or a trash. Keep flow state when moving back. Style destructive actions as secondary until the confirmation step.

---

## 7. Support internal locus of control

**Rule.** People should feel they are driving. The system responds to their actions and does not surprise them, take over or trap them.

**Where AI output breaks it.** Auto-playing carousels, modals that open on load, forced sign-up walls, steps that cannot be skipped or exited, auto-advancing screens, content that jumps while someone is reading, popups without a close control, settings that cannot be changed, actions that start without being asked.

**Audit.**
- Does anything move, open, play or submit without a person's action?
- Can every modal, overlay and flow be dismissed or exited?
- Does the layout stay put while loading, with no jumping content?
- Are the person's choices honored, such as theme, language, notification settings?
- Does the system behave the way a person would predict from the label?

**Fix.** Remove unrequested motion and auto-advance. Give every overlay a close control and Escape. Reserve space for async content. Make long processes cancellable. Surface settings that affect what people see. Name buttons for what they will do.

---

## 8. Reduce short-term memory load

**Rule.** People can hold only a few things in mind at once. Keep screens simple, show options instead of requiring recall, group related things and keep information visible where it is needed. Recognition beats recall.

**Where AI output breaks it.** Icon-only navigation with no labels or tooltips. A long form on one screen. Information needed in step 3 that was shown only in step 1. Dense dashboards where everything has equal weight. Unlabeled inputs that rely on placeholders, which vanish when typing starts. Codes or IDs people must remember and retype. Menus with many ungrouped items.

**Audit.**
- Is anything required to be remembered from a previous screen or step? Can it be shown again?
- Do icons have text labels, or at least tooltips with an accessible name?
- Are inputs labeled with persistent labels, not placeholders alone?
- Is there a clear hierarchy so the one thing that matters is seen first?
- Are choices grouped in small chunks, and do long lists have search or defaults?
- Where possible, are choices picked from a list instead of typed from memory?

**Fix.** Show a running summary in multi-step flows. Use persistent labels. Group and chunk. Put defaults and recent items first. Use progressive disclosure for rare options. Do not count on a magic number of items: the sources disagree on the exact limit, and the practical goal is fewer simultaneous decisions per screen.

---

## State matrix

AI builds the "data present, everything fine" state. Before calling a screen done, check that each of these exists for every screen or component that can show it:

| State | Needed for rules |
|---|---|
| Loading | 3, 7 |
| Empty, first use | 3, 8 |
| Empty, no results | 3, 5 |
| Partial or slow | 3 |
| Error: validation | 5 |
| Error: network or server | 5 |
| Success or completion | 4 |
| Disabled | 3, 5 |
| Busy or submitting | 3, 5 |
| Destructive confirmation or undo | 6 |
| Long content or overflow | 1, 8 |
| Keyboard focus | 2, 3 |

Empty and error states are good places for the unslop copy and moment passes: a specific sentence and one action beat a generic illustration.

## Severity scale for the audit

- **Blocker.** A person can lose data, get stuck or cannot complete the main task. Examples: permanent delete with no undo, a modal that cannot be closed, a form that wipes input on error.
- **Major.** The task is possible but costly or confusing. Examples: no loading state, generic error text, inconsistent action labels.
- **Minor.** Friction or polish. Examples: missing shortcut, tooltip absent on a labeled icon.

Fix blockers and majors in the interaction layer before any visual pass. Minor items can ride along with the visual passes.

## Where the golden rules and the unslop passes pull against each other

| Tension | Resolution |
|---|---|
| Consistency asks for sameness, unslop asks for varied sizes in the grid | Consistency governs components and behavior. Variation governs the rhythm of the layout. A stat card is always built the same way, but a grid mixes wide and narrow ones. |
| Reduce memory load asks for labels, unslop drops decoration and icons | Remove decorative icons, keep functional ones, and label every icon that carries navigation or an action. |
| Feedback asks for motion, unslop removes motion | Keep motion that reports state: pressed, busy, loaded, changed. Remove motion that only decorates. |
| Shortcuts add chrome, unslop wants quiet chrome | Show shortcuts as small muted keycaps in menus and tooltips, not as extra buttons. |
| Error handling asks for color, unslop limits color | Semantic colors for error and success are allowed, toned into the palette, and always paired with text or an icon. |
| Closure asks for a celebration, unslop bans hype | Confirm plainly with a summary and a next step. Clarity is the reward. |
