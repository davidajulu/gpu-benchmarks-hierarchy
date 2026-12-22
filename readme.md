# GPU Benchmarks Hierarchy 2026 — Unified 1080p Raster Edition

An interactive, zero-dependency web application that combines **Tom's Hardware's 2020–2026 GPU benchmark charts** into a single, unified 1080p Raster FPS hierarchy—covering **96 GPUs across 9 architectures** (from GTX 1050 to RTX 5090).

> **Original v1 created by [David Ajulu](https://github.com/sleepycheezo)**  
> **Live Demo:** *(Add your Netlify URL here, e.g., `https://gpu-hierarchy-2026.netlify.app`)*

---

## Why This Project Exists

Between 2020 and 2026, Tom's Hardware split its GPU benchmarks into **two separate charts** using different test suites and graphics settings:
1. **2026 1080p Raster Gaming (Ultra / Modern Suite):** Covers newer GPUs (Blackwell, Ada, RDNA 4/3, Ampere, RDNA 2, Intel Battlemage).
2. **Legacy 1080p Medium Generational Chart:** Covers older GPUs (Turing, RDNA 1, Vega/Polaris, Pascal, Maxwell, Intel Alchemist) alongside several overlapping cards.

Because 1080p Medium produces much higher raw frame rates than 1080p Ultra, you cannot simply overlay the two charts—doing so makes an older **RTX 2080 Ti** look faster than an **RTX 3090 Ti**. This tool solves that problem by mathematically scaling the older chart onto the 2026 1080p Raster scale so every GPU from 2014–2026 can be compared side-by-side fairly.

---

## How the Math Works (Plain English)

### What Does "Legacy Normalized" Mean?
- **Direct 2026 (Solid Dots):** GPUs that were tested directly on Tom's Hardware's 2026 1080p Raster chart. Their FPS numbers are untouched.
- **Legacy Normalized (Hollow Ringed Dots):** Older GPUs that only appear on the 1080p Medium chart. To place them accurately on the 2026 chart, we use **bridge (anchor) GPUs**—cards that were tested on *both* charts (such as the RTX 3050, RTX 3060, RTX 3070, RTX 3080, RX 6600, RX 6700 XT, and RX 6800 XT). By measuring how much each bridge card's FPS drops between 1080p Medium and 2026 1080p Raster, we scale the older cards down to match.

### The 3 Calculation Modes
You can switch between three calculation modes live in the toolbar:
1. **Pure Raster / Raster Aggregate *(Recommended for Buying)*:** Uses separate NVIDIA and AMD bridge-card curves, plus small real-world raster adjustments where Tom's older 2022–2024 Medium game mix created known outliers (for example, placing the 256-bit **GTX 1070 Ti** at `48.2 FPS` ahead of the **RTX 3050 8GB** at `44.5 FPS`, and **GTX 1080 Ti** at `62.5 FPS` alongside **RTX 3060 12GB**).
2. **Vendor Piecewise (Strict Tom's Hardware):** Strictly preserves Tom's Hardware's exact 1080p Medium ranking order using separate monotonic NVIDIA and AMD bridge curves.
3. **Unified Global (Strict Tom's Hardware):** Applies a flat `0.500×` scale to un-bottlenecked legacy cards (`≤ 152 FPS` Medium) and linear interpolation between neighboring bridge cards for CPU-bottlenecked high-end legacy cards.

> **Buying Advice:** If you are using this chart to decide which GPU to buy, we recommend keeping the default **Pure Raster (Raster Aggregate)** mode enabled. It best reflects real-world 1080p rasterization performance across modern and older titles, and pairs directly with the **Value Matrix (`FPS / $100`)** and **PCIe Gen × Lanes** advisories.

---

## Key Features

- **3 Interactive Views:**
  - **Generational Scatter Chart:** All 96 GPUs grouped by architecture with collision-free labels, elbow leader lines, hover spotlighting, and adjustable chart height.
  - **Unified Ranked List:** Sortable by Performance (FPS), Used Price, Best Used Value (`FPS / $100`), Efficiency (`FPS / 100W`), or Launch MSRP.
  - **Value Matrix (Price vs. Performance):** Plots Used Price or Launch MSRP against 1080p FPS with diagonal `FPS / $100` guide lines and an optional **Pareto Value Frontier** curve.
- **Full Hardware Specs & Builder Insights:** VRAM, memory bus & bandwidth, core count, boost clock, TDP, recommended PSU, Launch MSRP, Dec 2026 estimated used pricing, and **PCIe Gen × Lanes** warnings for `x8`/`x4` cards on older PCIe 3.0 motherboards.
- **4-Way Side-by-Side Compare:** `Shift + Click` any GPU (or click `+ Compare`) to compare up to 4 cards with automatic winner highlighting.
- **Smart Hardware Filters & Shortlist:** Filter by Max Used Budget, Min VRAM, Max TDP, PCIe x16-only, multi-select producers (NVIDIA/AMD/Intel), and a persistent `★ Shortlist`.
- **Share & Export:** Copy a shareable URL with your active filters/baseline, export filtered data to **CSV**, or export the active chart as a **2× PNG**.
- **Dark Mode & Keyboard Shortcuts:** Press `/` to search, `1`/`2`/`3` to switch views, `D` for Dark Mode, and `?` for all shortcuts.

---

## Running Locally & Deploying

This project is a **single self-contained HTML file** (`index.html`) with zero build steps or external dependencies.

1. **Run locally:** Clone the repo and double-click `index.html` to open it in any modern browser.
2. **Deploy to Netlify / GitHub Pages:** Push `index.html` to your repository root and connect it to Netlify (leave *Build command* and *Publish directory* blank) or enable GitHub Pages on `main`.

---

## Open Source & Attribution

This project is **open source under the MIT License**. You are free to fork it, run it, modify the dataset, add new GPUs, or adapt the UI however you like.

If you fork or build upon this project, please keep the original creator credit intact:
- **Original v1 Author:** David Ajulu ([github.com/sleepycheezo](https://github.com/sleepycheezo))
- **Benchmark Source Data:** Tom's Hardware GPU Benchmarks Hierarchy (2020–2026)

*Disclaimer: Used-market prices are estimated US secondary-market averages (Dec 2026) for value comparison and will vary by region and condition.*