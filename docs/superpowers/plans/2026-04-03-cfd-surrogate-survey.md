# CFD Surrogate Survey (Revised) — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rewrite the surrogate model survey as a dual-narrative paper focused on DL surrogates for CFD simulation, using PhysicsNeMo datacenter thermal as the running example. ~28-32 pages, Traditional Chinese, ~50-60 references.

**Architecture:** Replace old 7-chapter structure with new 6-chapter structure. Reuse existing LaTeX infrastructure (preamble_zh.tex, BibLaTeX/Biber). Update references.bib (remove irrelevant, add new). Write all chapters in Traditional Chinese with English technical terms.

**Tech Stack:** LaTeX (XeLaTeX), BibLaTeX, Biber, TikZ

---

## Task 1: Clean Up and Restructure Project

**Files:**
- Delete: `chapters_zh/01-introduction.tex` through `07-conclusion.tex`
- Delete: `chapters/01-introduction.tex` through `07-conclusion.tex`
- Modify: `main_zh.tex`
- Create: `chapters_zh/01-why-simulate.tex` (stub)
- Create: `chapters_zh/02-reduced-order.tex` (stub)
- Create: `chapters_zh/03-dl-enters-physics.tex` (stub)
- Create: `chapters_zh/04-beyond-regular-grids.tex` (stub)
- Create: `chapters_zh/05-foundation-models.tex` (stub)
- Create: `chapters_zh/06-comparison-outlook.tex` (stub)

- [ ] **Step 1: Delete old chapter files**

```bash
rm -f chapters/01-introduction.tex chapters/02-classical-methods.tex chapters/03-physics-informed.tex chapters/04-neural-operators.tex chapters/05-foundation-models.tex chapters/06-taxonomy-comparison.tex chapters/07-conclusion.tex
rm -f chapters_zh/01-introduction.tex chapters_zh/02-classical-methods.tex chapters_zh/03-physics-informed.tex chapters_zh/04-neural-operators.tex chapters_zh/05-foundation-models.tex chapters_zh/06-taxonomy-comparison.tex chapters_zh/07-conclusion.tex
```

- [ ] **Step 2: Update `main_zh.tex`**

Replace the document with new title, abstract, and chapter includes. The abstract should reflect the new focus: DL surrogates for CFD, dual narrative, PhysicsNeMo datacenter case study. Keep preamble_zh.tex include. Add a `\usepackage{tcolorbox}` in preamble_zh.tex for the practitioner sidebar boxes.

New title: `深度學習取代 CFD 模擬：從降階模型到基礎模型的技術演進`

New abstract (繁體中文): Focus on how DL progressively learned to replace CFD solvers, the problem→solution spiral, dual narrative with PhysicsNeMo datacenter thermal, ~50-60 references.

Chapter includes:
```latex
\include{chapters_zh/01-why-simulate}
\include{chapters_zh/02-reduced-order}
\include{chapters_zh/03-dl-enters-physics}
\include{chapters_zh/04-beyond-regular-grids}
\include{chapters_zh/05-foundation-models}
\include{chapters_zh/06-comparison-outlook}
```

- [ ] **Step 3: Add tcolorbox to preamble_zh.tex**

Add after the xeCJK block:
```latex
% === Practitioner Sidebar ===
\usepackage[most]{tcolorbox}
\newtcolorbox{practitioner}{
  colback=gray!5, colframe=gray!50, title={\small\sffamily 實踐者視角},
  fonttitle=\bfseries, boxrule=0.5pt, arc=2pt, left=6pt, right=6pt, top=4pt, bottom=4pt
}
```

- [ ] **Step 4: Create 6 chapter stubs**

Each stub follows the pattern:
```latex
\section{章節標題}
\label{sec:label}

% 待撰寫
```

