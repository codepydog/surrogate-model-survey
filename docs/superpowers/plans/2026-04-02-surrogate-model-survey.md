# Surrogate Model Survey Paper — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a ~30-38 page LaTeX survey paper tracing surrogate modeling from classical methods (1951) to foundation models (2026), with ~70-80 references.

**Architecture:** LaTeX `article` class with BibLaTeX/Biber. Chapters as separate `.tex` files included from `main.tex`. Reading notes in `notes/` directory (excluded from PDF). Build via `latexmk` wrapped in a `Makefile`.

**Tech Stack:** LaTeX, BibLaTeX, Biber, latexmk, TikZ (figures)

---

## Task 1: Scaffold LaTeX Project

**Files:**
- Create: `main.tex`
- Create: `preamble.tex`
- Create: `.latexmkrc`
- Create: `Makefile`
- Create: `.gitignore`
- Create: `chapters/01-introduction.tex`
- Create: `chapters/02-classical-methods.tex`
- Create: `chapters/03-physics-informed.tex`
- Create: `chapters/04-neural-operators.tex`
- Create: `chapters/05-foundation-models.tex`
- Create: `chapters/06-taxonomy-comparison.tex`
- Create: `chapters/07-conclusion.tex`
- Create: `figures/.gitkeep`
- Create: `tables/.gitkeep`
- Create: `references.bib`
- Create: `notes/README.md`

- [ ] **Step 1: Create `.gitignore`**

```gitignore
# LaTeX build artifacts
*.aux
*.bbl
*.bcf
*.blg
*.fdb_latexmk
*.fls
*.log
*.out
*.run.xml
*.synctex.gz
*.toc
*.lof
*.lot
*.nav
*.snm
*.vrb
*.pdf

# OS
.DS_Store
```

- [ ] **Step 2: Create `preamble.tex`**

```latex
% === Document Setup ===
\usepackage[a4paper, margin=2.5cm]{geometry}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{lmodern}

% === Math ===
\usepackage{amsmath, amssymb, amsthm}

% === Graphics & Tables ===
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{tabularx}
\usepackage{longtable}
\usepackage{multirow}

% === Colors & Links ===
\usepackage[dvipsnames]{xcolor}
\usepackage[colorlinks=true, linkcolor=NavyBlue, citecolor=ForestGreen, urlcolor=BrickRed]{hyperref}

% === Citations (BibLaTeX + Biber) ===
\usepackage[backend=biber, style=numeric-comp, sorting=nyt, maxbibnames=99]{biblatex}
\addbibresource{references.bib}

% === Figures ===
\usepackage{tikz}
\usetikzlibrary{positioning, arrows.meta, decorations.pathreplacing}
\usepackage{pgfplots}
\pgfplotsset{compat=1.18}

% === Misc ===
\usepackage{enumitem}
\usepackage{microtype}
\usepackage{cleveref}

% === Custom Commands ===
\newcommand{\ie}{i.e.\@\xspace}
\newcommand{\eg}{e.g.\@\xspace}
\newcommand{\etal}{et~al.\@\xspace}
\usepackage{xspace}
```

- [ ] **Step 3: Create `main.tex`**

```latex
\documentclass[11pt, a4paper]{article}

\input{preamble}

\title{A Survey of Surrogate Modeling: From Classical Response Surfaces to Neural Operators and Foundation Models}
\author{Survey Notes — Draft}
\date{\today}

\begin{document}

\maketitle

\begin{abstract}
Surrogate models---computationally cheap approximations of expensive simulations---have evolved from polynomial response surfaces in the 1950s to neural operators and foundation models capable of solving families of partial differential equations in real time. This survey traces the full arc of that evolution, organizing methods into four eras: classical statistical surrogates (1951--2010s), physics-informed neural networks (2017--2021), neural operators (2019--2024), and foundation models for science (2023--2026). We provide a unified taxonomy along four axes---input representation, architecture, physics integration, and generalization scope---and a comprehensive comparison of accuracy, speed, data efficiency, and applicability. The survey covers approximately 70--80 key publications and aims to give practitioners a clear map for selecting the right surrogate approach for their problem.
\end{abstract}

\tableofcontents
\newpage

\include{chapters/01-introduction}
\include{chapters/02-classical-methods}
\include{chapters/03-physics-informed}
\include{chapters/04-neural-operators}
\include{chapters/05-foundation-models}
\include{chapters/06-taxonomy-comparison}
\include{chapters/07-conclusion}

\printbibliography[heading=bibintoc, title={References}]

\end{document}
```

