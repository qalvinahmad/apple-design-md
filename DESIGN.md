# DESIGN.md

# Human Interface Design Principles

> A practical design standard derived from **Apple Human Interface Guidelines: The Apple Desktop Interface (1987)**.
>
> This document distills the source into project-level rules for designing human-computer interfaces. It is a design reference, not an official Apple specification and not a requirement to reproduce the 1987 interface literally.

## 1. Purpose

The interface exists to help people accomplish their work, not to make people learn how the computer thinks.

Design the product so that users can understand the environment, recognize available actions, act directly, see the result, recover from mistakes, and continue working without unnecessary interruption.

Human interface design starts **before implementation**, not after the product has already been built.

## 2. Source Basis

This document is based primarily on:

- *Apple Human Interface Guidelines: The Apple Desktop Interface*, Apple Computer, Inc., copyright 1987.
- The supplied Markdown transcription and PDF of the same work.

The source organizes its guidance around philosophy, standard interface elements, implementation specifications, user testing, accessibility, color, sound, selection/editing, and internationalization.

## 3. Normative Language

Use these words consistently in design reviews:

- **MUST** — required unless a documented product constraint makes it impossible.
- **SHOULD** — strong default; deviations require a clear reason.
- **MAY** — optional when it materially improves the task.
- **AVOID** — do not introduce this pattern without a specific justification.

The default rule is simple:

> Prefer a familiar, coherent, understandable solution over a clever but idiosyncratic one.

---

# 4. Core Philosophy

## 4.1 Design for the person, not the computer

Users are trying to complete tasks. They are not trying to operate a computer for its own sake.

Design around:

1. the user's goal,
2. the user's current context,
3. the objects the user is working with,
4. the actions available in that context,
5. the result the user expects.

Do not make users understand internal architecture, implementation details, or programmer-oriented terminology merely to complete ordinary tasks.

## 4.2 Assume active exploration

People learn through exploration and feedback.

Therefore:

- let users inspect and try reasonable actions;
- show what can be done;
- make consequences understandable before risky actions;
- make mistakes recoverable whenever possible;
- avoid requiring users to memorize hidden commands.

## 4.3 Give users control

The user should normally initiate and control actions.

The product MAY warn, constrain dangerous operations, or temporarily suspend interaction when necessary, but it SHOULD preserve user control whenever the operation is reasonably reversible.

## 4.4 Make the interface understandable and stable

The interface should feel like a coherent environment rather than a collection of unrelated screens.

Maintain stable reference points such as:

- navigation structures,
- window or page framing,
- recognizable controls,
- consistent terminology,
- predictable placement and behavior.

When an action is unavailable, prefer making its unavailability understandable rather than silently changing the interface structure.

---

# 5. Ten Core Design Principles

## 5.1 Real-world metaphors

Use concrete metaphors when they make a computer concept easier to understand.

Rules:

- Choose a metaphor that gives users useful expectations.
- Keep the metaphor visually and behaviorally coherent.
- Do not force a metaphor beyond the point where it remains useful.
- Visual or audio effects MAY reinforce a metaphor when they help communicate state or action.

A metaphor is successful when the user understands the meaning, not when the interface is a literal physical imitation.

## 5.2 Direct manipulation

Users should feel that they are acting on objects rather than issuing opaque instructions to a machine.

Prefer:

- visible objects,
- visible targets,
- immediate manipulation,
- visible results,
- meaningful state changes.

Interaction should establish a clear relationship:

**user action → visible/audible feedback → understandable result**

## 5.3 See-and-point over remember-and-type

Prefer recognition over recall for normal interaction.

The interface should expose relevant choices on screen so users do not have to remember command names, syntax, or hidden states.

Keyboard shortcuts are valuable for experienced users, but they are an alternative path rather than a replacement for understandable on-screen interaction.

## 5.4 Consistency

Consistency should exist both **within the product** and **across familiar product conventions**.

Rules:

- The same action should have the same meaning everywhere practical.
- Similar objects should behave similarly.
- Similar states should look similar.
- Use one primary interaction pattern for the same conceptual action.
- Avoid changing the meaning of familiar controls or shortcuts.

Shortcuts may exist, but they should not create a second inconsistent interaction model.

## 5.5 WYSIWYG

When the product produces a visible output, the representation users work with should correspond closely to the eventual result.

Users SHOULD be able to see the consequence of formatting, positioning, or content decisions without relying on hidden translation rules or mental calculations.

## 5.6 Feedback and dialogue

Keep the user informed.