Stubs:
- `chapters_zh/01-why-simulate.tex`: `\section{為什麼要模擬？}` `\label{sec:why-simulate}`
- `chapters_zh/02-reduced-order.tex`: `\section{傳統降階方法：用數學壓縮物理}` `\label{sec:reduced-order}`
- `chapters_zh/03-dl-enters-physics.tex`: `\section{深度學習進入物理模擬}` `\label{sec:dl-enters}`
- `chapters_zh/04-beyond-regular-grids.tex`: `\section{突破規則網格的限制}` `\label{sec:beyond-grids}`
- `chapters_zh/05-foundation-models.tex`: `\section{從單任務到基礎模型}` `\label{sec:foundation}`
- `chapters_zh/06-comparison-outlook.tex`: `\section{比較、選型與展望}` `\label{sec:comparison}`

- [ ] **Step 5: Verify compile**

```bash
cd /Users/happydog/agaruda/surrogate-model-survey
xelatex -interaction=nonstopmode main_zh.tex && biber main_zh && xelatex -interaction=nonstopmode main_zh.tex
```

Should produce a minimal PDF with title, abstract, TOC, and 6 section stubs.

- [ ] **Step 6: Commit**

```bash
git add -A && git commit -m "restructure: replace 7-chapter layout with 6-chapter CFD surrogate focus"
```

---

## Task 2: Revise Paper List and References

**Files:**
- Modify: `notes/paper-list.md`
- Modify: `references.bib`

- [ ] **Step 1: Research and compile revised paper list**

Use web search to identify and verify papers. The new paper list must be organized by the 6 new chapters. Target ~50-60 papers total.

**Ch1 (target 3-5):** CFD fundamentals and motivation
- Ferziger & Perić textbook (Computational Methods for Fluid Dynamics)
- Versteeg & Malalasekera (intro to CFD)
- PhysicsNeMo datacenter example documentation / NVIDIA blog references

**Ch2 (target 5-8):** ROM / POD / traditional surrogates
- Berkooz, Holmes & Lumley 1993 — POD review
- Sirovich 1987 — snapshot POD
- Benner, Gugercin & Willcox 2015 — model reduction survey
- Hesthaven & Ubbiali 2018 — non-intrusive ROM with DNN
- Bui-Thanh, Willcox & Ghattas 2008 — reduced basis
- Rasmussen & Williams 2006 — GP for ML (textbook)
- Bonnet et al. 2024 — ML4CFD competition (MMGP result)

**Ch3 (target 12-15):** CNN/U-Net for physics — core chapter
- Ronneberger, Fischer & Brox 2015 — U-Net (MICCAI)
- Çiçek et al. 2016 — 3D U-Net
- Guo, Li & Iorio 2016 — CNN for steady flow prediction
- Thuerey et al. 2020 — Deep Learning for Physics Simulations (review/tutorial)
- Bhatnagar et al. 2019 — prediction of aerodynamic flow fields using CNNs
- Kashefi et al. 2021 — point-cloud deep learning for CFD
- Geneva & Zabaras 2020 — physics-informed generative adversarial networks
- Raissi, Perdikaris & Karniadakis 2019 — PINNs (as training strategy)
- Karniadakis et al. 2021 — physics-informed ML review (Nature Rev Physics)
- PhysicsNeMo datacenter papers/docs
- Tompson et al. 2017 — accelerating Euler with DL
- Ribeiro, Rehman, Ahmed & Dengel 2020 — DeepCFD (U-Net for CFD)
- Um, Brand & Fei & Thuerey 2020 — Solver-in-the-Loop

**Ch4 (target 15-20):** Neural operators, GNN, Transformer, etc.
- Keep relevant entries from previous references.bib:
  - Chen1995, Li2021fno, Lu2021 (DeepONet), Kovachki2023
  - Li2023geofno, Wen2022 (U-FNO), Tran2023 (F-FNO), Bonev2023sfno
  - Pfaff2021, SanchezGonzalez2020, Lam2023, Brandstetter2022
  - Hao2023gnot, Li2023oformer, Wu2024 (Transolver)
  - Li2023gino, Raonic2024 (CNO)
  - Takamoto2023 (PDEBench)
  - NVIDIA DoMINO paper