- [ ] **Step 4: Create chapter stub files**

Each chapter file follows this pattern (shown for `01-introduction.tex`, repeat for all 7):

`chapters/01-introduction.tex`:
```latex
\section{Introduction}
\label{sec:introduction}

% TODO: Write introduction content
% - Motivation: expensive simulation → cheap surrogate
% - Application landscape: CFD, structural, weather, materials, drug
% - Contribution: unified taxonomy 1951–2026
% - Roadmap figure (timeline)
```

`chapters/02-classical-methods.tex`:
```latex
\section{Classical Surrogate Methods (1951--2010s)}
\label{sec:classical}

% TODO: Write classical methods
% - Response Surface Methodology (Box & Wilson 1951)
% - Kriging / Gaussian Process (Matheron 1963; Sacks et al. 1989)
% - Radial Basis Functions (Hardy 1971)
% - Support Vector Regression (Vapnik 1995)
% - Multi-fidelity methods (Kennedy & O'Hagan 2000)
% - Polynomial Chaos Expansion (Xiu & Karniadakis 2002)
% - Shared limitations → transition to DL
```

`chapters/03-physics-informed.tex`:
```latex
\section{Physics-Informed Neural Networks}
\label{sec:pinns}

% TODO: Write PINNs chapter
% - Early attempts (Lagaris 1998, Psichogios 1992)
% - PINNs formalization (Raissi et al. 2019)
% - Training difficulties (Wang et al. 2021 NTK)
% - Improvements (curriculum, causal, adaptive)
% - Hybrid data + physics
% - Failure modes (Krishnapriyan 2021)
% - Transition: pointwise → operator learning
```

`chapters/04-neural-operators.tex`:
```latex
\section{Neural Operators}
\label{sec:neural-operators}

% TODO: Write neural operators chapter
% - Theoretical foundation (Chen & Chen 1995)
% - DeepONet (Lu et al. 2021)
% - FNO (Li et al. 2021)
% - FNO variants (U-FNO, Geo-FNO, F-FNO, SFNO)
% - GNN-based (MeshGraphNet, GraphCast)
% - Transformer-based (Transolver, GNOT, OFormer)
% - DoMINO (NVIDIA 2024)
% - Benchmarks (PDEBench, PDEArena)
```

`chapters/05-foundation-models.tex`:
```latex
\section{Foundation Models and Latest SOTA}
\label{sec:foundation-models}

% TODO: Write foundation models chapter
% - Pretrained PDE solvers (DPOT, MPP, Poseidon)
% - Diffusion-based surrogates (DiffusionPDE, GenCFD)
% - Multi-physics foundation (Aurora, Prithvi)
% - Weather SOTA (Pangu-Weather, GenCast, NeuralGCM)
% - LLM + Physics trends
% - Geometry-conditioned methods
% - Industrial deployment (PhysicsNeMo)
```

`chapters/06-taxonomy-comparison.tex`:
```latex
\section{Taxonomy and Comparison}
\label{sec:taxonomy}

% TODO: Write taxonomy chapter
% - 4-axis classification table
% - Master comparison table
% - Selection guide
```

`chapters/07-conclusion.tex`:
```latex
\section{Conclusion and Future Directions}
\label{sec:conclusion}

% TODO: Write conclusion
% - Open challenges: OOD, UQ, multi-scale
% - Future directions
```

- [ ] **Step 5: Create empty `references.bib`**

```bibtex
% Surrogate Model Survey — Bibliography
% Organized by chapter / era
%
% Ch2: Classical Methods
% Ch3: Physics-Informed Neural Networks
% Ch4: Neural Operators
% Ch5: Foundation Models & SOTA
```

- [ ] **Step 6: Create `.latexmkrc`**

```perl
$pdf_mode = 1;
$pdflatex = 'pdflatex -interaction=nonstopmode -synctex=1 %O %S';
$biber = 'biber %O %S';
$clean_ext = 'synctex.gz run.xml bcf fdb_latexmk fls';
```

- [ ] **Step 7: Create `Makefile`**

```makefile
.PHONY: all clean watch

all:
	latexmk main.tex

clean:
	latexmk -C

watch:
	latexmk -pvc main.tex
```