Every meaningful action SHOULD make its state understandable:

- accepted,
- processing,
- completed,
- unavailable,
- failed,
- awaiting input.

For operations that take time, communicate that work is happening and provide useful progress information when practical.

Messages should be brief, direct, and written in the user's vocabulary.

## 5.7 Forgiveness

Users make mistakes. Design for recovery.

Prefer:

- Undo,
- Cancel,
- Revert,
- confirmation for genuinely risky actions,
- safe defaults,
- recoverable workflows.

Avoid forcing users to restart a task because of a small mistake.

Alerts should be relatively rare. Frequent alerts often indicate that the underlying interaction is poorly designed.

## 5.8 Perceived stability

The environment should remain understandable while the user works.

Provide stable landmarks rather than constantly replacing the user's mental model.

Changes are allowed; unexplained changes are not.

## 5.9 Aesthetic integrity

Visual quality is part of usability.

Rules:

- Different things SHOULD look different.
- Related things SHOULD look related.
- Do not use decoration that competes with the task.
- Preserve hierarchy and readability.
- Allow user personalization where it does not compromise clarity.

The interface should not look arbitrary, chaotic, or unfinished.

## 5.10 Graphic communication

Graphics exist to communicate.

Measure visual design by whether users can understand and successfully use the interface—not by visual novelty alone.

Use:

- clear symbols,
- obvious visual hierarchy,
- meaningful grouping,
- arrows or motion when they improve attention,
- words when words communicate better than pictures.

Photographic realism is not a requirement. Meaning is the requirement.

---

# 6. Simplicity

Simple design is good design.

## MUST

- Keep screens understandable at a glance.
- Reduce unnecessary controls.
- Keep dialog content focused on the decision being made.
- Use simple icon concepts.
- Keep messages straightforward.

## AVOID

- excessive windows or panels;
- dense control collections;
- complex icons whose meaning must be memorized;
- decorative elements that compete with content;
- multiple competing ways to perform the same basic action.

Simplicity does not mean removing capability. It means presenting capability in a form that remains understandable.

---

# 7. Clarity and Visual Hierarchy

The most important information should be recognized first, followed by the next most important information.

Use visual cues deliberately:

- position,
- grouping,
- alignment,
- size,
- emphasis,
- arrows,
- movement,
- state changes.

Animation MAY direct attention or communicate progress, but it SHOULD be used sparingly.

Do not rely on visual effects merely because they are possible.

---

# 8. Screen Model

Treat the screen as the stage on which the user and system communicate.

The screen should repeatedly perform this cycle:

```text
show available choices
        ↓
user acts
        ↓
show result / state / progress
        ↓
show the next available choices
        ↓
repeat
```

The interface is not merely the pixels on the screen; the important property is the behavior communicated through those elements.

---

# 9. Information Architecture

## 9.1 Think in objects and actions

Structure the interface around objects users can recognize and actions that can be performed on those objects.

The conceptual model is:

```text
Object (noun) → Action (verb)
```

Example:

```text
Select report → Export
Select image  → Delete
Select task   → Archive
```

This can also appear as direct manipulation:

```text
Object → destination/action target
```

Use direct manipulation where the target meaning is obvious.

## 9.2 Keep available actions discoverable

Users should be able to discover what they can do without memorizing a command vocabulary.

Hidden functionality is acceptable only when there is a strong reason and a visible path to discover it.

---

# 10. Windows, Views, Panes, and Panels

> The original guidelines describe a desktop/window model. Modern products may implement the same principles with pages, sheets, split views, cards, drawers, or other containers.

## 10.1 Windows / views

A window or view is a frame for seeing and working with content.

Its presentation SHOULD be standardized so users know how to:

- open it,
- close it,
- move it when supported,
- resize it when supported,
- scroll it,
- zoom it when supported.

Manipulating the view should normally change the user's view of content, not unexpectedly modify the content itself.

## 10.2 Multiple views

Multiple views can help users compare or move information between contexts.

Allow multiple contexts when they materially help the task, but do not create multiple views merely because the platform allows them.

## 10.3 Active context

When several views exist, the user must be able to identify which one currently receives input and actions.

The active state SHOULD be visually clear without requiring the user to guess.

## 10.4 Panes vs. panels

Use a **pane** when showing different parts of the same content or document.

Use a **panel** when showing functionally different information or different interpretations of the same content.

Choose the structure that best supports the task, not the structure that is easiest for the implementation.

## 10.5 Scrolling

Scrolling should preserve a clear relationship between the user's position and the overall content.

