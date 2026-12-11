<div align="center">

<img src="https://tutor.zyrenframe.com/logo-squircle.png" alt="ŽYREN AI Tutor Logo" width="84" />

# ŽYREN AI Tutor

**Not a Chatbot. A Real-Time Multimodal Voice & Whiteboard AI Tutor.**

[![Launch Live App](https://img.shields.io/badge/Launch_Live_App-tutor.zyrenframe.com-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white)](https://tutor.zyrenframe.com)
[![Version](https://img.shields.io/badge/Release-v1.0-10B981?style=for-the-badge)](./CHANGELOG.md)
[![Access](https://img.shields.io/badge/Free_to_Use-Bring_Your_Own_Gemini_Key-0EA5E9?style=for-the-badge)](https://aistudio.google.com/apikey)
[![License](https://img.shields.io/badge/Source_Code-Closed_Source_%7C_Proprietary-334155?style=for-the-badge)](./LICENSE)

<br />

<a href="https://tutor.zyrenframe.com">
  <img src="https://tutor.zyrenframe.com/og-image.png" alt="ŽYREN AI Tutor — Real-Time Multimodal Socratic Learning Platform" width="100%" />
</a>

<br />

> **Public Showcase, Documentation & Feedback Hub** — This repository is the official public home for **ŽYREN AI Tutor** releases, roadmap, bug reports, and feature requests. The application source code is **closed-source and proprietary** (All Rights Reserved).

[Try ŽYREN Live](https://tutor.zyrenframe.com) · [Get a Free Gemini API Key](https://aistudio.google.com/apikey) · [Report a Bug](../../issues/new?template=bug_report.yml) · [Request a Feature](../../issues/new?template=feature_request.yml) · [Roadmap](./ROADMAP.md)

</div>

---

## Why ŽYREN AI Tutor?

Most AI tools answer your questions in a static wall of text.
A great teacher **talks with you in real time, draws on the board while explaining, sees your work, and lets you interrupt mid-sentence whenever something clicks — or doesn't.**

**ŽYREN AI Tutor** combines natural low-latency voice conversation, live vision, and an interactive multi-slide Study Board inside a single browser workspace — running **directly from your browser to Google Gemini Live** using your own free Gemini API key.

---

## Visual Tour

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://tutor.zyrenframe.com/showcase/demo-math-graph.png" alt="Live Math & AI Visual Spotlight" width="100%" />
      <br />
      <strong>Live KaTeX Math &amp; Visual Spotlights</strong>
    </td>
    <td align="center" width="50%">
      <img src="https://tutor.zyrenframe.com/showcase/demo-3d-surface.png" alt="Interactive 3D WebGL Surfaces" width="100%" />
      <br />
      <strong>Interactive 2D Plots &amp; 3D WebGL Surfaces</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://tutor.zyrenframe.com/showcase/demo-python-live.png" alt="In-Browser Python Execution via Pyodide WASM" width="100%" />
      <br />
      <strong>Real In-Browser Python Execution (WASM)</strong>
    </td>
    <td align="center" width="50%">
      <img src="https://tutor.zyrenframe.com/showcase/demo-tools-grid.png" alt="Interactive DAG Diagrams and YouTube Vision Co-Learning" width="100%" />
      <br />
      <strong>DAG Diagrams, YouTube Co-Learning &amp; 50+ Tools</strong>
    </td>
  </tr>
</table>

---

## Key Capabilities (v1.0)

| Capability | What You Can Do Live |
| :--- | :--- |
| **Natural Real-Time Voice** | Speak naturally in any language (Auto-Detect or locked primary language), interrupt mid-sentence anytime, choose from 70+ voices, or switch to Silent Board-First mode. |
| **Interactive Multi-Slide Study Board** | AI writes formatted KaTeX math, steps, tables, and notes live while speaking; click any item to edit, draw freely with shapes/undo/redo, reorder or insert slides, and export PNG/PDF or `.aitutor` files. |
| **Animated Step-by-Step Math** | Watch algebraic and calculus derivations unfold step-by-step with Play, Replay, Speed, and Scrub controls. |
| **2D & 3D Mathematical Graphs** | Plot live 2D functions with shaded integrals, moving tangents, Riemann sums, Venn diagrams, and interactive 3D WebGL surfaces `z = f(x, y)`. |
| **Auto-Layout Diagrams** | Generate clean, zero-overlap flowcharts, DAGs, trees, mindmaps, timelines, cycles, sequences, and ERDs with live in-place editing. |
| **In-Browser Live Code Sandbox** | Write and run real **Python (Pyodide WebAssembly)**, JavaScript, and HTML right on the board with AI line-by-line annotations and instant review. |
| **Instant Interactive Quizzes** | Multiple choice, true/false, fill-in-the-blank, ordering, matching, and short-answer assessments graded live by voice or click. |
| **Live Vision & Multimodal Study Planner** | Upload PDFs, images, videos, or YouTube links — or share your screen/webcam. Turn any PDF or topic into a structured multi-lesson Study Path with prepared slides. |
| **Cognitive Mastery Memory** | Local-first spaced-repetition mastery tracking (Levels 0–5) that remembers concepts, misconceptions, and review checkpoints across sessions. |

---

## How It Compares

| Feature | Traditional AI Chat | ŽYREN AI Tutor (v1.0) |
| :--- | :---: | :---: |
| Real-time voice + natural barge-in interruptions | Limited / separate mode | **Native & Always-Synced** |
| Simultaneous whiteboard writing & visual pointing | Static text blocks | **Live 1920×1080 Canvas + 4 Pointer Styles** |
| Interactive 2D/3D math graphs & animated derivations | Static images / text | **Interactive WebGL + Step Player** |
| Real code execution alongside explanations | Copy-paste elsewhere | **Built-In In-Browser Python/JS Sandbox** |
| PDF / Video / Screen-share multimodal study path | Manual prompting | **Automated Lesson Path + Prepared Slides** |
| Subscription / paywall | Monthly subscription | **Free (Bring Your Own Free Gemini Key)** |

---

## Quick Start (Under 60 Seconds)

1. **Open the live app:** [https://tutor.zyrenframe.com](https://tutor.zyrenframe.com)
2. **Connect a free Google Gemini API key:** Click **Get API Key** to create one at [Google AI Studio](https://aistudio.google.com/apikey), paste it once, and click **Verify & Activate**.
3. **Start learning live:** Click **New Whiteboard** (or drop a PDF into the **Study Planner**) and hit **Talk** — or type/upload directly in the bottom dock.

---

## Privacy-First Direct Architecture

ŽYREN AI Tutor is engineered with a **browser-direct BYOK (Bring Your Own Key)** design:

```mermaid
flowchart LR
  User["Learner Browser\n(Whiteboard, Audio, 3D WebGL, Pyodide WASM)"]
  Gemini["Google Gemini Live API\n(Direct Encrypted WebSocket)"]
  Local["Local Browser Storage\n(API Key & Session Vault)"]

  User <-->|"Direct Real-Time Voice, Vision & Tools"| Gemini
  User <-->|"Private Local Persistence"| Local
```

- **Your API key stays on your device:** Stored privately in your browser storage and sent directly from your browser to Google's official API — never stored on our servers.
- **No session queue or concurrency wall:** Because your browser connects directly to Google Gemini Live, sessions scale cleanly with zero shared-server bottlenecks.
- **Offline / Standalone Board:** You can also open the Study Board in Standalone Mode anytime to draw, write notes, and organize slides without connecting a key.

For full privacy & vulnerability disclosure details, see [SECURITY.md](./SECURITY.md).

---

## Feedback, Bug Reports & Roadmap

This is **v1.0**, and genuine user feedback directly shapes every upcoming release:

- **Found a bug?** Open a structured [Bug Report](../../issues/new?template=bug_report.yml).
- **Have an idea or subject workflow request?** Submit a [Feature Request](../../issues/new?template=feature_request.yml).
- **Curious what's coming next?** Check the [Public Roadmap](./ROADMAP.md) (including Multi-Device Group Study Rooms in `v1.1`).

If you find ŽYREN AI Tutor helpful, consider leaving a **Star** on this repository to follow upcoming releases.

---

## License & Intellectual Property

**ŽYREN AI Tutor** is proprietary, closed-source software developed by **Mohamed Abouzaid** (**ŽYREN FRAME**).

- Copyright © 2026 Mohamed Abouzaid / ŽYREN FRAME. **All Rights Reserved.**
- This repository contains public documentation, visual showcase assets, release notes, and issue tracking only. No source code is published here, and no license is granted to copy, reverse-engineer, redistribute, or create derivative works. See [LICENSE](./LICENSE) for full terms.

<div align="center">
  <sub>Built by <a href="https://github.com/MONaser04">Mohamed Abouzaid</a> · <strong>ŽYREN FRAME</strong> · <a href="https://tutor.zyrenframe.com">tutor.zyrenframe.com</a></sub>
</div>