- [ ] **Step 8: Create `notes/README.md`**

```markdown
# Paper Reading Notes

Notes in this directory are NOT included in the PDF. Use them for reading notes, scratch work, and paper evaluation.

## Note Template

For each paper, create a file named `<firstauthor><year>-<keyword>.md`:

### [Paper Title]
- **Authors:** 
- **Year:** 
- **Venue:** 
- **URL/DOI:** 

**Core idea (1-2 sentences):**

**Method:**

**Key results:**

**Relevance to survey (which chapter, why important):**

**BibTeX key:** `<key>` (must match references.bib)
```

- [ ] **Step 9: Create `.gitkeep` files**

```bash
touch figures/.gitkeep tables/.gitkeep
```

- [ ] **Step 10: Initialize git and commit**

```bash
cd surrogate-model-survey
git init
git add .
git commit -m "scaffold: LaTeX survey project structure"
```

---

## Task 2: Build Key Paper List (notes/paper-list.md)

This is the critical research step — identify and organize all ~70-80 papers before writing anything.

**Files:**
- Create: `notes/paper-list.md`

- [ ] **Step 1: Research and compile the master paper list**

Use web search, Google Scholar, Semantic Scholar, and Connected Papers to identify key papers. For each paper, record: title, authors, year, venue, citation count, and which chapter it belongs to. Organize by chapter.

The paper list must include AT MINIMUM the following known papers plus additional discoveries from research:

**Ch2 Classical (target 5-8 papers):**
- Box & Wilson 1951 — Response Surface Methodology origin
- Matheron 1963 — Kriging origin  
- Sacks, Welch, Mitchell & Wynn 1989 — Design and Analysis of Computer Experiments (DACE)
- Hardy 1971 — Multiquadric RBF
- Vapnik 1995 — SVR / Statistical Learning Theory
- Kennedy & O'Hagan 2000 — Multi-fidelity modeling
- Xiu & Karniadakis 2002 — Polynomial Chaos
- Forrester, Sobester & Keane 2008 — Engineering Design via Surrogate (textbook, optional)

**Ch3 PINNs (target 10-15 papers):**
- Psichogios & Ungar 1992 — earliest hybrid NN + physics
- Lagaris, Likas & Fotiadis 1998 — NN solving ODEs/PDEs
- Raissi, Perdikaris & Karniadakis 2019 — PINNs (the paper)
- Lu, Meng, Mao & Karniadakis 2021 — DeepXDE framework
- Wang, Teng & Perdikaris 2021 — NTK analysis of PINNs training
- Krishnapriyan, Gholami, Zhe, Kirby & Mahoney 2021 — PINNs failure modes
- Wang, Yu & Perdikaris 2022 — Causal PINNs (respecting causality)
- McClenny & Braga-Neto 2023 — Self-adaptive PINNs
- Karniadakis, Kevrekidis, Lu, Perdikaris, Wang & Yang 2021 — Physics-informed ML review (Nature Rev Physics)
- Additional: curriculum learning, domain decomposition PINNs, etc.

**Ch4 Neural Operators (target 20-25 papers):**
- Chen & Chen 1995 — Universal approximation for nonlinear operators
- Li, Kovachki, Azizzadenesheli, Liu, Bhatt, Stuart & Anandkumar 2021 — FNO (ICLR 2021)
- Lu, Jin & Karniadakis 2021 — DeepONet (Nature Machine Intelligence)
- Kovachki, Li, Liu, Azizzadenesheli, Bhatt, Stuart & Anandkumar 2023 — Neural operator review
- Li et al. 2023 — Geometry-aware FNO (Geo-FNO)
- Wen, Li, Azizzadenesheli, Anandkumar & Benson 2022 — U-FNO
- Tran, Mathews, Xie & Ong 2023 — Factorized FNO (F-FNO)
- Bonev, Kurth, Hundt et al. 2023 — Spherical FNO (SFNO)
- Pfaff, Fortunato, Sanchez-Gonzalez & Battaglia 2021 — MeshGraphNet (ICLR)
- Lam, Sanchez-Gonzalez et al. 2023 — GraphCast (Science)
- Hao, Wang, Su, Ying, Wang & Liu 2023 — GNOT
- Li, Meidani, Farimani 2023 — OFormer (Transformer-based operator)
- Wu, Hao, Wang, Su, Long, Liu 2024 — Transolver (ICML 2024)
- Ovadia, Kahana, Stinis, Turkel & Karniadakis 2024 — ViTO (Vision Transformer Operator)
- Takamoto, Praditia, Leber et al. 2023 — PDEBench
- Gupta & Brandstetter 2023 — PDEArena
- NVIDIA 2024 — DoMINO
- Brandstetter, Welling & Worrall 2023 — Message Passing Neural PDE Solvers
- Additional: LOCA, POD-DeepONet, MIONet, etc.