Guidelines:

- The user should be able to understand where they are in long content.
- Scroll controls should communicate their direction.
- Automatic scrolling should be minimized.
- When automatic scrolling is necessary, reveal the relevant selection or insertion point without unnecessarily destroying the user's current context.
- Preserve enough surrounding context to help users understand what has moved into view.

---

# 11. Dialogs

Use a dialog when a command genuinely requires additional information before it can be completed.

## Dialog rules

- Ask only for information needed for the current operation.
- Group related choices together.
- Use plain language.
- Provide an obvious way to commit or cancel.
- Keep the visual structure simple.
- Do not use a dialog for information that could be shown directly in the main interface without interrupting the task.

A dialog is a temporary interaction context, not a place to dump every possible setting.

## Modal dialogs

Modal interaction can be useful for focused decisions or exceptional conditions, but it restricts normal interaction.

Therefore:

- keep modal states short-lived;
- explain what requires attention;
- provide a clear escape path;
- do not use modal behavior merely because it simplifies implementation.

---

# 12. Alerts and Errors

Alerts communicate unusual situations, warnings, or decisions that may affect the user's plan.

An alert should answer, as directly as possible:

1. What happened?
2. Why does it matter?
3. What can the user do now?

## Alert rules

- Use plain and polite language.
- Explain the consequence when it matters.
- Offer concrete actions.
- Reserve strong visual treatment for situations that actually require attention.
- Do not make the user feel punished for making a normal mistake.

Prefer action-specific buttons such as:

```text
Delete
Keep
Revert
Cancel
Save
Don't Save
```

over ambiguous choices such as:

```text
Yes
No
```

when the action itself can be stated clearly.

---

# 13. Controls

Controls are interactive graphical objects that directly manipulate a setting or initiate an action.

## 13.1 Buttons

A button label should describe the result of pressing it.

### MUST

- Use unambiguous labels.
- Make the default action visually distinguishable when appropriate.
- Give immediate feedback when the action can produce visible state change.

### AVOID

- vague labels,
- labels whose meaning depends on hidden context,
- several buttons that look identical but have unrelated effects.

## 13.2 Checkboxes

Use a checkbox for an independent on/off option.

```text
☐ Notifications
☑ Auto-save
☐ Sound
```

Multiple checkboxes in the same group may be selected independently.

## 13.3 Radio buttons / exclusive choices

Use mutually exclusive controls when exactly one choice in a group can be active.

The alternatives must be clearly grouped so that users understand they belong together.

## 13.4 Dials / gauges / indicators

An analog or graphical control is useful when a value has a meaningful magnitude or position.

A graphical indicator MAY also be interactive when direct manipulation makes the change easier to understand.

---

# 14. Menus

Menus are a discovery mechanism as well as an action mechanism.

They should make available actions visible without overwhelming the user.

## 14.1 Menu design

- Use concise, understandable labels.
- Group related commands.
- Keep menu structure shallow.
- Avoid unnecessary menu proliferation.
- Use submenus only when they preserve clarity.
- Maintain familiar names for familiar actions.

## 14.2 Menu states

Unavailable commands SHOULD remain understandable as unavailable rather than disappearing without explanation, when showing them helps preserve the user's mental model.

## 14.3 Grouping

Separate unrelated groups of commands visually.

Do not use grouping purely for decoration; each group should have a meaningful relationship.

## 14.4 Toggle items

A menu item representing an on/off state must visibly communicate which state is active.

## 14.5 Keyboard equivalents

Shortcuts MAY speed up expert use.

They MUST NOT become the only discoverable way to perform an operation that ordinary users need.

---

# 15. Interaction: Pointing and Mouse Actions

The source describes a pointing model based on visible targets and direct action.

Preserve that conceptual model even when the actual device is a mouse, trackpad, stylus, touch screen, controller, or another pointing device.

## 15.1 Clicking

A click should have one clear purpose in context.

## 15.2 Double-clicking

Double-clicking SHOULD be reserved for a meaningful second-level action, particularly where a familiar platform convention already establishes the behavior.

Do not make a critical operation depend only on a gesture that users are unlikely to discover.

## 15.3 Pressing

A press-and-hold interaction can be appropriate for continuous actions.

The relationship between pressing, holding, and repeated action must be visible or easily learnable.

## 15.4 Dragging

Dragging is appropriate when the user is naturally moving an object from one place to another or directly manipulating a continuous value.

The destination must communicate what will happen.

## 15.5 Pointer visibility

