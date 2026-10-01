# Apple Human Interface Guidelines (1987) — Quick Cheatsheet

> A fast-reference card for interface designers, engineers, and AI prompts based on [`DESIGN.md`](./DESIGN.md).

---

## 1. The 10 Foundational Principles

| Principle | Core Rule | Practical Design Test |
| :--- | :--- | :--- |
| **1. Real-World Metaphors** | Use concrete, familiar real-world concepts (desktops, folders, trash cans, documents). | Does the user instantly predict how this object behaves without reading instructions? |
| **2. Direct Manipulation** | Let users act directly on visual objects rather than issuing abstract commands. | Can users drag, click, and resize objects directly rather than typing coordinates or filling forms? |
| **3. See-and-Point** | Recognition over recall. Show choices visually instead of forcing remembered syntax. | Are available options visible right now, or is the user forced to memorize a shortcut or command? |
| **4. Consistency** | Standardize behaviors, shortcuts, terminology, and visual language across the whole system. | Does "Cancel", "Save", or a double-click do the exact same thing everywhere? |
| **5. WYSIWYG** | What You See Is What You Get. What is displayed is what is produced. | Does the screen view accurately mirror print, export, or finalized output without hidden surprises? |
| **6. Feedback & Dialogue** | Every user action must trigger immediate, understandable feedback. | Does the button highlight on press? Does a long process show a progress bar or spinner? |
| **7. Forgiveness** | Encourage exploration by making actions reversible and harmless. | Is there an **Undo**? Does destructive action require explicit confirmation before damage? |
| **8. Perceived Stability** | Keep the environment predictable, coherent, and structurally grounded. | Does the layout jump around unexpectedly, or do UI elements stay stably in place? |
| **9. Aesthetic Integrity** | Visual design exists to clarify and assist, not to show off decoration. | Does this graphic element communicate function, or does it distract and clutter? |
| **10. Graphic Communication** | Communicate status, states, and hierarchy visually and concisely. | Are icons paired with text, visual hierarchy crisp, and contrast legible? |

---

## 2. Priority Hierarchy in Conflicts

When design constraints or principles conflict, prioritize in this strict order:

```text
1. Task Understanding   → User clearly understands what is happening & what can be done.
      ↓
2. User Control         → User initiates, directs, and reverses actions.
      ↓
3. Consistency          → Behaves coherently with the rest of the application/system.
      ↓
4. Clarity              → Visual and textual communication is straightforward.
      ↓
5. Simplicity           → Eliminate extraneous elements and clutter.
      ↓
6. Aesthetic Quality    → Polish and visual delight support communication.
```

---

## 3. Normative Rules Summary

### Menus & Commands
- **Ellipsis rule (`...`)**: Append `...` to menu items or buttons **only** if clicking them requires further user input before taking effect (e.g., opening a settings or save-as dialog). Do **not** use `...` if an action executes immediately or merely displays an informational alert.
- **Disabled states**: If an action is unavailable, dim/disable it; do not hide it completely unless the user is completely outside that mode.

### Modality & Dialogs
- **Modal vs. Modeless**: Use modal dialogs sparingly—only when a critical decision halts all forward progress. Prefer modeless panels, inspectors, or sidebars whenever the user may need to reference other content.
- **Escape hatches**: Every dialog **MUST** have an unambiguous escape route (`Cancel`, `Dismiss`, or `Esc`).

### Controls
- **Buttons**: Use for immediate actions. Label with active verbs (`Save`, `Publish`, `Delete`), never vague words like `Yes` / `OK` when the action is irreversible.
- **Checkboxes**: Independent binary options (0 or more selections).
- **Radio Buttons**: Mutually exclusive single choices from a small set (2–5 items).

### Error & Alert Messages
- Never blame the user.
- State:
  1. What happened.
  2. Why it happened (in plain language).
  3. Concrete steps to resolve or recover.

---

## 4. Pre-Flight Design Checklist

Copy this checklist into your Pull Request or design review:

```markdown
- [ ] User's goal and primary action are immediately obvious.
- [ ] Direct manipulation is supported where applicable.
- [ ] Destructive actions have reversible paths (Undo) or clear confirmations.
- [ ] System status / loading state is visible for operations > 1s.
- [ ] Terminology and keyboard shortcuts follow system conventions.
- [ ] Color is never the sole indicator of critical status or validation.
- [ ] Accessible font scale and keyboard navigation are verified.
- [ ] Any deviation from standard HIG guidelines is explicitly documented.
```