- Add: Pathak2022 (FourCastNet as architecture example)

**Ch5 (target 10-15):** Foundation models
- Keep: Hao2024 (DPOT), Herde2024 (Poseidon), Rahman2024 (CoDA-NO)
- Keep: Huang2024 (DiffusionPDE), Price2024 (GenCast), Mardani2025 (CorrDiff)
- Keep: Nguyen2025physix (PhysiX), McCabe2025walrus (Walrus), Alkin2025 (UPT)
- Keep: Subramanian2024 (scaling laws), McCabe2024 (MPP), Ohana2024well (The Well)
- Keep: Wang2024lno (LNO), Magnani2024 (Bayesian NO)
- Add: NVIDIA Predictor-Corrector fine-tuning paper if available

**Ch6 (target 3-5):** Comparison references
- Keep: Lu2024 (FNO vs DeepONet comparison)
- Bonnet et al. 2024 (ML4CFD competition — cross-ref Ch2)
- PhysicsNeMo documentation references

- [ ] **Step 2: Write revised `notes/paper-list.md`**

Same format as before, organized by new chapter structure. Each entry: `[BibKey]` Authors (Year). "Title." *Venue*. — One-line description.

- [ ] **Step 3: Update `references.bib`**

- Remove entries not in the new paper list (classical methods, PINNs-only, weather-only)
- Add new entries (ROM/POD, CNN for CFD, U-Net origin, etc.)
- Keep entries that carry over
- Verify all BibTeX keys match the paper list

- [ ] **Step 4: Commit**

```bash
git add notes/paper-list.md references.bib && git commit -m "refs: revise paper list and bib for CFD surrogate focus (~50-60 papers)"
```

---

## Task 3: Write Ch3 — 深度學習進入物理模擬 (Core Chapter)

Write the most important chapter first — this is where the PhysicsNeMo datacenter deep-dive lives.

**Files:**
- Modify: `chapters_zh/03-dl-enters-physics.tex`

- [ ] **Step 1: Write full chapter content**

This chapter (~5-6 pages compiled) must include:

**主線 sections:**
- §3.1 當 CNN 遇見流場（~2016-2017）
  - Guo et al. 2016: first CNN for steady flow prediction
  - Key insight: steady-state flow field = image, CNN naturally processes images
  - Limitations: no multi-scale capability, boundary layers blurred
- §3.2 U-Net：場到場映射的完美結構
  - Ronneberger 2015: U-Net from medical image segmentation
  - Why encoder-decoder + skip connections work for physics:
    - Encoder: downsampling captures global structure (large-scale circulation)
    - Decoder: upsampling recovers local detail (boundary layers, jets)
    - Skip connections: preserve high-frequency features lost in bottleneck
  - 3D U-Net extension (Çiçek 2016)
  - DeepCFD and other early U-Net for CFD works
- §3.3 輸入表示的設計空間
  - Direct coordinates vs SDF vs mesh vs point cloud
  - Why SDF is elegant: one scalar field encodes arbitrary geometry
  - Positional embeddings: helping convolutions be position-aware
- §3.4 Physics-Informed Training：用物理定律補充資料
  - PDE residual as loss term
  - When it helps (scarce data) vs when it hurts (already enough data)
  - Solver-in-the-Loop approaches

**副線 sections (using `\begin{practitioner}...\end{practitioner}` boxes):**
- After §3.2: PhysicsNeMo datacenter 3D U-Net complete teardown
  - 10 input channels (SDF + sinusoidal positional embeddings) — why each one
  - 5 output channels (u, v, w, T, p) — what they predict
  - Grid 960×96×80 — the voxelization tradeoff
  - Mask — why 24.5% of points are masked
  - Normalization — mean/std statistics