The pointer should remain understandable and visible when it is needed for interaction.

Pointer appearance may communicate the current operation, but it should not become decorative noise.

---

# 16. Keyboard Interaction

Keyboard interaction should complement pointing rather than create a separate secret language.

## 16.1 Character entry

Typing should place information where the user expects, with an obvious insertion point.

## 16.2 Modifier keys

Modifier keys are appropriate for extending or modifying an action, but the resulting behavior must remain predictable.

## 16.3 Navigation

Arrow keys or equivalent navigation controls should behave consistently with the structure being navigated.

## 16.4 Type-ahead and repetition

Repeated input should be handled predictably. Automatic repetition should not cause surprising or irreversible effects.

## 16.5 Field navigation

For forms, keyboard navigation should follow a coherent order, normally matching visual reading order unless the task requires another ordering.

---

# 17. Selection

Selection is fundamental to object/action interaction.

A selection should be visible, unambiguous, and reversible.

## Selection principles

- Make the selected object visually distinct.
- Preserve the selection when reasonable during non-destructive navigation.
- Support the selection method appropriate to the data type.
- Make range selection consistent.
- Make multi-selection behavior explicit.
- Keep the insertion point visually distinguishable from a selected object.

## Text selection

The source distinguishes selection of text, words, ranges, and discontinuous regions.

Use intuitive behavior for:

- selecting a character or region,
- selecting a word,
- extending a selection,
- moving the active end of a selection,
- replacing selected text by typing,
- undoing an accidental selection or edit when applicable.

## Tables / arrays

For structured data, selection MAY operate at multiple semantic levels:

- field/cell,
- row,
- column,
- range,
- discontinuous selection.

The selected level must be visually obvious.

---

# 18. Editing

Editing should support direct manipulation of content with predictable consequences.

## 18.1 Insertion

Clicking a location should establish an insertion point; typing inserts content at that location.

Multi-line text should wrap naturally when the application uses continuous text blocks.

## 18.2 Deletion

Backspace/Delete should have predictable semantics relative to the insertion point or selection.

## 18.3 Replacement

Typing over an active text selection should replace that selection when the context supports direct text editing.

## 18.4 Undo

Edits should be undoable whenever practical.

Do not make users afraid to experiment with the product.

## 18.5 Cut, Copy, Paste

Use familiar semantics for moving and duplicating content.

When word-oriented editing is supported, preserve sensible spacing so users are not forced to repair avoidable whitespace problems after cut and paste.

---

# 19. Feedback, Progress, and Waiting

A user should never have to guess whether the system received an action.

## For immediate operations

Show the state change directly.

## For time-consuming operations

Provide enough feedback to answer:

- Is the operation still running?
- Has it completed?
- Is the system waiting for input?
- Has something gone wrong?

A progress indicator should communicate real progress when measurable. Do not animate a progress indicator indefinitely merely to create the appearance of activity.

## When interaction is temporarily blocked

Explain why interaction is unavailable and preserve an escape or cancel path where practical.

---

# 20. Modelessness

The original guidelines strongly prefer modeless interaction: the same user action should normally keep the same meaning rather than silently changing because the application entered a hidden mode.

## Avoid hidden modes

Do not let:

```text
Click
```

mean different things simply because the user accidentally enabled an invisible state.

## Acceptable modes

A mode may be justified when it:

- represents a long-term activity context;
- is temporary and continuously indicated by the interaction itself;
- represents a familiar tool or real-world activity;
- changes an attribute without changing the fundamental behavior of the object;
- is necessary to focus attention on an exceptional condition.

## Mode requirements

When a mode exists:

- show a clear visual indication;
- keep the indicator near the affected object;
- make entry and exit easy;
- avoid unexpected interpretation changes;
- never make the application unable to save or quit because of the mode.

---

# 21. Event-Driven Design

The source describes the event loop as the central programming model for the interface.

Design interaction so the application is prepared for users to act in more than one reasonable order.

Avoid forcing users through a rigid path simply because the implementation is easier that way.

Conceptually:

```text
wait for event
    ↓
interpret event in current context
    ↓
update model/state
    ↓
update visible interface
    ↓
wait for next event
```

A well-designed event-driven interface responds to local user requests while preserving the user's freedom to determine the overall workflow.

---

# 22. Color

Color is an additional communication channel, not the foundation of the entire interface.

## 22.1 Do not rely on color alone

Any information encoded by color SHOULD also have another cue, such as:

- text,
- position,
- shape,
- pattern,
- highlighting,
- iconography,
- sound where appropriate.

