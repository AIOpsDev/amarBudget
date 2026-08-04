# Amar Budget
### High-Performance, Local-First Budget Management System

Amar Budget is a lightweight, privacy-centric budget management tool engineered specifically for the Bangladeshi digital economy. Built on the SFRA (Single-File Reactive Application) paradigm, it eliminates backend latencies and cloud dependencies by treating the browser's local environment as the primary source of truth.

---
<!--
## Screenshots

| Dashboard Interface | Stress Test Analytics |
| :---: | :---: |
 | <img src="initial%20GUI.jpg" alt="Dashboard Interface" height="480"> | <img src="Screen%20Shot%202026-01-12%20at%2017.44.21.png" alt="Stress Test Result" height="480"> |
| *Primary User Interface* | *Data Visualization Engine* |

---
 -->
## Core Features

* **Zero-Latency Interface:** Instant state updates powered by Alpine.js reactive proxies.
* **Local-First Architecture:** Financial data is stored exclusively in `localStorage`. No server dependencies or external tracking ensures total user sovereignty.
* **Native BDT Support:** Localized currency formatting and regional UX patterns tailored for the Bangladeshi market.
* **PWA Ready:** Fully installable on mobile devices with comprehensive offline functionality via service workers.
* **Automated Analytics:** Real-time balance calculations and SVG-based trend visualization for immediate financial insights.

---

## Technical Stack

* **Logic:** Alpine.js (Directive-based reactive state management)
* **Styling:** Tailwind CSS (Utility-first framework utilizing a high-contrast bKash-inspired theme)
* **Persistence:** Web Storage API (Non-volatile JSON-serialized transaction arrays)
* **Documentation:** LaTeX (XeLaTeX engine for high-fidelity technical reporting)

---

## Project Structure

* `index.html`: The core application document containing HTML5 structure, Tailwind styling, and Alpine.js logic.
* `Report.pdf`: Comprehensive technical system report covering architectural logic, SWOT analysis, and algorithmic complexity.
* `Statement_1768218270016.pdf`: Representative sample of generated financial statements from system stress-testing.
* `Screen Shot 2026-01-12 at 17.44.21.png`: UI/UX showcase illustrating the dashboard and visualization engine.

---

## System Execution Logic

The system follows a strict linear execution flow to ensure data integrity during the persistence cycle:

1. **Trigger:** User initiates a transaction entry via the UI.
2. **Validation:** The logic layer verifies data types and category mapping.
3. **Proxy Update:** Alpine.js updates the reactive state, triggering a dependency track.
4. **DOM Patch:** The UI re-renders automatically to reflect the new state.
5. **Persistence:** The state is stringified to JSON and committed to `localStorage`.



---

## License

All rights reserved.
