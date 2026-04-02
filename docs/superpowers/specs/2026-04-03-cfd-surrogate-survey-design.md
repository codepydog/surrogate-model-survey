# Design: 深度學習取代 CFD 模擬 — Survey Paper (Revised)

> Date: 2026-04-03
> Supersedes: 2026-04-02-surrogate-model-survey-design.md

## Goal

以 PhysicsNeMo datacenter thermal CFD 為貫穿案例，撰寫一篇 ~28-32 頁的 survey paper，追溯「深度學習如何一步步學會取代 CFD 求解器」的完整技術演進。

讀完這篇 survey，讀者應該能回答：
1. 為什麼物理模擬需要 surrogate model？
2. 為什麼 PhysicsNeMo datacenter 範例選了 3D U-Net？這個設計從何而來？
3. U-Net 之外還有什麼選擇？各自解決了什麼問題？
4. 目前最先進的方法是什麼？離工業落地還有多遠？

## Narrative Structure: 雙線敘事

**主線（技術演進線）：** 深度學習如何一步步學會取代 CFD 求解器。以「問題 → 解法 → 新問題 → 新解法」的螺旋推進，自由探索每個時代的關鍵突破、死路、意外發現。不被預設問題侷限，讓技術脈絡自然展開。

**副線（實踐者線）：** 一個工程師拿到 PhysicsNeMo datacenter thermal 這個真實案例，隨著主線進展，逐步理解自己手上工具的每一個設計選擇從何而來。副線在同一章節中自然穿插出現，用排版區分（如 `\paragraph{實踐者視角}` 或灰底框）。

## Chapter Plan

### Ch1 為什麼要模擬？（3-4 頁）

**主線：**
- Navier-Stokes 方程式描述流體行為
- CFD 的本質：連續方程離散化到網格，迭代求解
- 為什麼 CFD 昂貴：網格數 × 時間步 × 非線性迭代
- CFD 在工程中的角色：設計驗證、安全分析、優化
- 「如果 CFD 能瞬間完成，工程師會怎麼用？」— 引出 surrogate 的動機

**副線：**
- 資料中心的熱管理問題：為什麼溫度場預測是關鍵
- 一次 OpenFOAM 模擬要數小時，設計迭代需比較幾十種配置
- 數位孿生的願景：即時模擬 → 即時決策

### Ch2 傳統降階方法：用數學壓縮物理（3-4 頁）

**主線：**
- POD：高維流場投影到少數基底
- POD + 插值/回歸：參數空間中快速重建
- Reduced Basis Method、Gaussian Process surrogate
- 黃金年代（2000s-2010s），在哪些場景依然是最佳選擇
- NeurIPS 2024 ML4CFD 競賽 MMGP（PCA+GP）擊敗所有 DL 方法的啟示
- 什麼時候傳統方法開始力不從心

**副線：**
- 如果 datacenter 只有幾十種配置，POD+GP 可能就夠
- 想覆蓋任意機櫃數×通道尺寸×佈局 → 參數空間爆炸

### Ch3 深度學習進入物理模擬（5-6 頁）— 核心章，副線最重

**主線：**
- ~2016-2017：最早用 CNN 預測流場的嘗試（Guo et al. 2016 等）
- 穩態流場就是「圖」，CNN 天生處理圖
- CNN 的問題：沒有多尺度能力
- U-Net 從醫學影像分割被借用到物理場預測
  - encoder-decoder 為什麼天然適合場到場映射
  - skip connection 保留高頻細節
  - 3D U-Net 延伸
- 輸入表示探索：直接座標、SDF、位置嵌入
- Physics-informed training：PDE 殘差入損失函數

**副線（最重，與主線 5:5）：**
- PhysicsNeMo datacenter 3D U-Net 完整拆解：
  - 輸入 10 通道（SDF + 正弦位置嵌入）的設計原因
  - 輸出 5 通道（u, v, w, T, p）
  - 體素網格 960×96×80 的權衡
  - mask 的作用
  - data-driven vs physics-informed 訓練
  - 「為什麼選 U-Net 而不是 FNO？」

### Ch4 突破網格限制（6-8 頁）

**主線：**
- U-Net 天花板：必須規則體素，不規則幾何需 padding
- **頻域路線 — FNO 家族**
  - Fourier layer、resolution invariance
  - Geo-FNO、U-FNO、F-FNO、SFNO、FourCastNet
- **圖網路路線 — GNN**
  - MeshGraphNet、GraphCast、GNS
  - message passing = 學習離散 PDE 算子
- **注意力路線 — Transformer**
  - Galerkin Transformer、GNOT、OFormer、Transolver