**Ch5 Foundation Models (target 20-30 papers):**
- Hao, Su, Liu, Berner, Ying, Su, Anandkumar & Song 2024 — DPOT
- McCabe, Blancard, Parker, Ohana, Cranmer et al. 2023 — MPP (Multiple Physics Pretraining)
- Herde, Raonic, Rohner et al. 2024 — Poseidon
- Shu, Li, Farimani 2023 — DiffusionPDE (score-based diffusion for PDEs)
- Lienen, Hansen-Palmus, Lüdke & Günnemann 2024 — GenCFD
- Bodnar, Bruinsma,"; Lucber, Stanley, Brandstetter,"; Garvan et al. 2024 — Aurora (Microsoft)
- Bi, Xie, Zhang, Chen, Gu & Tian 2023 — Pangu-Weather (Nature)
- Price, Sanchez-Gonzalez, Ber et al. 2024 — GenCast (Nature, diffusion weather)
- Kochkov, Yuval, Langmore et al. 2024 — NeuralGCM (Nature)
- Nguyen, Brandstetter, Kapoor, Gupta & Grover 2023 — ClimaX
- Pathak, Subramanian, Harrington et al. 2022 — FourCastNet
- Lam, Sanchez-Gonzalez et al. 2023 — GraphCast (also Ch4)
- Jakubik et al. 2024 — Prithvi (NASA/IBM geospatial FM)
- Subramanian, Harrington, Keutzer, Bhimji, Pathak, Anandkumar & Mahesh 2024 — Towards foundation models for scientific ML
- Sun, Liu, Chen et al. 2024 — recent geometry-conditioned surrogates
- NVIDIA PhysicsNeMo docs/papers 2024-2025
- Additional: StormCast, NeuralODE approaches, large-scale industrial deployment papers

- [ ] **Step 2: Write `notes/paper-list.md`**

Create the file with ALL papers organized by chapter, each entry containing:
```
### Ch2: Classical Methods

1. **[Box1951]** Box & Wilson (1951). "On the Experimental Attainment of Optimum Conditions." *JRSS-B*. — RSM origin.
2. ...
```

- [ ] **Step 3: Verify paper count per chapter matches target**

Run a count of papers per chapter section. Targets:
- Ch2: 5-8 papers ✓
- Ch3: 10-15 papers ✓
- Ch4: 20-25 papers ✓
- Ch5: 20-30 papers ✓
- Total: 70-80 ✓

- [ ] **Step 4: Commit**

```bash
git add notes/paper-list.md
git commit -m "research: compile master paper list (~70-80 papers by chapter)"
```

---

## Task 3: Build references.bib

**Files:**
- Modify: `references.bib`

- [ ] **Step 1: Research exact BibTeX entries for all Ch2 papers**

For each paper in `notes/paper-list.md` Ch2 section, look up the correct BibTeX entry (from Google Scholar, DBLP, or publisher site). Write entries with consistent key format: `<FirstAuthor><Year><Keyword>`, e.g., `Box1951RSM`, `Sacks1989DACE`.

Each entry must have: author, title, journal/booktitle, year, volume, pages (when available), doi (when available).

- [ ] **Step 2: Add Ch2 entries to `references.bib`**

Append all Ch2 BibTeX entries under a `% === Ch2: Classical Methods ===` comment header.

- [ ] **Step 3: Research and add Ch3 BibTeX entries**

Same process for all Ch3 PINNs papers. Add under `% === Ch3: Physics-Informed Neural Networks ===`.

- [ ] **Step 4: Research and add Ch4 BibTeX entries**

Same process for all Ch4 Neural Operator papers. Add under `% === Ch4: Neural Operators ===`.

- [ ] **Step 5: Research and add Ch5 BibTeX entries**

