<div align="center">

# 🍎 Apple Human Interface Guidelines (1987)
### The Foundational Philosophy of Graphic User Interfaces, Distilled for Modern Systems

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Format: Markdown](https://img.shields.io/badge/Format-Markdown-brightgreen.svg)](#)
[![Historical Reference: 1987 HIG](https://img.shields.io/badge/Reference-Apple%20HIG%201987-orange.svg)](#)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg)](./CONTRIBUTING.md)

[**Read DESIGN.md**](./DESIGN.md) • [**Quick Cheatsheet**](./CHEATSHEET.md) • [**Original PDF**](./docs/Apple%20Human%20Interface%20Guidelines%201987.pdf) • [**Contributing**](./CONTRIBUTING.md)

---

</div>

## 📖 Overview

In 1987, Apple Computer published ***Apple Human Interface Guidelines: The Apple Desktop Interface***. It was not merely technical documentation for the Macintosh operating system—it was the seminal codification of graphical computing that shaped how humans interact with machines to this day.

Concepts we take for granted today—**direct manipulation, visual feedback, desktop metaphors, drag-and-drop, menu conventions, dialogue boxes, and forgiveness (Undo)**—were formally articulated in this landmark work.

This repository distills that 1987 classic into a comprehensive, structured, and actionable design standard: **[`DESIGN.md`](./DESIGN.md)**. It bridges historical philosophy with contemporary software engineering, web design, mobile development, and AI UX.

---

## 🗂 Repository Structure

```text
apple-design/
├── DESIGN.md          # Complete 33-chapter distilled human interface design standard
├── CHEATSHEET.md      # Fast-reference card & printable pre-flight checklist
├── README.md          # Project documentation & guide
├── CONTRIBUTING.md    # Contribution guidelines
├── LICENSE            # MIT License with trademark & archival disclaimers
├── .gitignore         # Clean repository ignore rules
└── docs/
    └── Apple Human Interface Guidelines 1987.pdf  # Archival historical source (1987)
```

---

## 🌟 The 10 Core Principles

The bedrock of the Apple Desktop Interface rests on ten universal principles:

```mermaid
graph TD
    A[Human-Centered Goal] --> B[1. Real-World Metaphors]
    A --> C[2. Direct Manipulation]
    A --> D[3. See-and-Point]
    B & C & D --> E[4. Consistency]
    E --> F[5. WYSIWYG]
    E --> G[6. Feedback & Dialogue]
    G --> H[7. Forgiveness / Undo]
    H --> I[8. Perceived Stability]
    I --> J[9. Aesthetic Integrity]
    I --> K[10. Graphic Communication]
```

1. **Real-World Metaphors**: Ground computer interactions in physical reality (folders, trash cans, documents) so users intuitively understand behavior.
2. **Direct Manipulation**: Act on objects directly through dragging, clicking, and pointer interactions rather than issuing abstract typed commands.
3. **See-and-Point**: Recognition over recall. Present available options visually instead of forcing users to remember arcane syntax.
4. **Consistency**: Uniform interactions across apps and workflows enable users to transfer knowledge effortlessly.
5. **WYSIWYG (What You See Is What You Get)**: What appears on screen must faithfully represent the final printed or exported output without surprise discrepancies.
6. **Feedback and Dialogue**: Provide instantaneous, visible acknowledgment for every user action.
7. **Forgiveness**: Encourage user confidence and curiosity by making actions reversible (`Undo`) and shielding against destructive accidents.
8. **Perceived Stability**: Maintain predictable environments with clear conceptual anchors; avoid unexpected structural jumps.
9. **Aesthetic Integrity**: Visual presentation must support clarity and function rather than indulge in gratuitous decoration.
10. **Graphic Communication**: Leverage visual hierarchy, typography, and clear symbols to communicate state succinctly.

---

## 📋 What's Inside `DESIGN.md`

[`DESIGN.md`](./DESIGN.md) contains **33 structured sections** translated into unambiguous normative language (**MUST**, **SHOULD**, **MAY**, **AVOID**):

| Chapter | Topic | Highlights |
| :--- | :--- | :--- |
| **1 – 3** | Foundations & Normative Language | Purpose, scope, and RFC-style rule definitions. |
| **4 – 5** | Core Philosophy & The 10 Principles | Detailed breakdown of user-first computing principles. |
| **6 – 8** | Simplicity, Clarity & Screen Models | Visual hierarchy, cognitive load, desktop/display framing. |
| **9 – 10** | Information Architecture & Windows | Object-action syntax, active states, panes vs. panels, scrolling. |
| **11 – 12** | Dialogs, Alerts & Error Handling | Modality rules, constructive error messaging, escape routes. |
| **13 – 14** | Controls & Menus | Buttons, radio groups, checkboxes, hierarchy, the ellipsis (`...`) rule. |
| **15 – 18** | Selection, Editing, Mouse & Keyboard | Highlighting, insertion points, pointer dynamics, accelerators. |
| **19 – 23** | System States, Progress, Color & Sound | Progress indicators, wait states, 4-rule color system, non-intrusive sound. |
| **24 – 26** | Animation, Language, Typography & Icons | Micro-animations, plain language, legible type scales, icon design. |
| **27 – 29** | Accessibility, Internationalization & Testing | Universal access, script & date formatting, user testing methods. |
| **30 – 33** | Deviation Templates, Checklist & Priorities | Architectural decision record format, pre-flight checklist, priority resolution hierarchy. |

---

## 🚀 How to Use This in Modern Workflows

### 1. In AI Coding & Prompt Engineering
You can provide [`DESIGN.md`](./DESIGN.md) or [`CHEATSHEET.md`](./CHEATSHEET.md) to LLM coding assistants (such as Antigravity, Claude, ChatGPT, or Cursor) as a design system guideline:
```text
"Review this proposed UI against DESIGN.md principles. Verify direct manipulation,
error forgiveness, and consistency of control states."
```

### 2. For Design Critiques & Code Reviews
Include the [**Minimum Design Checklist**](./DESIGN.md#31-minimum-design-checklist) in your GitHub Pull Request templates to ensure that new features respect user autonomy, provide proper feedback, and avoid modal traps.

### 3. As a Grounding Reference for Design Systems
When building web apps, native desktop software, or mobile applications, use Section 33's conflict resolution hierarchy:
```text
Task Understanding > User Control > Consistency > Clarity > Simplicity > Aesthetic Quality
```

---

## 🔍 Historical vs. Modern Context

While platform specifications (such as 1-bit monochrome graphics, 9-inch CRT pixel grids, or single-button mice) belong to 1987, the underlying mental model is timeless:

$$\text{Human Goal} \longrightarrow \text{Recognizable Object} \longrightarrow \text{Discoverable Action} \longrightarrow \text{Direct Manipulation} \longrightarrow \text{Immediate Feedback} \longrightarrow \text{Recoverable Result}$$

Whether building a Next.js web application, a SwiftUI macOS utility, a React Native mobile experience, or a spatial VisionOS canvas, these principles remain foundational.

---

## 📜 Disclaimer & Acknowledgments

- *Apple*, *Macintosh*, *Apple Desktop Interface*, and *Human Interface Guidelines* are trademarks of **Apple Inc.**
- The original document *Apple Human Interface Guidelines: The Apple Desktop Interface* is copyright © 1987 by **Apple Computer, Inc.**
- This repository is maintained as an independent, non-commercial educational resource, historical preservation effort, and modern design reference.

---

## 📄 License

The transcription, distilled standards, and repository documentation are available under the [MIT License](./LICENSE). Original historical materials remain the property of their respective copyright holders.