- After §3.3: Why datacenter chose SDF + positional embeddings specifically
- After §3.4: datacenter's two training modes (data-driven vs physics-informed)
  - 768 samples (data-driven) vs 64 samples (physics-informed)
  - 「為什麼這個問題選 U-Net 而不是 FNO？」— structured voxel grid is perfect for convolution, and datacenter's regular geometry doesn't need FNO's mesh-free capability

Write in 繁體中文 with English technical terms. Use `\cite{}` for all references. Use `\begin{equation}` for key formulas. Use `\begin{practitioner}...\end{practitioner}` for sidebar boxes.

- [ ] **Step 2: Compile and verify**

```bash
xelatex -interaction=nonstopmode main_zh.tex && biber main_zh && xelatex -interaction=nonstopmode main_zh.tex && xelatex -interaction=nonstopmode main_zh.tex
```

- [ ] **Step 3: Commit**

```bash
git add chapters_zh/03-dl-enters-physics.tex && git commit -m "write: Ch3 深度學習進入物理模擬 (core chapter with PhysicsNeMo deep-dive)"
```

---

## Task 4: Write Ch1 — 為什麼要模擬？

**Files:**
- Modify: `chapters_zh/01-why-simulate.tex`

- [ ] **Step 1: Write full chapter content**

~3-4 pages. Sections:

**主線：**
- §1.1 流體力學與 Navier-Stokes 方程式
  - What NS equations describe (mass, momentum, energy conservation)
  - The fundamental difficulty: nonlinear, coupled, multi-scale
- §1.2 CFD：把方程式變成可計算的
  - Discretization: FVM, FEM, spectral
  - Why it's expensive: mesh resolution × timesteps × nonlinear iterations
  - A single simulation = hours to days on HPC clusters
- §1.3 當工程師需要的不是一次模擬，而是一千次
  - Design optimization: compare hundreds of configurations
  - Uncertainty quantification: sample parameter space
  - Real-time control: decisions in milliseconds
  - The surrogate model idea: train a cheap approximation

**副線（practitioner boxes）：**
- After §1.2: 資料中心熱管理 — why temperature field prediction is critical for AI data centers
  - Power density of GB200/GB300 racks
  - Hot-aisle/cold-aisle containment
  - One OpenFOAM simulation = hours, but designers need to compare dozens of configurations
- After §1.3: 數位孿生的願景 — NVIDIA DSX Blueprint, real-time what-if exploration

- [ ] **Step 2: Compile and verify**

- [ ] **Step 3: Commit**

```bash
git add chapters_zh/01-why-simulate.tex && git commit -m "write: Ch1 為什麼要模擬"
```

---

## Task 5: Write Ch2 — 傳統降階方法

**Files:**
- Modify: `chapters_zh/02-reduced-order.tex`

- [ ] **Step 1: Write full chapter content**

~3-4 pages. Sections:

**主線：**
- §2.1 Proper Orthogonal Decomposition（POD）
  - Idea: find the dominant modes of variation in flow field snapshots
  - SVD on snapshot matrix, keep top-k modes
  - POD equation: u(x; μ) ≈ ū(x) + Σ aₖ(μ) φₖ(x)
  - Strengths: optimal linear basis, fast reconstruction
- §2.2 從 POD 到可預測的 surrogate
  - POD + interpolation/regression in parameter space
  - Reduced Basis Method (certified error bounds)
  - Gaussian Process surrogates on POD coefficients
- §2.3 黃金年代與意外的反擊
  - 2000s-2010s: ROM dominated engineering surrogate modeling
  - NeurIPS 2024 ML4CFD competition: MMGP (PCA+GP) beat all DL methods on combined metrics
  - When are traditional methods still the best choice?
- §2.4 為什麼傳統方法開始力不從心
  - High-dimensional parameter spaces
  - Strong nonlinearity (turbulence, separation)
  - Geometry variation (topology changes)
  - The door opens for deep learning

**副線：**
- After §2.2: 對 datacenter thermal，如果只有 30 種配置，POD+GP 可能就夠了
- After §2.4: 但如果你想覆蓋任意機櫃數 × 通道尺寸 × 佈局，參數空間爆炸 → DL 的機會

