# Porsche — Digital Experience

An interactive Porsche showcase and vehicle configurator web application built with React, TypeScript, Vite, Tailwind CSS, GSAP, Lenis, and Motion.

---

## Overview

**Porsche — Digital Experience** delivers a dark, motorsport-inspired editorial showcase across six dedicated views—combining a full-screen hero video, scroll-choreographed storytelling, expandable model specifications, an interactive 3D vehicle configurator, telemetry visualizations, and a reservation review flow.

---

## Features

- **Cinematic Intro & Global UX**
  - **Intro Sequence** (`IntroSequence`): Full-screen reveal featuring the Porsche crest and tagline before entering the site.
  - **Smooth Scrolling** (`SmoothScroll`): Lenis smooth wheel scrolling synchronized with GSAP ScrollTrigger.
  - **Custom Desktop Cursor** (`CustomCursor`): Smoothly interpolated ring-and-dot cursor on non-touch devices.
  - **Synthesized Web Audio** (`AudioManager`): Opt-in Web Audio API sound cues for UI clicks, performance package rev cues, and reservation confirmation.
  - **Page Transitions** (`PageTransition`) & **Magnetic Buttons** (`MagneticButton`).

- **Pages & Routes**
  - **`/` — Landing (`Landing.tsx`)**: Full-viewport hero video (`/assets/hero-video.mp4`), scroll narrative, animated speed streaks, and featured lineup preview.
  - **`/models` — Model Lineup (`Models.tsx`)**: Detailed showcase for the **911 GT3 RS**, **911 Carrera T**, **718 Cayman GT4 RS**, **Taycan Turbo S (Electric)**, and **Cayenne Turbo GT**, with expandable specification sheets.
  - **`/configurator` — Configurator (`Configurator.tsx`)**: Step-by-step model picker, embedded 3D Sketchfab model viewer, exterior colour swatches, wheel styles, interior trims, performance packages, and live total price calculation saved to `localStorage`.
  - **`/performance` — Performance Lab (`PerformanceLab.tsx`)**: Animated power, torque, top-speed, and redline bars paired with a scroll-driven acceleration readout.
  - **`/technology` — Technology (`Technology.tsx`)**: Breakdown of Active Aerodynamics, Carbon Monocoque, Rear-Axle Steering, and Torque Vectoring.
  - **`/buying` — Ownership / Reservation (`BuyingFlow.tsx`)**: Reads the saved build from `localStorage` (`porsche-current-config`) for final review and reservation confirmation.

---

## Tech Stack

- **Framework & Build:** React 19, TypeScript, Vite 7
- **Routing:** React Router v7 (`react-router-dom`)
- **Styling & UI:** Tailwind CSS v4, `shadcn/ui`, `@base-ui/react`, `lucide-react`
- **Motion & Scroll:** `motion`, `gsap` (`ScrollTrigger`), `@studio-freight/lenis`
- **3D & Embeds:** Sketchfab 3D model embeds (plus `three`, `@react-three/fiber`, `@react-three/drei`)

---

## Project Structure

```text
.
├── README.md
└── porsche_vv/
    ├── index.html
    ├── package.json
    ├── vite.config.ts
    ├── public/
    │   └── assets/                  # Local images & hero-video.mp4
    └── src/
        ├── App.tsx                  # Root router & global providers
        ├── index.css                # Theme tokens, typography & utility styles
        ├── components/
        │   ├── core/                # Navbar, Footer, AudioManager, SmoothScroll, CustomCursor, etc.
        │   ├── landing/             # HeroSection, ScrollNarrative, SpeedTransition, ModelsPreview
        │   └── ui/                  # shadcn/ui primitives
        └── pages/                   # Landing, Models, Configurator, PerformanceLab, Technology, BuyingFlow
```

---

## Getting Started

### Prerequisites

- **Node.js** 18+ (recommended LTS)
- **npm**

### Installation & Local Development

```bash
cd porsche_vv
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`).

### Available Scripts

Run these inside `porsche_vv/`:

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check (`tsc -b`) and build for production |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the project |

---

## Notes

- The Configurator embeds interactive 3D models via Sketchfab and loads Google Fonts (`Outfit` and `Inter`), which require an active internet connection.
- Reservation state in `/buying` is persisted client-side via `localStorage` (`porsche-current-config`).
