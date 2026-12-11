<div align="center">

<img src="https://tutor.zyrenframe.com/logo-squircle.png" alt="ŽYREN AI Tutor Logo" width="84" />

# ŽYREN AI Tutor

**A real-time voice & interactive Study Board AI tutor — running directly in your browser.**

[![Launch Live App](https://img.shields.io/badge/Try_Live-tutor.zyrenframe.com-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white)](https://tutor.zyrenframe.com)
[![Version](https://img.shields.io/badge/Release-v1.0-10B981?style=for-the-badge)](./CHANGELOG.md)
[![Access](https://img.shields.io/badge/Free_to_Use-Bring_Your_Own_Gemini_Key-0EA5E9?style=for-the-badge)](https://aistudio.google.com/apikey)
[![License](https://img.shields.io/badge/Source_Code-Closed_Source_%7C_Proprietary-334155?style=for-the-badge)](./LICENSE)

<br />

<a href="https://tutor.zyrenframe.com">
  <img src="https://tutor.zyrenframe.com/showcase/full-workspace-hero.png" alt="ŽYREN AI Tutor v1.0 — Full Live Study Board Workspace" width="100%" />
</a>

<sub><em>The complete live Study Board workspace — KaTeX math, interactive 3D WebGL surfaces, multi-slide deck, drawing tools, and real-time voice on one canvas.</em></sub>

<br />

> **Public Showcase, Documentation & Feedback Hub** — This repository hosts releases, roadmap, bug reports, and feature ideas for **ŽYREN AI Tutor**. The core application source code is **closed-source and proprietary** (All Rights Reserved).

[Open ŽYREN Live](https://tutor.zyrenframe.com) · [Get a Free Gemini API Key](https://aistudio.google.com/apikey) · [Report a Bug](../../issues/new?template=bug_report.yml) · [Request a Feature](../../issues/new?template=feature_request.yml) · [Roadmap](./ROADMAP.md)

</div>

---

## Why I Built This

While preparing for university and studying math on my own, I kept getting lost scrolling through long walls of AI text. I wanted a calm, interactive dark Study Board I could talk to out loud, interrupt mid-sentence whenever something didn't click, and watch draw graphs and steps live.

**ŽYREN AI Tutor (v1.0)** is what grew out of that personal experiment — a live multimodal Study Board that connects **directly from your browser to Google Gemini Live** using your own free Gemini API key.

---

## Inside the Workspace (3-Second Visual Guide)

Built to feel clear and approachable for every learner — from school students to university prep and engineers:

<img src="https://tutor.zyrenframe.com/showcase/full-workspace-anatomy.png" alt="ŽYREN AI Tutor v1.0 — 5-Point Full Workspace Anatomy Guide" width="100%" />

### Home Dashboard, Multimodal Study Planner & Structured Study Paths
Drop any **PDF, image, video, or YouTube link** — or describe a topic — to turn it into a structured multi-lesson Study Path with prepared slides:

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://tutor.zyrenframe.com/showcase/full-dashboard-planner.png" alt="ŽYREN AI Tutor v1.0 — Home Dashboard and Multimodal Study Planner" width="100%" />
      <br />
      <strong>Home Dashboard &amp; Multimodal Study Planner</strong>
    </td>
    <td align="center" width="50%">
      <img src="https://tutor.zyrenframe.com/showcase/full-study-plan-view.png" alt="ŽYREN AI Tutor v1.0 — Structured Study Plan with Prepared Slides" width="100%" />
      <br />
      <strong>Structured Study Plan &amp; Prepared Course Slides</strong>
    </td>
  </tr>
</table>

---

## Full-Board Capabilities in Action

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://tutor.zyrenframe.com/showcase/full-workspace-2d-python.png" alt="Full Study Board with 2D Trajectory Graph and Real In-Browser Python Execution" width="100%" />
      <br />
      <strong>2D Function Graphs &amp; Real In-Browser Python (Pyodide WASM)</strong>
    </td>
    <td align="center" width="50%">
      <img src="https://tutor.zyrenframe.com/showcase/full-workspace-diagram-quiz.png" alt="Full Study Board with Auto-Layout Concept Map and Live Interactive Quiz" width="100%" />
      <br />
      <strong>Auto-Layout Concept Diagrams &amp; Instant Interactive Quizzes</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://tutor.zyrenframe.com/showcase/demo-math-graph.png" alt="Live KaTeX Math and AI Visual Spotlight Pointer" width="100%" />
      <br />
      <strong>Live KaTeX Math &amp; AI Visual Spotlight Pointers</strong>
    </td>
    <td align="center" width="50%">
      <img src="https://tutor.zyrenframe.com/showcase/demo-tools-grid.png" alt="DAG Diagrams, YouTube Co-Learning, and 50+ Teaching Tools" width="100%" />
      <br />
      <strong>YouTube Vision Co-Learning &amp; 50+ Live Teaching Tools</strong>
    </td>
  </tr>
</table>

---

## What's Inside (v1.0)

| Area | Capabilities |
| :--- | :--- |
| **Natural Real-Time Voice** | Talk naturally in any language (Auto-Detect or locked primary language), interrupt mid-sentence anytime, choose from 70+ voices, or switch to Silent Board-First mode. |
| **Interactive Multi-Slide Board** | Live KaTeX math & formatted notes, click-to-edit AI items, hand-drawn shapes with move/resize/recolor, `Ctrl+Z` / `Ctrl+Y`, slide reordering, insert-between slides, PNG copy, and `.aitutor` / PNG / PDF export. |
| **Visual Math & Science** | Animated step-by-step math derivations (Play/Replay/Scrub), 2D graphs with shaded integrals & tangents, interactive 3D WebGL surfaces `z = f(x, y)`, Venn diagrams, and auto-layout DAG / tree / flowchart / timeline diagrams. |
| **In-Browser Live Code Sandbox** | Edit and run real **Python (Pyodide WebAssembly)**, JavaScript, and HTML right on the board with AI line annotations and instant feedback. |
| **Interactive Quizzes & Study Paths** | Multiple choice, true/false, fill-in-the-blank, ordering, matching, and short-answer quizzes graded live — plus PDF/image/video/YouTube Study Planner and local-first Cognitive Mastery Memory (Levels 0–5). |

---

## Quick Start (Under 60 Seconds)

1. **Open the live app:** [https://tutor.zyrenframe.com](https://tutor.zyrenframe.com)
2. **Connect a free Google Gemini API key:** Click **Get API Key** to create one at [Google AI Studio](https://aistudio.google.com/apikey), paste it once, and click **Verify & Activate**.
3. **Start studying live:** Click **New Study Board** (or drop a PDF into the **Study Planner**) and hit **Talk** — or type/upload directly in the bottom dock.

---

## Privacy-First Direct Architecture

ŽYREN AI Tutor uses a **browser-direct BYOK (Bring Your Own Key)** architecture:

```mermaid
flowchart LR
  User["Learner Browser\n(Study Board, Audio, 3D WebGL, Pyodide WASM)"]
  Gemini["Google Gemini Live API\n(Direct Encrypted WebSocket)"]
  Local["Local Browser Storage\n(API Key & Session Vault)"]

  User <-->|"Direct Real-Time Voice, Vision & Tools"| Gemini
  User <-->|"Private Local Persistence"| Local
```

- **Your API key stays on your device:** Stored privately in your browser and sent directly to Google's official API — never stored on our servers.
- **Zero shared-server queue:** Each browser connects straight to Google Gemini Live independently.
- **Offline / Standalone Board:** You can also open the Study Board in Standalone Mode anytime to draw, write notes, and organize slides without a key.

For privacy and responsible vulnerability disclosure details, see [SECURITY.md](./SECURITY.md).

---

## Feedback & Roadmap

This is **v1.0** — built solo and still evolving. Honest feedback, bug reports, and ideas directly shape every next update:

- **Found a bug?** Open a [Bug Report](../../issues/new?template=bug_report.yml).
- **Have an idea?** Open a [Feature Request](../../issues/new?template=feature_request.yml).
- **See what's next:** Check [ROADMAP.md](./ROADMAP.md) (including Multi-Device Group Study Rooms in `v1.1`).

---

## License & Intellectual Property

**ŽYREN AI Tutor** is proprietary, closed-source software developed by **Mohamed Abouzaid** (**ŽYREN FRAME**).

- Copyright © 2026 Mohamed Abouzaid / ŽYREN FRAME. **All Rights Reserved.**
- This repository contains public documentation, showcase visuals, release notes, and issue tracking only. No source code is published here, and no license is granted to copy, reverse-engineer, redistribute, or create derivative works. See [LICENSE](./LICENSE).

<div align="center">
  <sub>Built by <a href="https://github.com/MONaser04">Mohamed Abouzaid</a> · <strong>ŽYREN FRAME</strong> · <a href="https://tutor.zyrenframe.com">tutor.zyrenframe.com</a></sub>
</div>