# 🧩 Live Puzzle — MediaPipe Hand Tracking Game

A webcam-based puzzle game where you use natural hand gestures in real-time to frame, slice, and solve a 3×3 jigsaw puzzle — no mouse or keyboard required.

![HTML5](https://img.shields.io/badge/HTML5-Single_File-E34F26?logo=html5&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands_v0.4-4285F4?logo=google&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Table of Contents

1. [Project Structure](#1-project-structure)
2. [Tech Stack & Execution Guide](#2-tech-stack--execution-guide)
3. [Quick Start / User Guide](#3-quick-start--user-guide)

---

## 1. Project Structure

```
puzzle/
├── index.html    ← Entire application (HTML + CSS + JS, single-file)
└── README.md     ← This document
```

### Architecture Overview

The application is a **zero-dependency, single-file SPA** built on a single `<canvas>` element with a unified `requestAnimationFrame` render loop. All rendering, game logic, and gesture processing happen within one tightly-coupled pipeline.

#### Component Map

```
┌──────────────────────────────────────────────────────────────────┐
│                     MediaPipe Hands (CDN)                       │
│              Asynchronous ML inference callback                 │
└──────────────────┬───────────────────────────────────────────────┘
                   │ writes to shared object
                   ▼
┌──────────────────────────────────────────────────────────────────┐
│  §4  GESTURE ENGINE                                             │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │ hand = { smoothX, smoothY, isPinching, wasPinching, … }  │   │
│  │ • LERP smoothing (α = 0.35) eliminates landmark jitter   │   │
│  │ • Pinch detection: dist(LM4, LM8) < 0.05 (normalised)   │   │
│  │ • Edge events: onPinchStart() / onPinchEnd()             │   │
│  └───────────────────────────────────────────────────────────┘   │
└──────────────────┬───────────────────────────────────────────────┘
                   │ reads shared state
                   ▼
┌──────────────────────────────────────────────────────────────────┐
│  §8  RENDER LOOP  (requestAnimationFrame @ 60 FPS)              │
│                                                                  │
│  1. Invalidate per-frame caches (grid layout)                    │
│  2. Update continuous cursor tracking                            │
│  3. Update reset-button hold timer                               │
│  4. Clear canvas                                                 │
│  5. Dispatch to state-specific renderer ──┐                      │
│  6. Draw chrome (reset button, cursor,    │                      │
│     toast, hand status)                   │                      │
│                                           │                      │
│  ┌───────────────────┐  ┌─────────────┐  │  ┌────────────────┐  │
│  │ STATE: FRAMING    │  │ STATE:      │  │  │ STATE: WON     │  │
│  │ • Live video feed │  │ PLAYING     │  │  │ • Full image   │  │
│  │ • Selection box   │  │ • Grid +    │  │  │ • Victory FX   │  │
│  │   with validation │  │   pieces    │  │  │ • Move count   │  │
│  │ • Corner brackets │  │ • Drag/drop │  │  │                │  │
│  │ • Dimension label │  │ • Snap-to-  │  │  │                │  │
│  │                   │  │   grid      │  │  │                │  │
│  └───────────────────┘  └─────────────┘  │  └────────────────┘  │
│                              ▲           │          ▲            │
└──────────────────────────────┼───────────┘──────────┼────────────┘
                               │                      │
┌──────────────────────────────┴──────────────────────┴────────────┐
│  §3  STATE MACHINE                                               │
│                                                                  │
│   FRAMING ──[valid 600×600+ capture]──▶ PLAYING                  │
│                                          │                       │
│                                     [all correct]                │
│                                          │                       │
│                                          ▼                       │
│   FRAMING ◀──[hold Reset 2s]────────── WON                      │
│       ▲                                  │                       │
│       └──────[hold Reset 2s]─────────────┘                       │
│                  (from PLAYING)                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Key Design Decisions

| Decision                        | Rationale                                                                                                                                                          |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Single `<canvas>`**           | Zero DOM mutations in the hot render path. Eliminates layout thrashing, reflows, and composite-layer overhead that 9+ DOM elements would cause.                    |
| **Cached grid layout**          | `gridLayout()` is called 5-8× per frame across logic + render. A per-frame cache (invalidated at frame start) prevents repeated object allocation and GC pressure. |
| **LERP cursor smoothing**       | MediaPipe landmarks fluctuate ±3-5px between frames. The smoothing formula `smoothed += α × (raw − smoothed)` with α=0.35 balances responsiveness with stability.  |
| **Pre-rendered piece textures** | 9 offscreen `<canvas>` elements are created _once_ at capture time. The render loop only calls `drawImage()` — no pixel manipulation in the hot path.              |
| **Decoupled ML ↔ Render**       | MediaPipe runs asynchronously and writes to a shared `hand` state object. The rAF loop reads it. No blocking, no race conditions.                                  |
| **Manual shadow reset**         | Uses direct `ctx.shadowColor = 'transparent'` reset instead of costly `ctx.save()`/`ctx.restore()` stack operations.                                               |
| **Batched draw calls**          | Grid lines rendered in a single `beginPath()`/`stroke()` path. Corner brackets batched similarly. Minimises GPU draw-call overhead.                                |

---

## 2. Tech Stack & Execution Guide

### Technology

| Layer             | Technology                                                                                     | Purpose                                   |
| ----------------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------- |
| **Structure**     | HTML5                                                                                          | Single-file application shell             |
| **Styling**       | Inline CSS                                                                                     | Minimal fullscreen layout                 |
| **Rendering**     | Canvas 2D API                                                                                  | All game visuals at 60 FPS                |
| **Hand Tracking** | [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html) (CDN)               | Real-time 21-landmark hand detection      |
| **Camera**        | [MediaPipe Camera Utils](https://google.github.io/mediapipe/solutions/camera_utils.html) (CDN) | Webcam capture and frame-feed to ML model |

### Requirements

- A modern browser (Chrome 90+, Edge 90+, Firefox 100+, Safari 16+)
- A webcam
- HTTPS or `localhost` (required for `getUserMedia` API)

### Running Locally

**Option A — Direct file open (simplest):**

```bash
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

> **Note:** Some browsers block `getUserMedia` on `file://` URLs. If the camera doesn't activate, use Option B.

**Option B — Local HTTP server (recommended):**

```bash
# Using Python (pre-installed on macOS/Linux)
cd puzzle
python3 -m http.server 8000

# Using Node.js
npx serve .

# Using PHP
php -S localhost:8000
```

Then open **http://localhost:8000** in your browser.

**Option C — VS Code Live Server:**

1. Install the **Live Server** extension
2. Right-click `index.html` → **Open with Live Server**

### Browser Permissions

On first load, the browser will request **camera access**. You must **Allow** it. The loading spinner will display until the MediaPipe model initialises and the first hand-tracking result arrives.

---

## 3. Quick Start / User Guide

### Game Flow

The game has three phases:

#### Phase 1 — Framing 🖼️

> _Select an area of the live webcam feed to turn into your puzzle._

1. Hold your hand in front of the camera so the cursor appears
2. **Pinch** your thumb and index finger together (the cursor becomes a solid dot)
3. While pinching, **drag** to draw a selection rectangle over the video feed
4. The border turns **green** when the box is large enough (≥ 600 × 600 px)
5. **Release** your pinch to capture the area

If the box is too small, you'll see a red warning — just try again.

#### Phase 2 — Playing 🧩

> _Swap pieces to reassemble the original image._

1. The captured image is sliced into a **3×3 grid** (9 pieces) and scrambled
2. **Pinch** on a puzzle piece to pick it up (it lifts with a shadow effect)
3. **Drag** it over another piece's slot
4. **Release** to swap the two pieces
5. Correctly placed pieces glow green
6. A small **reference thumbnail** appears at the bottom-right corner

#### Phase 3 — Victory 🎉

> _All 9 pieces are in their correct positions!_

The completed image is displayed with a glowing border and your total move count.

### Controls Reference

| Gesture                                        | Action                                               |
| ---------------------------------------------- | ---------------------------------------------------- |
| **Open hand**                                  | Move cursor (ring indicator)                         |
| **Pinch** (thumb + index together)             | Grab / interact (solid dot indicator)                |
| **Pinch + Drag**                               | Draw selection box (Framing) or move piece (Playing) |
| **Pinch + Hold over Reset button** (2 seconds) | Reset game — returns to Framing phase                |

### Tips

- Hold your hand **30-60 cm** from the camera for best tracking accuracy
- Move **smoothly** — the LERP smoothing will handle micro-jitter
- Use a **well-lit** environment for reliable hand detection
- If the cursor disappears, ensure your full hand is visible in the webcam frame

---

_Built as a single-file, zero-build, zero-dependency web application._
