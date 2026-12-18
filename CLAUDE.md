# Project Instructions: Summative Pharmacology & EBM Assessments

### 1. Context & Purpose
- **Domain:** University pharmacology & Evidence-Based Medicine (EBM) summative assessments (New Zealand / UK English, `lang="en-NZ"`).
- **Framing:** All drug names, trial datasets, doses, and clinical scenarios are strictly fictional academic models created for university exam assessment.
- **Assessment Security Model:** This is an invigilated, 3-hour summative practical exam. Students interact with the web workbench (`index.html`) on screen to search, screen, inspect trial excerpts, and compute synthesis metrics, while writing all final answers by hand in a matched printed Answer Booklet.
- **Strict No-Answer-Leakage Rule:** The student-facing web workbench (`index.html`) MUST NOT contain answer keys, model answers, AI hints, or "Check Answer" feedback popups. All solutions live exclusively in `Marker_Answer_Key_and_Rubric.html`.

### 2. Zero-Admin & Offline Architecture
- **Self-Contained Single HTML Files:** Each file (`index.html`, `Student_Answer_Booklet.html`, `Marker_Answer_Key_and_Rubric.html`) must be completely self-contained with embedded `<style>` and `<script>` tags in the repository root.
- **No External Dependencies:** Do NOT use `npm`, `yarn`, `pip`, `brew`, CDNs, external fonts, or external frameworks. Draw all diagrams (PRISMA 2020 flowcharts, Forest Plots) using inline SVG or HTML5 `<canvas>`. Every file must work 100% offline when opened straight from disk.

### 3. Screen Workbench Visual Standards (`index.html`)
- **CSS Variables & Palette:** Match the clean academic design of the `lab-simulations` repository:
  - `--bg: #f8fafc`, `--card-bg: #ffffff`, `--text-main: #1e293b`, `--text-muted: #475569`, `--border: #e2e8f0`, `--accent: #1d4ed8`, `--secondary: #0f766e`, `--danger: #dc2626`.
- **Typography:** System font stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`) with `line-height: 1.65` and `font-variant-numeric: tabular-nums` for all data tables and statistical readouts.
- **Top Bar & Timer:** A dark `.top-bar` (`#0f172a`) displaying the exam title, a live 3-hour (`180:00`) start/pause countdown timer, and quick navigation tabs across the exam stages.
- **Booklet Sync Badges:** Every interactive task and checkpoint must display a prominent, high-contrast badge (e.g., `Write in Answer Booklet: Q2(a)`) matching the exact question numbering in `Student_Answer_Booklet.html`.
- **Responsive Layout:** Clean card layout (white background, `1px solid var(--border)`, `10–12px` border-radius, subtle shadow) that stacks cleanly on smaller screens (`<900px`).

### 4. Print & PDF Booklet Standards (`Student_Answer_Booklet.html` & `Marker_Answer_Key_and_Rubric.html`)
- **A4 Print Layout:** Format using `@page { size: A4; margin: 18mm; }` and dedicated `@media print` rules.
- **Pagination Control:** Apply `page-break-inside: avoid` on question blocks, tables, and diagrams so boxes never split awkwardly across pages.
- **Handwriting Space:** Provide generous bordered answer boxes, crisp horizontal ruled lines (`border-bottom: 1px solid #cbd5e1`) for written explanations, structured blank matrices for PRISMA/RoB 2, and clean grid boxes for hand calculations.
- **Screen Print Helper:** Include a floating **"Print / Save as A4 PDF"** button at the top of the page wrapped in `.no-print { display: none; }` during printing.

### 5. Execution & Synchronization Rules
- **Single Source of Truth:** Plan all 14 mock study IDs (`STD-01` to `STD-14`), exact event counts, PRISMA totals, RoB 2 domain ratings, and question codes (`Q1a`–`Q5b`) first so `index.html`, `Student_Answer_Booklet.html`, and `Marker_Answer_Key_and_Rubric.html` are 100% synchronized.
- **Autonomous Single-Pass Execution:** Write complete, valid, syntax-checked HTML files with zero placeholders or `// TODO` blocks.
