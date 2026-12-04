# The Long Way Down

An interactive, single-file parallax descent covering 111 vertical kilometers: from the edge of space (the Kármán Line at 100,000 m) down to the ocean floor (Challenger Deep at -10,935 m).

Built with zero external JavaScript dependencies, procedural SVG geometry, hardware-accelerated CSS animations, and a decoupled scroll physics loop.

---

## Features

- **Continuous 7-Stage Descent:**
  - `100 km` · **The Kármán Line** — Layered procedural starfield with low-friction parallax and interactive shooting stars.
  - `10 km` · **Cruising Altitude** — Multi-speed cloud shelves and drifting high-altitude elements.
  - `3,000 m` · **The High Ridges** — Procedural jagged mountain ranges generated from deterministic seeded pseudo-random algorithms.
  - `0 m` · **Sea Level** — Dynamic SVG sine waves marking the boundary between atmosphere and ocean.
  - `-30 m` · **The Reef** — Sunlit kelp forests, swimming fish shoals, and light shafts.
  - `-4,000 m` · **The Midnight Zone** — Pitch-black abyss with an interactive flashlight (mouse/touch tracking) to uncover 5 hidden deep-sea creatures.
  - `-10,935 m` · **Challenger Deep** — Trench ridges and final descent metrics.
- **Dynamic HUD Depth Gauge:** Fixed heads-up display calculating real-time metric altitude and ocean depth via piecewise linear interpolation against scroll position.
- **Procedural SVG Geometry:** Mountain ridges, wave crests, and kelp forests rendered algorithmically at runtime using lightweight deterministic PRNG seeds instead of static assets.
- **Micro-Interactions:**
  - Click anywhere in space to spawn shooting stars.
  - Click anywhere underwater to blow rising air bubbles.
  - Move your cursor or finger in the `-4,000 m` layer to shine a dynamic radial mask spotlight and track creature discovery count.
- **Accessibility & Performance First:**
  - Full support for `prefers-reduced-motion: reduce` by disabling scroll physics, CSS drift, and ambient SVG keyframes.
  - Uses `requestAnimationFrame` with lerped scroll positions (`y += (target - y) * factor`) and mutates exclusively `transform: translate3d(...)` to avoid layout recalculations and paint thrashing.

---

## Tech Stack

- **Markup & Styling:** Vanilla HTML5 / CSS3 (CSS Custom Properties, Flexbox, CSS Grid, SVG transforms)
- **Typography:** [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) (display) and [DM Mono](https://fonts.google.com/specimen/DM+Mono) (telemetry)
- **Scripting:** Pure Vanilla JavaScript (ES6+), self-contained IIFE, no runtime dependencies or build steps
- **Footprint:** Self-contained single-file document (`~21 KB`)

---

## Getting Started

### Local Setup
No build tools, package managers, or compilers required.

1. Clone the repository:
   ```bash
   git clone [https://github.com/iamaryankumar/paralax-scroll-01.git](https://github.com/iamaryankumar/paralax-scroll-01.git)
   cd paralax-scroll-01
