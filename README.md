# AZ-900 Exam Trainer

A self-contained, privacy-first web application for studying the Microsoft Azure Fundamentals (AZ-900) certification. Built as a personal project to demonstrate full-stack React development, data pipeline design, and offline-first architecture.

🔗 **Live Demo:** [az900-study-guide.netlify.app](https://az900-study-guide.netlify.app)  
📂 **Source:** [github.com/kingsilent47/az900-study-guide](https://github.com/kingsilent47/az900-study-guide)

---

## What it does

- **1,000+ curated questions** extracted, cleaned, and parsed from official Microsoft exam study materials.
- **Topic-weighted mock exams** that mirror the published AZ-900 objective split (Cloud Concepts, Architecture, Governance, Security).
- **Instant feedback** or **blind review** mode with detailed explanations for every answer.
- **Progress tracking** stored entirely in `localStorage` — no accounts, no servers, no telemetry.
- **Offline mode** via a custom Service Worker (take tests on a plane).
- **Dark mode** with system-preference detection and persistent theme storage.
- **Mobile-first responsive design** with 44px touch targets and safe-area insets.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 18 (functional components, hooks) |
| Routing | React Router v6 |
| State | React Context + `useReducer` (no Redux) |
| Styling | Vanilla CSS with design tokens (no Tailwind, no Bootstrap) |
| Build | Create React App |
| Hosting | Netlify (CI/CD via GitHub) |
| Data | Static JSON → runtime parsing → IndexedDB-style localStorage |

---

## Architecture Highlights

### 1. Runtime Question Pipeline
Questions are not bundled into the JavaScript bundle. They live in `public/questions.json` and are fetched at runtime. The app parses the raw text, normalizes the data, **deduplicates entries**, and tags them to domains via keyword matching. This keeps the JS bundle small and lets non-developers add questions without rebuilding the app.

### 2. Deterministic Shuffle
A custom seeded PRNG (xorshift32) ensures that a given seed produces the same question order — useful for reproducible test runs and debugging.

### 3. Offline-First Service Worker
A hand-written service worker uses a **cache-first** strategy for the app shell and **network-first** for `questions.json`, so the app loads instantly offline but still picks up new questions when online.

### 4. Zero-Dependency Design System
All styling is done with CSS custom properties. No UI library, no gradient generators, no pill-shaped buttons — just a flat, accessible design system with strict 4px/8px/12px radii and WCAG-compliant contrast in both light and dark modes.

### 5. Topic Filtering via URL
Topic tests are driven by URL params (`/quiz/cloud`) rather than global state, making links shareable and bookmarkable.

---

## Running Locally

```bash
git clone https://github.com/kingsilent47/az900-study-guide.git
cd az900-study-guide
npm install
npm start