Same process for all Ch5 Foundation Model papers. Add under `% === Ch5: Foundation Models & SOTA ===`.

- [ ] **Step 6: Verify bib compiles**

```bash
cd surrogate-model-survey && latexmk main.tex
```

Check for biber warnings about missing fields or duplicate keys. Fix any issues.

- [ ] **Step 7: Commit**

```bash
git add references.bib
git commit -m "refs: add ~70-80 BibTeX entries organized by chapter"
```

---

## Task 4: Write Ch4 — Neural Operators (Core Chapter)

Write the most important chapter first since it's the area of deepest focus.

**Files:**
- Modify: `chapters/04-neural-operators.tex`

- [ ] **Step 1: Write section structure and opening**

Replace the stub with the full section structure:
- 4.0 Opening paragraph: what is operator learning, why it matters
- 4.1 Theoretical Foundation (Chen & Chen 1995)
- 4.2 DeepONet
- 4.3 Fourier Neural Operator
- 4.4 FNO Variants (Geo-FNO, U-FNO, F-FNO, SFNO)
- 4.5 Graph-Based Neural Operators (MeshGraphNet, GraphCast)
- 4.6 Transformer-Based Operators (GNOT, OFormer, Transolver)
- 4.7 Multi-Scale Approaches (DoMINO)
- 4.8 Benchmarks and Fair Comparison (PDEBench, PDEArena)
- 4.9 Summary and Limitations

- [ ] **Step 2: Write §4.1–4.3 (Foundation, DeepONet, FNO)**

Write the theoretical foundation, DeepONet, and FNO sections. Include:
- Mathematical formulation of operator learning: $\mathcal{G}: \mathcal{A} \to \mathcal{U}$
- Chen & Chen universal approximation theorem for operators
- DeepONet: branch-trunk architecture, training, strengths/weaknesses
- FNO: Fourier layer $\mathcal{F}^{-1}(R_\phi \cdot \mathcal{F}(v))$, resolution invariance, computational cost

Cite all relevant papers from `references.bib`.

- [ ] **Step 3: Write §4.4–4.5 (FNO variants, GNN-based)**

- U-FNO: U-Net skip connections in Fourier space
- Geo-FNO: irregular geometries via diffeomorphism
- F-FNO: factorized attention for efficiency
- SFNO: spherical harmonics for global domains
- MeshGraphNet: message passing on unstructured meshes
- GraphCast: multi-mesh approach, weather breakthrough

- [ ] **Step 4: Write §4.6–4.9 (Transformers, DoMINO, benchmarks, summary)**

- GNOT: general neural operator transformer
- OFormer: attention-based operator
- Transolver: physics-aware attention with learned slices
- DoMINO: multi-scale point cloud operator
- PDEBench / PDEArena: what they test, key findings
- Summary table comparing all methods in this chapter

- [ ] **Step 5: Compile and verify**

```bash
cd surrogate-model-survey && latexmk main.tex
```

Check PDF renders correctly, all citations resolve, no orphan references.

- [ ] **Step 6: Commit**

```bash
git add chapters/04-neural-operators.tex
git commit -m "write: Ch4 Neural Operators (8-10 pages)"
```

---

## Task 5: Write Ch5 — Foundation Models & Latest SOTA (Core Chapter)

**Files:**
- Modify: `chapters/05-foundation-models.tex`

- [ ] **Step 1: Write section structure and opening**

- 5.0 Opening: the shift from single-PDE models to foundation models
- 5.1 Pretrained PDE Solvers (DPOT, MPP, Poseidon)
- 5.2 Diffusion-Based Surrogates (DiffusionPDE, GenCFD)
- 5.3 Weather and Earth System Models (Pangu, GenCast, NeuralGCM, ClimaX, FourCastNet)
- 5.4 Multi-Physics Foundation Models (Aurora, Prithvi)
- 5.5 LLM + Physics: Emerging Trends
- 5.6 Geometry-Conditioned Surrogates (SDF/mesh-conditioned)
- 5.7 Industrial Deployment (NVIDIA PhysicsNeMo Ecosystem)
- 5.8 Summary and Open Questions

- [ ] **Step 2: Write §5.1–5.2 (Pretrained solvers, Diffusion)**

- DPOT: pre-training on multiple PDE families, fine-tuning protocol
- MPP: multi-physics pretraining, architecture
- Poseidon: scalable foundation model for PDEs
- DiffusionPDE: score-based diffusion for PDE solving
- GenCFD: generative CFD via diffusion