- **點雲路線 — DoMINO**
- **混合路線 — GINO**（SDF + 圖 + Fourier）
- 每條路線的 trade-off
- Benchmarks：PDEBench — 沒有一個架構在所有問題上都贏

**副線：**
- datacenter 不是矩形怎麼辦？
  - L 形佈局 → MeshGraphNet
  - 超大規模 → X-MeshGraphNet
  - 點雲 → DoMINO
  - 複雜幾何+長程交互 → Transolver
- PhysicsNeMo 中各架構支援現狀
- 從 U-Net 遷移到其他架構需要改什麼

### Ch5 從單任務到基礎模型（5-6 頁）

**主線：**
- 共同限制：一個模型只會一種 PDE
- Foundation model 三要素：預訓練、可遷移、scaling
- 預訓練 PDE 求解器：DPOT、Poseidon、CoDA-NO、PDE-FM
- 擴散模型做 surrogate：GenCast、DiffusionPDE、CorrDiff
- 天氣預報作為 proof of concept
- 最新前沿：PhysiX、Walrus、Universal Physics Transformers
- Scaling laws

**副線：**
- 「能不能用別人預訓練的模型 fine-tune 到我的資料中心？」
- Poseidon fine-tuning 可行性
- Predictor-Corrector fine-tuning（NVIDIA 2025）
- Multi-fidelity transfer
- 現實：目前沒有 datacenter thermal 預訓練 checkpoint

### Ch6 比較、選型與展望（3-4 頁）

**主線：**
- 統一比較表：精度、速度、幾何彈性、資料需求
- 選型指南
- Open challenges：OOD、UQ、暫態、多物理場
- 未來方向

**副線：**
- PhysicsNeMo datacenter 技術選型總結
- 為什麼 3D U-Net 對這個問題最合理
- 什麼時候該升級
- surrogate 角色從設計驗證到營運監控的轉變

## Page Budget

| Chapter | Pages | Main:Sub ratio |
|---------|-------|----------------|
| Ch1 為什麼要模擬 | 3-4 | 6:4 |
| Ch2 傳統降階方法 | 3-4 | 7:3 |
| Ch3 DL 進入物理模擬 | 5-6 | 5:5 |
| Ch4 突破網格限制 | 6-8 | 6:4 |
| Ch5 基礎模型 | 5-6 | 7:3 |
| Ch6 比較與展望 | 3-4 | 5:5 |
| **Total** | **~28-32** | |

## References: ~50-60 papers

Focus on CFD/thermal surrogate literature. Keep from previous survey:
- Neural operators (FNO, DeepONet, MeshGraphNet, Transolver, GINO, DoMINO)
- Foundation models (DPOT, Poseidon, GenCast, PhysiX)
- Benchmarks (PDEBench)

Add new:
- Early CNN for CFD (Guo et al. 2016, etc.)
- U-Net for physics (Ronneberger 2015, Thuerey et al.)
- POD/ROM literature (Berkooz 1993, Benner et al.)
- Physics-informed training papers
- ML4CFD competition results
- PhysicsNeMo datacenter specific references

Remove:
- Classical surrogate methods (Box 1951, Matheron 1963, Hardy 1971, Sacks 1989, etc.) — not relevant
- PINNs papers that aren't about surrogates — keep only PINN-as-training-strategy papers
- Weather-only papers (Pangu-Weather, FengWu, AIFS, ClimaX) unless directly relevant to architecture discussion

## Toolchain

- LaTeX with XeLaTeX (for Chinese)
- BibLaTeX + Biber
- 繁體中文為主，專業術語保留英文
- 完成後再產生英文版

## Folder Structure

Reuse existing `surrogate-model-survey/` repo. Replace chapter files:

```
chapters_zh/
├── 01-why-simulate.tex        (NEW)
├── 02-reduced-order.tex       (NEW)
├── 03-dl-enters-physics.tex   (NEW, core chapter)
├── 04-beyond-regular-grids.tex (NEW)
├── 05-foundation-models.tex   (REWRITE)
├── 06-comparison-outlook.tex  (NEW)
```

## What to Keep from Previous Survey

- `references.bib` — keep relevant entries, remove irrelevant, add new
- `preamble_zh.tex` — keep as-is
- `main_zh.tex` — update chapter includes
- `Makefile`, `.latexmkrc` — keep
- `figures/timeline.tex` — will need update
- `notes/paper-list.md` — will need revision

## What to Delete

- `chapters/` (English originals) — delete after English version is regenerated
- `chapters_zh/01-introduction.tex` through `07-conclusion.tex` — replace with new structure
- Old design spec (`2026-04-02-*`)
