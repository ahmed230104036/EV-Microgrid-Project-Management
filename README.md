# ⚡ SUT Solar-AI EV Fast-Charging Microgrid Station

> **HUM431 Project Management — Semester Project**  
> **Elsewedy University of Technology (SUT)** • Supervised by **Prof. Mahmoud Abdallah** & **Eng. Mohamed Mahmoud Noureldin**

An integrated engineering project plan, **Microsoft Project** enterprise model, **18-slide animated presentation**, and **zero-dependency interactive PM Command Center** combining WBS, CPM, 3-Point PERT, 10,000-run Monte Carlo risk simulation, Time–Cost Crashing optimization, Earned Value Management (EVM), and RACI governance.

---

## Key Project Metrics

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Activities** | `10` (`A`–`J`) | Arranged across **3 parallel engineering tracks** |
| **Critical Path** | `A → C → F → I → J` | `25 Working Days` (`Mon 21/12/2026` – `Fri 22/01/2027`) |
| **Parallel Time Saved** | `47.9%` (`23 Days`) | Compressed from `48d` sequential sum to `25d` |
| **Cost Baseline (BAC)** | `$110,000` | Plus `$11,000` (`10%`) Contingency Reserve |
| **Multi-Path PERT (`≤ 28d`)** | `87.5%` | `Z = 1.15` on Path 2 (`σ = 2.60d`) |
| **Monte Carlo (`10,000 Runs`)** | `P50=24.9d`, `P80=27.3d`, `P90=28.7d` | `85.4%` finish `≤ 28d` (`C` & `F` critical in `84.2%` of runs) |
| **Optimal Crashing Point** | `22 Working Days` (`$162,800`) | Saves `$2,200` net & `3 days` vs. `$165,000` baseline (`$2.2k/d` OH) |
| **Day-12 EVM Health** | `SPI = 1.10`, `CPI = 1.04`, `TCPI = 0.96` | Ahead of schedule (`+5%`) & under budget (`+$2,500`) |

---

## Repository Structure

| File / Folder | Description |
| :--- | :--- |
| `SUT_Interactive_CPM_Simulator.html` | **Enterprise PM Command Center v2.0** (7 tabs: Interactive AON, WBS Hierarchy, 10k Monte Carlo, Crashing Optimizer, Gantt & Resource Heatmap, EVM Cockpit, RACI & CSV/XML/JSON/PDF Export) |
| `index.html` | GitHub Pages entry point redirecting straight to `SUT_Interactive_CPM_Simulator.html` |
| `SUT_EV_Microgrid_Project.xml` | **Microsoft Project Enterprise XML** (5 WBS phases, 10 tasks, 2 milestones `M1`/`M2`, 8 named SUT resources, 13 assignments, Baseline 0, 5 PERT custom fields) |
| `SUT_EV_Project_Presentation.pptx` | **18-Slide PowerPoint Deck** with native Morph transitions, custom AI-blended backgrounds, 300-DPI charts, MS Project screenshots & Arabic speaker notes |
| `SUT_Presentation_Preview.pdf` | High-resolution PDF export of the 18-slide deck |
| `charts/` | 7 publication-grade `300 DPI` diagrams (`01_WBS_Diagram.png` through `07_Crashing_Tradeoff.png`) |
| `screenshot_*.png` | Actual Microsoft Project screenshots (`Gantt`, `Network Diagram`, `Schedule Table`) |
| `دليل_التسليم_والمناقشة.md` | Team presentation script, 8-member slide split, and oral defense Q&A guide (Arabic) |

---

## Quick Start

- **Run the Interactive Dashboard:** Open `SUT_Interactive_CPM_Simulator.html` in any modern browser (works 100% offline), or enable **GitHub Pages** on the `main` branch (`/` root) to launch it live via `index.html`.
- **Open in Microsoft Project / ProjectLibre:** `File → Open → SUT_EV_Microgrid_Project.xml` (tasks are Auto-Scheduled with Finish-to-Start links, Baseline 0, and resource assignments).

---

## Project Team (8 Members — SUT HUM431)

| # | Name | Student ID | Assigned Slides | Primary Responsibility |
| :-: | :--- | :---: | :---: | :--- |
| 1 | **Ahmed Mohamed Ibrahim** *(Lead)* | `230104036` | `1 – 3` | Project Lead, Charter & Stakeholders |
| 2 | **Bemwa Hany Alamir** | `230102396` | `4 – 5` | WBS Scope & 3-Point PERT Estimates |
| 3 | **Abdelhakim Nabil Abdelhakim** | `240103115` | `6 – 7` | AON Network & Forward/Backward Pass |
| 4 | **Amr Mohamed** | `230102167` | `8 – 10` | CPM Schedule, Gantt & PERT Probability |
| 5 | **Randa Gamal** | `230103866` | `11 – 12` | MS Project: Gantt & Network Diagram |
| 6 | **Ali Mohamed** | `230104946` | `13 – 14` | MS Project Schedule & EVM Control |
| 7 | **Philippe Mounir Philippe** | `230101303` | `15 – 16` | What-If Risk & Monte Carlo Modeling |
| 8 | **Pesenty Amgad** | `230104666` | `17 – 18` | Optimal Crashing, RACI & Summary |