This is particularly important for users with color-vision differences.

## 22.2 Use color deliberately

The original guidelines recommend restrained color use in interface chrome and more extensive use when color is itself part of the application's content.

For information-oriented products:

- keep the initial color vocabulary small;
- reserve strong colors for meaningful states;
- maintain readable contrast;
- avoid unnecessary color in navigation and structural elements.

For graphics applications where color is the content, broader color use can be appropriate.

## 22.3 Small colored elements

Small color differences can be difficult to discriminate.

Do not communicate a critical distinction using subtle color changes in tiny objects.

## 22.4 Text and thin shapes

The supplied 1987 guidance specifically warns against using light blue for text, thin lines, and small shapes because of legibility.

## 22.5 Selection and highlighting

Selection SHOULD be visible through a strong, unambiguous change rather than a subtle color shift.

---

# 23. Sound

Sound can provide a second feedback channel, especially when the user may not be looking at the screen.

## Use sound for

- completion of time-consuming work;
- important attention requests;
- certain unusual conditions;
- optional reinforcement of state changes.

## Rules

- Sound SHOULD have a corresponding visual cue when the information is important.
- Do not make essential information available only through audio.
- Use different sounds only when the distinction helps users understand what happened.
- Keep sounds restrained and unobtrusive.
- Give users control over sound when practical.

---

# 24. Accessibility

Accessibility is part of interface quality, not a separate afterthought.

The original source specifically discusses vision, hearing, cognitive/verbal, and motor-related considerations.

## 24.1 Vision

- Support larger text where practical.
- Do not make successful use depend on distinguishing colors.
- Provide meaningful non-color cues.
- Keep important information readable.

## 24.2 Hearing

Important information must not depend on sound alone.

Provide visible equivalents for audible notifications whenever the information matters.

## 24.3 Cognitive / verbal accessibility

Use:

- clear language,
- obvious icons,
- carefully structured displays,
- discoverable actions,
- reduced memory requirements.

## 24.4 Input accessibility

Where appropriate, provide alternate ways to perform repeated interaction.

Macros or automation MAY be useful, but they must be simple to understand and difficult to trigger accidentally.

---

# 25. Plain Language

Write for the user, not the implementation team.

## Prefer

```text
Could not save the report. Check your storage and try again.
```

## Avoid

```text
Unhandled persistence exception: write operation returned non-zero status.
```

Messages should:

- state the situation directly;
- avoid internal jargon;
- state available options;
- avoid blame;
- avoid unnecessary verbosity.

When wording is important, involve a skilled writer or editor.

---

# 26. Internationalization and Localization

Design for translation before the product needs translation.

## MUST

- Keep user-visible text separate from program logic.
- Allow translated strings to grow in length.
- Avoid fixed-width assumptions for text.
- Avoid assuming English word order.
- Avoid assuming a universal alphabet.
- Avoid assuming universal punctuation rules.
- Localize dates, times, numbers, currency, measurements, and sorting behavior.
- Account for different keyboard layouts.
- Keep culturally specific graphics replaceable where necessary.

## Text layout

Do not design interfaces so tightly that a small increase in string length breaks the layout.

Parameterized messages should allow translators to rearrange sentence structure.

## Fonts and scripts

Do not assume that one font family, script, or character-size model is sufficient for every language.

The layout system should be capable of accommodating scripts that require different metrics or rendering behavior.

---

# 27. User Testing

The primary test of an interface is whether people can successfully use it.

## Test early

Do not wait for a polished, fully functioning prototype.

Test:

- sketches,
- storyboards,
- alternate layouts,
- interaction concepts,
- prototypes,
- real implementations.

## Test with the right people

There is no single "typical user."

Look for participants who:

- understand the task or domain;
- are not already expert in the specific technology;
- can represent real users of the product.

## Formative testing loop

Use an iterative cycle:

```text
design
  ↓
test with users
  ↓
observe
  ↓
analyze
  ↓
revise
  ↓
test again
```

A small number of well-chosen participants can expose important design questions during formative work.

## What to observe

Capture objective evidence such as:

- completion time,
- error frequency,
- repeated actions,
- hesitation,
- abandonment,
- unexpected behavior,
- what users say they expect,
- what users actually do.

Encouraging users to explain what they are trying to do while working can reveal mismatches between the interface and their mental model.

---

# 28. Design Review Rules

Before accepting a new interface pattern, ask:

### Understandability

- Can a new user understand what this object represents?
- Can the user identify the next reasonable action?
- Is the language understandable without programmer knowledge?