- [ ] **Step 3: Write §5.3–5.4 (Weather, Multi-physics FM)**

- FourCastNet → Pangu-Weather → GraphCast → GenCast evolution
- NeuralGCM: hybrid ML + physics GCM
- ClimaX: climate foundation model
- Aurora: Microsoft's atmospheric foundation model
- Prithvi: NASA/IBM geospatial FM
- What makes these "foundation models" vs just large surrogates

- [ ] **Step 4: Write §5.5–5.8 (LLM+Physics, geometry, industrial, summary)**

- LLM for science trends (brief, 0.5–1 page)
- Geometry-conditioned: SDF-based, mesh-conditioned, connection to user's DC thermal work
- PhysicsNeMo ecosystem: Modulus → PhysicsNeMo evolution, DoMINO NIM, industrial adoption
- Summary table of all foundation models

- [ ] **Step 5: Compile and verify**

```bash
cd surrogate-model-survey && latexmk main.tex
```

- [ ] **Step 6: Commit**

```bash
git add chapters/05-foundation-models.tex
git commit -m "write: Ch5 Foundation Models & SOTA (8-10 pages)"
```

---

## Task 6: Write Ch3 — Physics-Informed Neural Networks

**Files:**
- Modify: `chapters/03-physics-informed.tex`

- [ ] **Step 1: Write section structure and opening**

- 3.0 Opening: embedding physics into neural networks
- 3.1 Early Attempts (1990s)
- 3.2 PINNs: The Raissi Framework
- 3.3 Why PINNs Are Hard to Train
- 3.4 Improvements and Variants
- 3.5 Hybrid Data + Physics Approaches
- 3.6 Limitations and Failure Modes
- 3.7 From Pointwise to Operator: Motivation for Ch4

- [ ] **Step 2: Write §3.1–3.3 (Early, PINNs, training)**

- Psichogios & Ungar 1992: first hybrid NN + conservation laws
- Lagaris et al. 1998: trial solution = NN, PDE residual as loss
- Raissi et al. 2019: unified PINNs framework, automatic differentiation
- Loss: $\mathcal{L} = \mathcal{L}_{data} + \lambda \mathcal{L}_{PDE} + \mu \mathcal{L}_{BC}$
- Wang et al. 2021 NTK analysis: spectral bias, gradient pathology

- [ ] **Step 3: Write §3.4–3.7 (Improvements, hybrid, limits, transition)**

- Causal PINNs, curriculum learning, adaptive weighting
- Hybrid approaches: small data + physics constraints
- Krishnapriyan et al. 2021: systematic failure analysis
- Bridge paragraph: PINNs learn solution at fixed input → need operator learning

- [ ] **Step 4: Compile and verify**

```bash
cd surrogate-model-survey && latexmk main.tex
```

- [ ] **Step 5: Commit**

```bash
git add chapters/03-physics-informed.tex
git commit -m "write: Ch3 Physics-Informed Neural Networks (5-6 pages)"
```

---

## Task 7: Write Ch2 — Classical Methods

**Files:**
- Modify: `chapters/02-classical-methods.tex`

- [ ] **Step 1: Write all classical method sections**

Each method gets 0.5–1 page. Structure per method:
- Core idea in 2-3 sentences
- Mathematical formulation (1 key equation)
- Strengths and when it works well
- Limitation that motivated the next method

