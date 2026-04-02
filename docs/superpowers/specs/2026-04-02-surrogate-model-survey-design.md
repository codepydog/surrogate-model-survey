# Design: Surrogate Model Survey Paper

> Date: 2026-04-02

## Goal

Build a comprehensive survey paper (~30-38 pages) tracing the full history of surrogate modeling from classical methods (1951) to the latest SOTA foundation models (2026). Target ~70-80 references.

The paper serves primarily as a personal deep-learning exercise to thoroughly understand the field's evolution, secondarily as an internal technical report, and potentially as an academic publication in the future.

## Scope & Depth Strategy (Pyramid)

| Era | Period | Pages | Depth | Target Refs |
|-----|--------|-------|-------|-------------|
| Classical (RSM, Kriging, RBF) | 1951–2010s | 3–4 | Landmark papers only, core ideas | 5–8 |
| Physics-Informed (PINNs, hybrid) | 2017–2021 | 5–6 | Methodology evolution & limitations | 10–15 |
| Neural Operators (FNO, DeepONet, variants) | 2019–2024 | 8–10 | Deep architecture comparison | 20–25 |
| Foundation Models & Latest SOTA | 2023–2026 | 8–10 | Most detailed, cutting-edge | 20–30 |
| Taxonomy & Comparison | Cross-cutting | 3–4 | Unified comparison tables | — |
| Introduction + Conclusion | — | 3–4 | — | — |

## Chapter Plan

### Ch1 Introduction (2–3 pages)
- Motivation: why surrogate models (expensive simulation → cheap approximation)
- Application landscape: CFD, structural mechanics, weather, materials, drug design
- Contribution: unified taxonomy spanning 1951–2026
- Roadmap figure (timeline)

### Ch2 Classical Methods (3–4 pages)
Key milestones, each 0.5–1 page:

| Method | Landmark Paper | Year |
|--------|---------------|------|
| Response Surface Methodology | Box & Wilson | 1951 |
| Kriging / Gaussian Process | Matheron 1963; Sacks et al. 1989 | 1963/1989 |
| Radial Basis Functions | Hardy 1971; Buhmann 2003 | 1971 |
| Support Vector Regression | Vapnik 1995; Smola & Schölkopf 2004 | 1995 |
| Multi-fidelity methods | Kennedy & O'Hagan 2000 | 2000 |
| Polynomial Chaos Expansion | Xiu & Karniadakis 2002 | 2002 |

End with shared limitations → transition to DL era.

### Ch3 Physics-Informed Neural Networks (5–6 pages)

| Topic | Key Papers |
|-------|-----------|
| Early attempts | Lagaris et al. 1998; Psichogios & Ungar 1992 |
| PINNs formalization | Raissi, Perdikaris & Karniadakis 2019 |
| Training difficulties | Wang, Teng & Perdikaris 2021 (NTK analysis) |
| Improvements | Curriculum learning, causal PINNs, adaptive weighting |
| Hybrid data + physics | Sun et al. 2020; various |
| Failure modes | Krishnapriyan et al. 2021 |

End with: PINNs are pointwise → introduce operator learning.

### Ch4 Neural Operators (8–10 pages) — Major Focus

| Topic | Key Papers |
|-------|-----------|
| Theoretical foundation | Chen & Chen 1995 (universal approx for operators) |
| DeepONet | Lu et al. 2021 |
| FNO | Li et al. 2021 (ICLR) |
| FNO variants | U-FNO, Geo-FNO, F-FNO, SFNO |
| GNN-based | MeshGraphNet (Pfaff et al. 2021), GraphCast |
| Transformer-based | Transolver (Wu et al. 2024), GNOT, OFormer |
| DoMINO | NVIDIA 2024 |
| Benchmarks | PDEBench, PDEArena |

### Ch5 Foundation Models & Latest SOTA (8–10 pages) — Core Focus

| Topic | Key Papers/Models |
|-------|------------------|
| Pretrained PDE solvers | DPOT (Hao et al. 2024), MPP, Poseidon |
| Diffusion-based surrogates | DiffusionPDE, GenCFD |
| Multi-physics foundation | Aurora (Microsoft 2024), Prithvi (NASA/IBM) |
| Weather SOTA | Pangu-Weather, GenCast, NeuralGCM |
| LLM + Physics | LLM4Science trends |
| Geometry-conditioned | SDF/mesh-conditioned methods |
| Industrial deployment | NVIDIA PhysicsNeMo ecosystem |

### Ch6 Taxonomy & Comparison (3–4 pages)
- 4-axis classification: input representation, architecture, physics integration, generalization
- Master comparison table: accuracy, speed, data requirements, generalization
- Selection guide: which method for which scenario

### Ch7 Conclusion (1–2 pages)
- Open challenges: OOD, uncertainty quantification, multi-scale
- Future directions

## Folder Structure

```
surrogate-model-survey/
├── main.tex                    # Master file, \include chapters
├── references.bib              # All citations
├── Makefile                    # latexmk build commands
├── .latexmkrc                  # latexmk config
├── preamble.tex                # Packages, custom commands
├── chapters/
│   ├── 01-introduction.tex
│   ├── 02-classical-methods.tex
│   ├── 03-physics-informed.tex
│   ├── 04-neural-operators.tex
│   ├── 05-foundation-models.tex
│   ├── 06-taxonomy-comparison.tex
│   └── 07-conclusion.tex
├── figures/
│   └── timeline.tex            # TikZ timeline figure
├── tables/
│   └── comparison.tex          # Master comparison table
└── notes/                      # Paper reading notes (not in PDF)
    └── README.md               # Note template
```

## Toolchain

- **LaTeX** with `article` document class + `geometry` for margins
- **BibLaTeX + Biber** for citation management (modern, supports CJK author names)
- **latexmk** for compilation, wrapped in a `Makefile`
- Writing language: English (with Chinese annotations in `notes/` as needed)

## First Action Plan

1. Scaffold the folder structure and LaTeX skeleton
2. Populate `notes/` with key paper list organized by chapter
3. Build `references.bib` with the ~70-80 target papers
4. Write chapters starting from Ch4 & Ch5 (the core), then Ch3, Ch2, Ch6, Ch1, Ch7