### Directness

- Does the action affect the visible object the user expects?
- Is the result visible immediately or is progress clearly communicated?

### Consistency

- Does this control behave like the same control elsewhere?
- Does the same concept have the same name and appearance everywhere?

### Control

- Can the user cancel or undo the action?
- Are risky consequences explained before commitment?

### Stability

- Does the interface keep familiar landmarks?
- Does the user's context remain intact after the operation?

### Simplicity

- Can any control, message, step, or decoration be removed without reducing clarity?
- Are we exposing implementation complexity instead of task complexity?

### Accessibility

- Does any critical distinction depend only on color or sound?
- Does the interface work with larger text and alternate input methods where relevant?

### Localization

- Will the layout survive longer translated text?
- Does any behavior assume English spelling, punctuation, word order, date/time, or keyboard layout?

---

# 29. Anti-Patterns

Reject or strongly question designs that introduce:

- hidden modes with no clear indication;
- commands that require memorization when the same action could be discoverable;
- ambiguous buttons such as context-dependent `Yes` / `No` for consequential actions;
- critical information encoded only by color;
- critical information encoded only by sound;
- interfaces overloaded with windows, buttons, or icons;
- automatic changes that unexpectedly move the user's context;
- irreversible operations without an appropriate escape path;
- programmer terminology in user-facing messages;
- disappearing controls that destroy the user's understanding of what exists;
- inconsistent behavior for the same concept;
- layouts that break when translated text becomes longer;
- decorative animation that competes with the task.

---

# 30. Design Decision Record Template

When intentionally deviating from a guideline, document the reason.

```md
## Decision: <name>

### Context
What problem are we solving?

### Standard principle
Which DESIGN.md principle does this affect?

### Decision
What behavior are we implementing?

### Why the default was insufficient
Why does the normal pattern not fit this task?

### User impact
What does the user gain or lose?

### Reversibility / recovery
How does the user recover from mistakes?

### Accessibility impact
Does this introduce any dependency on color, sound, precise input, memory, or vision?

### Localization impact
Could text growth, word order, scripts, dates, units, or keyboards affect it?
```

A deviation should be deliberate, not accidental.

---

# 31. Minimum Design Checklist

Before shipping a screen or interaction, verify:

```text
[ ] The user's goal is clear.
[ ] The primary action is discoverable.
[ ] The same action behaves consistently elsewhere.
[ ] The interface favors recognition over memorization.
[ ] Important actions provide immediate feedback.
[ ] Long operations expose progress or waiting state.
[ ] Risky actions have an understandable escape path.
[ ] Undo / Cancel / Revert exists where practical.
[ ] Errors use plain language and explain what to do next.
[ ] The active context is obvious.
[ ] Selection and insertion states are visible.
[ ] Color is not the only source of critical information.
[ ] Sound is not the only source of critical information.
[ ] Text remains usable when enlarged.
[ ] The layout can tolerate translated text growth.
[ ] The interface was tested with real users or representative participants.
[ ] Any intentional deviation from this document is documented.
```

---

# 32. Historical vs. Modern Application

The supplied Apple document is from **1987** and describes the Apple Desktop Interface of that period. Its principles remain useful as a design philosophy, but its platform-specific measurements, hardware assumptions, terminology, and controls should not be copied blindly into modern web, mobile, desktop, or embedded systems.

For contemporary products, preserve the underlying principles:

```text
Human goal
   ↓
Recognizable object / context
   ↓
Discoverable action
   ↓
Direct manipulation
   ↓
Immediate feedback
   ↓
Recoverable result
```

Adapt the physical implementation to the platform while preserving the user's mental model.

---

# 33. Design Priority

When principles conflict, resolve them in this order:

1. **Task understanding** — the user knows what is happening and what can be done.
2. **User control** — the user initiates, directs, cancels, or reverses actions where practical.
3. **Consistency** — behavior remains coherent with the rest of the product.
4. **Clarity** — visual and textual communication remains understandable.
5. **Simplicity** — unnecessary complexity is removed.
6. **Aesthetic quality** — visual treatment supports, rather than competes with, communication.

The goal is not to make the interface impressive.

The goal is to make the user's interaction with the system **understandable, direct, consistent, forgiving, and effective**.

---

## References

- Apple Computer, Inc. *Apple Human Interface Guidelines: The Apple Desktop Interface*. 1987.
- Supplied source files: `Apple Human Interface Guidelines 1987.md` and `Apple Human Interface Guidelines 1987.pdf`.