- [ ] **Step 2: Compile and verify**

- [ ] **Step 3: Commit**

```bash
git add chapters_zh/02-reduced-order.tex && git commit -m "write: Ch2 傳統降階方法"
```

---

## Task 6: Write Ch4 — 突破規則網格的限制

**Files:**
- Modify: `chapters_zh/04-beyond-regular-grids.tex`

- [ ] **Step 1: Write full chapter content**

~6-8 pages. This is the largest chapter. Sections:

**主線：**
- §4.1 U-Net 的天花板
  - Must voxelize everything to regular grid
  - Irregular geometry → padding, wasted computation
  - Resolution tied to training grid
- §4.2 頻域路線：Fourier Neural Operator
  - FNO Fourier layer equation
  - Resolution invariance
  - Variants: Geo-FNO, U-FNO, F-FNO, SFNO
  - FourCastNet as scaling demonstration
- §4.3 圖網路路線：直接在 mesh 上學習
  - GNS: particle-based simulation
  - MeshGraphNet: message passing on simulation mesh
  - Message passing equation
  - GraphCast: multi-mesh for planetary scale
- §4.4 注意力路線：Transformer 做算子學習
  - Galerkin Transformer
  - GNOT: heterogeneous inputs
  - OFormer: cross-attention
  - Transolver: physics-aware slicing, SOTA on 6 benchmarks
- §4.5 點雲與混合路線
  - DoMINO: multi-scale point cloud operator
  - GINO: SDF + graph + Fourier hybrid, 26,000× speedup
  - CNO: continuous convolutional operators
- §4.6 誰贏了？Benchmarks 的啟示
  - PDEBench key findings
  - No single method dominates
  - Trade-off summary table

**副線：**
- After §4.1: datacenter 案例中 padding 到 960×96×80 的浪費 — 24.5% 是固體/填充
- After §4.3: 「如果我的機房不是矩形？」— architecture selection guide from datacenter perspective
- After §4.6: PhysicsNeMo 中各架構的支援現狀，從 U-Net 遷移需要改什麼

- [ ] **Step 2: Compile and verify**

- [ ] **Step 3: Commit**

```bash
git add chapters_zh/04-beyond-regular-grids.tex && git commit -m "write: Ch4 突破規則網格的限制"
```

---

## Task 7: Write Ch5 — 從單任務到基礎模型

**Files:**
- Modify: `chapters_zh/05-foundation-models.tex`

- [ ] **Step 1: Write full chapter content**

~5-6 pages. Sections:

**主線：**
- §5.1 所有方法的共同限制
  - One model per PDE family
  - Retraining required for new physics
- §5.2 預訓練 PDE 求解器
  - DPOT, Poseidon, CoDA-NO, PDE-FM
  - Scaling laws (Subramanian et al.)
  - MPP, The Well dataset
- §5.3 擴散模型做物理場 surrogate
  - DiffusionPDE, CorrDiff, physics-informed diffusion
  - Why diffusion: probabilistic, UQ built-in
- §5.4 天氣預報：CFD surrogate 的 ImageNet moment
  - Brief: FourCastNet → GraphCast → GenCast trajectory
  - Focus on what it proves for CFD surrogates generally, not weather-specific details
- §5.5 最新前沿
  - PhysiX: next-token prediction for physics
  - Walrus: fluid-specific foundation model
  - Universal Physics Transformers

**副線：**
- After §5.2: 「能不能 fine-tune 到我的資料中心？」
  - Predictor-Corrector fine-tuning (NVIDIA 2025)
  - Multi-fidelity transfer
  - Reality: no datacenter thermal checkpoint yet
- After §5.5: PhysicsNeMo ecosystem positioning vs academic frontier

- [ ] **Step 2: Compile and verify**

- [ ] **Step 3: Commit**