Methods in order:
1. RSM (Box & Wilson 1951) — polynomial fitting
2. Kriging/GP (Matheron 1963, Sacks 1989) — $\hat{y}(x) = \mu + r^T R^{-1}(y - \mathbf{1}\mu)$
3. RBF (Hardy 1971) — $s(x) = \sum_i \lambda_i \phi(\|x - x_i\|)$
4. SVR (Vapnik 1995) — kernel-based, epsilon-tube
5. Multi-fidelity (Kennedy & O'Hagan 2000) — autoregressive GP
6. PCE (Xiu & Karniadakis 2002) — spectral UQ

End with: shared limitations (curse of dimensionality, no physics, can't generalize across geometries) → DL era.

- [ ] **Step 2: Compile and verify**

```bash
cd surrogate-model-survey && latexmk main.tex
```

- [ ] **Step 3: Commit**

```bash
git add chapters/02-classical-methods.tex
git commit -m "write: Ch2 Classical Methods (3-4 pages)"
```

---

## Task 8: Write Ch6 — Taxonomy & Comparison

**Files:**
- Modify: `chapters/06-taxonomy-comparison.tex`
- Create: `tables/comparison.tex`

- [ ] **Step 1: Write 4-axis taxonomy**

Define the classification axes:
1. **Input representation:** pointwise, grid/voxel, mesh/graph, point cloud, SDF, spectral
2. **Architecture:** MLP, CNN/UNet, GNN, Transformer, Fourier, Diffusion, Hybrid
3. **Physics integration:** none (data-only), soft constraint (PINN loss), hard constraint (architecture), hybrid
4. **Generalization scope:** single-instance, parametric family, multi-PDE, foundation

Write a classification table placing all surveyed methods on these 4 axes.

- [ ] **Step 2: Write master comparison table**

Create `tables/comparison.tex` as a standalone `longtable`:

Columns: Method | Year | Input | Arch | Physics | Generalization | Data Need | Speed | Accuracy (benchmark) | Key Limitation

Include all major methods from Ch2–Ch5 (~20-25 rows).

- [ ] **Step 3: Write selection guide**

Practical selection guide: given your problem characteristics (structured mesh? unstructured? multi-physics? scarce data?), which method family to consider.

- [ ] **Step 4: Compile and verify**

```bash
cd surrogate-model-survey && latexmk main.tex
```

- [ ] **Step 5: Commit**

```bash
git add chapters/06-taxonomy-comparison.tex tables/comparison.tex
git commit -m "write: Ch6 Taxonomy & Comparison (3-4 pages)"
```

---

## Task 9: Write Ch1 — Introduction & Ch7 — Conclusion

Write first and last chapters last, since they summarize the whole paper.

**Files:**
- Modify: `chapters/01-introduction.tex`
- Modify: `chapters/07-conclusion.tex`
- Create: `figures/timeline.tex`

- [ ] **Step 1: Create timeline figure**

`figures/timeline.tex` — a TikZ timeline showing:
- 1951: RSM → 1963: Kriging → 1989: DACE → 1995: SVR → 2000: Multi-fidelity
- 2002: PCE → 2017: PINNs → 2019: FNO concept → 2021: DeepONet/FNO
- 2023: GraphCast/Pangu → 2024: DPOT/Aurora/GenCast → 2025-26: Foundation era

Color-code by era (classical=blue, PINNs=orange, operators=green, foundation=red).

- [ ] **Step 2: Write Ch1 Introduction**

- Opening hook: simulation cost problem
- Application landscape paragraph
- Contribution statement
- Include timeline figure
- Paper organization roadmap

- [ ] **Step 3: Write Ch7 Conclusion**

- Summary of evolution arc
- Open challenges: OOD generalization, uncertainty quantification, multi-scale coupling, interpretability, data efficiency
- Future directions: foundation models scaling, real-time digital twins, hybrid simulation

- [ ] **Step 4: Compile full paper end-to-end**

```bash
cd surrogate-model-survey && latexmk main.tex
```

Verify: all citations resolve, page count in 30-38 range, TOC correct, no LaTeX warnings.

- [ ] **Step 5: Commit**

```bash
git add chapters/01-introduction.tex chapters/07-conclusion.tex figures/timeline.tex
git commit -m "write: Ch1 Introduction, Ch7 Conclusion, timeline figure"
```

---

## Task 10: Final Review and Polish

**Files:**
- Modify: all `.tex` files as needed

- [ ] **Step 1: Cross-reference check**

Verify all `\label` and `\cref` references resolve. Check no `??` in PDF.

- [ ] **Step 2: Citation audit**

Run `biber main` and check for:
- Unused bib entries (remove from `references.bib`)
- Uncited papers that should be cited
- Citation count per chapter matches targets

- [ ] **Step 3: Consistency pass**

- Terminology consistent (e.g., always "surrogate model" not sometimes "surrogate" sometimes "emulator")
- Equation numbering makes sense
- Table/figure numbering sequential
- All acronyms defined on first use

- [ ] **Step 4: Final compile**

```bash
cd surrogate-model-survey && latexmk main.tex
```

Verify clean compilation with zero warnings.

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "polish: final review pass, consistency and citation cleanup"
```
