<img src="assets/logo.png" alt="Project logo: a window with a checklist" width="96">

# Interface design standard, based on Apple's 1987 guidelines

A Markdown design standard written in our own words from the ideas in *Apple Human Interface Guidelines: The Apple Desktop Interface* (1987). Use it in design reviews, pull requests, or as context for an AI coding assistant.

Independent project. Not affiliated with, sponsored by, or endorsed by Apple Inc.

![The opening sections of DESIGN.md](assets/previews/preview-1.png)

## Preview

| | | |
|---|---|---|
| <img src="assets/previews/preview-2.png" alt="Apple Design MD preview 2" /> | <img src="assets/previews/preview-3.png" alt="Apple Design MD preview 3" /> | <img src="assets/previews/preview-4.png" alt="Apple Design MD preview 4" /> |

## Files

| File | What it is |
| :--- | :--- |
| [`DESIGN.md`](./DESIGN.md) | The full standard: 33 sections with MUST, SHOULD, MAY and AVOID rules |
| [`CHEATSHEET.md`](./CHEATSHEET.md) | The principles, priorities and a review checklist in short form |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | How to suggest changes |

The original book is copyright Apple and is not included here.

## The ten principles

1. **Real-world metaphors**: use concepts people already know.
2. **Direct manipulation**: let people act on objects and see the result.
3. **See-and-point**: show the choices instead of asking people to remember them.
4. **Consistency**: the same action behaves the same way everywhere.
5. **WYSIWYG**: the screen matches the final output.
6. **Feedback and dialogue**: every action gets a visible response.
7. **Forgiveness**: actions can be undone, and risky ones are explained first.
8. **Perceived stability**: the layout stays predictable.
9. **Aesthetic integrity**: visual design supports the task.
10. **Graphic communication**: hierarchy, type and symbols show state clearly.

## What is in DESIGN.md

| Sections | Topics |
| :--- | :--- |
| 1–3 | Purpose, source and rule wording |
| 4–5 | Core philosophy and the ten principles |
| 6–8 | Simplicity, visual hierarchy and the screen model |
| 9–10 | Information architecture, windows, panes and scrolling |
| 11–12 | Dialogs, alerts and errors |
| 13–14 | Controls and menus |
| 15–18 | Pointing, keyboard, selection and editing |
| 19–21 | Feedback and waiting, modelessness, event-driven design |
| 22–23 | Color and sound |
| 24–26 | Accessibility, plain language, internationalization |
| 27–29 | User testing, review rules and anti-patterns |
| 30–33 | Decision record template, checklist, modern use and priorities |

## How to use it

**With an AI coding assistant.** Copy `DESIGN.md` or `CHEATSHEET.md` into your project and refer to it:

```text
Review this screen against DESIGN.md. Check feedback, undo, and
whether controls behave the same way in every state.
```

**In code review.** Copy the [minimum design checklist](./DESIGN.md#31-minimum-design-checklist) into your pull request template.

**When principles conflict.** Follow the order in [section 33](./DESIGN.md#33-design-priority): task understanding, user control, consistency, clarity, simplicity, then aesthetic quality.

The 1987 hardware details, such as monochrome screens and one-button mice, are not meant to be copied. [Section 32](./DESIGN.md#32-historical-vs-modern-application) explains how to adapt the ideas.

## How it works

This repository has no program to run. It works as shared text that people and AI assistants follow.

1. `DESIGN.md` gives each rule a strength: MUST, SHOULD, MAY or AVOID. A reviewer can tell a broken rule from a preference.
2. `CHEATSHEET.md` holds the same ideas in short form, for prompts and quick reviews.
3. You add one of the files to your project and point a reviewer or an assistant at it. Findings can then name the section they come from.
4. When two rules conflict, the priority order in section 33 decides.

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## License

`DESIGN.md`, `CHEATSHEET.md` and the other documents written for this repository are under the [MIT License](./LICENSE). The licence does not cover Apple's original book, which is copyright © 1987 Apple Computer, Inc. Apple and Macintosh are trademarks of Apple Inc.

| | |
|---|---|
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

[Watch the demo video](assets/demo.mp4)