```bash
git add chapters_zh/05-foundation-models.tex && git commit -m "write: Ch5 從單任務到基礎模型"
```

---

## Task 8: Write Ch6 — 比較、選型與展望

**Files:**
- Modify: `chapters_zh/06-comparison-outlook.tex`

- [ ] **Step 1: Write full chapter content**

~3-4 pages. Sections:

**主線：**
- §6.1 統一比較表
  - Master comparison table: Method, Year, Input repr, Architecture, Geometry flexibility, Data need, Speed, Key strength, Key limitation
  - ~15-20 methods from ROM through foundation models
- §6.2 選型指南
  - Decision heuristics based on problem characteristics
- §6.3 Open Challenges
  - OOD generalization
  - Uncertainty quantification
  - Transient simulation (current models mostly steady-state)
  - Multi-physics coupling (thermal + structural + electrical)
  - Data efficiency
- §6.4 未來方向與結語

**副線：**
- After §6.1: PhysicsNeMo datacenter 技術選型總結
  - Why 3D U-Net is the right choice for this specific problem
  - When to upgrade: geometry becomes irregular → GNN; need resolution invariance → FNO; etc.
- After §6.3: datacenter surrogate 從設計驗證到營運監控的角色轉變
  - Steady-state design tool → real-time digital twin → autonomous cooling optimization
  - Gap: transient modeling, fault prediction, mixed workloads

- [ ] **Step 2: Compile and verify**

- [ ] **Step 3: Commit**

```bash
git add chapters_zh/06-comparison-outlook.tex && git commit -m "write: Ch6 比較、選型與展望"
```

---

## Task 9: Update Timeline Figure

**Files:**
- Modify: `figures/timeline.tex`

- [ ] **Step 1: Rewrite timeline for CFD surrogate focus**

Replace the current generic timeline with a CFD-surrogate-specific one:

Milestones:
- 1987: Snapshot POD (Sirovich)
- 2015: U-Net (Ronneberger)
- 2016: CNN for flow prediction (Guo et al.)
- 2019: PINNs (Raissi et al.) — as training strategy
- 2020: MeshGraphNet (Pfaff et al.)
- 2021: FNO & DeepONet
- 2023: GraphCast, Transolver
- 2024: DPOT, GINO, PDEBench
- 2025: PhysiX, Walrus, Foundation era

Color-code by era:
- Blue: ROM era (1987-2015)
- Orange: CNN/U-Net era (2015-2020)
- Green: Neural Operators (2020-2023)
- Red: Foundation Models (2023+)

- [ ] **Step 2: Compile and verify**

- [ ] **Step 3: Commit**

```bash
git add figures/timeline.tex && git commit -m "update: timeline figure for CFD surrogate focus"
```

---

## Task 10: Final Compile, Review, and Polish

**Files:**
- All `.tex` files as needed

- [ ] **Step 1: Full end-to-end compile**

```bash
cd /Users/happydog/agaruda/surrogate-model-survey
xelatex -interaction=nonstopmode main_zh.tex && biber main_zh && xelatex -interaction=nonstopmode main_zh.tex && xelatex -interaction=nonstopmode main_zh.tex
```

Check: zero errors, zero undefined references, zero undefined citations.

- [ ] **Step 2: Citation audit**

- Verify all `\cite{}` keys exist in references.bib
- Verify no unused bib entries
- Check citation count per chapter reasonable

- [ ] **Step 3: Consistency pass**

- Terminology consistent throughout (e.g., always 代理模型 not sometimes 替代模型)
- All practitioner boxes use `\begin{practitioner}...\end{practitioner}`
- Cross-references (\cref) all resolve
- Page count in 28-32 range

- [ ] **Step 4: Commit**

```bash
git add -A && git commit -m "polish: final review, consistency and citation cleanup"
```

- [ ] **Step 5: Push to GitHub and update gh-pages**

```bash
git push origin main
```

Then rebuild PDFs and update gh-pages branch with new PDFs.
