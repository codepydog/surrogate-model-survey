# Master Paper List — CFD Surrogate Survey (Revised)

> Compiled: 2026-04-03
> Target: ~50-60 papers

## Ch1: 為什麼要模擬 (target: 3-5)

1. **[Ferziger2020]** Ferziger, J.H., Peric, M. & Street, R.L. (2020). *Computational Methods for Fluid Dynamics.* 4th ed., Springer. — Standard CFD textbook covering finite-volume/finite-difference methods for NS equations.
2. **[Versteeg2007]** Versteeg, H.K. & Malalasekera, W. (2007). *An Introduction to Computational Fluid Dynamics: The Finite Volume Method.* 2nd ed., Pearson. — Widely-used introductory CFD textbook.
3. **[Hennigh2021]** NVIDIA Modulus (PhysicsNeMo) documentation & datacenter CFD example. — Framework reference for physics-ML surrogate development; datacenter thermal/airflow case study.

## Ch2: 傳統降階方法 (target: 5-8)

1. **[Sirovich1987]** Sirovich, L. (1987). "Turbulence and the Dynamics of Coherent Structures." *Quarterly of Applied Mathematics*, 45(3), 561-590. — Introduced snapshot POD, the basis for most reduced-order models in fluids.
2. **[Berkooz1993]** Berkooz, G., Holmes, P. & Lumley, J.L. (1993). "The Proper Orthogonal Decomposition in the Analysis of Turbulent Flows." *Annual Review of Fluid Mechanics*, 25, 539-575. — Seminal review of POD applied to turbulence; established POD-Galerkin framework.
3. **[Rasmussen2006]** Rasmussen, C.E. & Williams, C.K.I. (2006). *Gaussian Processes for Machine Learning.* MIT Press. — Definitive GP reference; GPs widely used as surrogates for expensive simulations.
4. **[BuiThanh2008]** Bui-Thanh, T., Willcox, K. & Ghattas, O. (2008). "Model Reduction for Large-Scale Systems with High-Dimensional Parametric Input Space." *SIAM Journal on Scientific Computing*, 30(6), 3270-3288. — Adaptive sampling for reduced-basis methods on large-scale parametric PDEs.
5. **[Benner2015]** Benner, P., Gugercin, S. & Willcox, K. (2015). "A Survey of Projection-Based Model Reduction Methods for Parametric Dynamical Systems." *SIAM Review*, 57(4), 483-531. — Comprehensive survey unifying POD, balanced truncation, and rational interpolation for parametric systems.
6. **[Hesthaven2018]** Hesthaven, J.S. & Ubbiali, S. (2018). "Non-Intrusive Reduced Order Modeling of Nonlinear Problems Using Neural Networks." *Journal of Computational Physics*, 363, 55-78. — POD-NN: non-intrusive ROM replacing Galerkin projection with neural-network coefficient mapping.
7. **[Bonnet2022]** Bonnet, F., Ahmed Mazari, J., Cinnella, P. & Gallinari, P. (2022). "AirfRANS: High Fidelity Computational Fluid Dynamics Dataset for Approximating Reynolds-Averaged Navier-Stokes Solutions." *NeurIPS 2022 Datasets and Benchmarks Track*. — Standard CFD benchmark dataset; basis for ML4CFD competition where classical MMGP matched DL methods.

## Ch3: 深度學習進入物理模擬 (target: 12-15)

1. **[Ronneberger2015]** Ronneberger, O., Fischer, P. & Brox, T. (2015). "U-Net: Convolutional Networks for Biomedical Image Segmentation." *MICCAI 2015*, LNCS 9351, 234-241. — Encoder-decoder with skip connections; architectural basis for most CNN-based CFD surrogates.
2. **[Cicek2016]** Cicek, O., Abdulkadir, A., Lienkamp, S.S., Brox, T. & Ronneberger, O. (2016). "3D U-Net: Learning Dense Volumetric Segmentation from Sparse Annotation." *MICCAI 2016*, LNCS 9901, 424-432. — Extension of U-Net to 3D volumes; adopted for 3D flow-field prediction.
3. **[Guo2016]** Guo, X., Li, W. & Iorio, F. (2016). "Convolutional Neural Networks for Steady Flow Approximation." *KDD 2016*, 481-490. — First CNN surrogate for 2D/3D steady flow; SDF geometry encoding, 100x speedup over GPU solver.
4. **[Tompson2017]** Tompson, J., Schlachter, K., Sprechmann, P. & Perlin, K. (2017). "Accelerating Eulerian Fluid Simulation With Convolutional Networks." *ICML 2017*. — CNN replacing pressure Poisson solve in Eulerian fluid sim; real-time 2D/3D results.
5. **[Bhatnagar2019]** Bhatnagar, S., Afshar, Y., Pan, S., Duraisamy, K. & Kaushik, S. (2019). "Prediction of Aerodynamic Flow Fields Using Convolutional Neural Networks." *Computational Mechanics*, 64, 525-545. — CNN for RANS airfoil flow fields; demonstrated shape-parameterized surrogate.
6. **[Raissi2019]** Raissi, M., Perdikaris, P. & Karniadakis, G.E. (2019). "Physics-Informed Neural Networks: A Deep Learning Framework for Solving Forward and Inverse Problems Involving Nonlinear Partial Differential Equations." *Journal of Computational Physics*, 378, 686-707. — Seminal PINNs paper; physics-loss training strategy widely adopted in CFD surrogates.
7. **[Geneva2020]** Geneva, N. & Zabaras, N. (2020). "Modeling the Dynamics of PDE Systems with Physics-Constrained Deep Auto-Regressive Networks." *Journal of Computational Physics*, 403, 109056. — Auto-regressive CNN with physics constraints for turbulence and shock dynamics; Bayesian UQ.
8. **[Ribeiro2020]** Ribeiro, M.D., Rehman, A., Ahmed, S. & Dengel, A. (2020). "DeepCFD: Efficient Steady-State Laminar Flow Approximation with Deep Convolutional Neural Networks." *arXiv:2004.08826*. — U-Net variant for steady NS solutions; 1000x speedup over OpenFOAM.
9. **[Thuerey2020]** Thuerey, N., Weissenow, K., Prantl, L. & Hu, X. (2020). "Deep Learning Methods for Reynolds-Averaged Navier-Stokes Simulations of Airfoil Flows." *AIAA Journal*, 58(1), 25-36. — Modernized U-Net for RANS airfoil prediction; <3% mean error across unseen shapes.
10. **[Um2020]** Um, K., Brand, R., Fei, Y.R., Holl, P. & Thuerey, N. (2020). "Solver-in-the-Loop: Learning from Differentiable Physics to Interact with Iterative PDE-Solvers." *NeurIPS 2020*, 6111-6122. — Differentiable solver in training loop for learned corrections; NS and advection-diffusion.
11. **[Karniadakis2021]** Karniadakis, G.E., Kevrekidis, I.G., Lu, L., Perdikaris, P., Wang, S. & Yang, L. (2021). "Physics-Informed Machine Learning." *Nature Reviews Physics*, 3, 422-440. — Authoritative review covering PINNs, operator learning, and hybrid training strategies.
12. **[Kashefi2021]** Kashefi, A., Rempe, D. & Guibas, L.J. (2021). "A Point-Cloud Deep Learning Framework for Prediction of Fluid Flow Fields on Irregular Geometries." *Physics of Fluids*, 33(2), 027104. — PointNet-based CFD on unstructured point clouds; bridges CNN and mesh-free approaches.

## Ch4: 突破規則網格的限制 (target: 15-20)

1. **[Chen1995]** Chen, T. & Chen, H. (1995). "Universal Approximation to Nonlinear Operators by Neural Networks." *IEEE Transactions on Neural Networks*, 6(4), 911-917. — Theoretical basis for DeepONet.
2. **[SanchezGonzalez2020]** Sanchez-Gonzalez, A. et al. (2020). "Learning to Simulate Complex Physics with Graph Networks." *ICML 2020*, 8459-8468. — GNS: particle-based physics via message-passing GNNs.
3. **[Li2021fno]** Li, Z. et al. (2021). "Fourier Neural Operator for Parametric Partial Differential Equations." *ICLR 2021*. — FNO: spectral convolutions in Fourier space; 1000x speedup, zero-shot super-resolution.
4. **[Lu2021]** Lu, L. et al. (2021). "Learning Nonlinear Operators via DeepONet." *Nature Machine Intelligence*, 3, 218-229. — Branch-trunk operator learning architecture.
5. **[Pfaff2021]** Pfaff, T. et al. (2021). "Learning Mesh-Based Simulation with Graph Neural Networks." *ICLR 2021*. — MeshGraphNets: message passing on unstructured meshes for physics simulation.
6. **[Cao2021]** Cao, S. (2021). "Choose a Transformer: Fourier or Galerkin." *NeurIPS 2021*, 24924-24940. — Linear-attention transformers for operator learning.
7. **[Brandstetter2022]** Brandstetter, J., Worrall, D. & Welling, M. (2022). "Message Passing Neural PDE Solvers." *ICLR 2022*. — Unified MP framework subsuming FD, FV, and WENO schemes.
8. **[Lanthaler2022]** Lanthaler, S., Mishra, S. & Karniadakis, G.E. (2022). "Error Estimates for DeepONets." *Transactions of Mathematics and Its Applications*, 6(1), tnac001. — First rigorous approximation error bounds for DeepONet.
9. **[Pathak2022]** Pathak, J. et al. (2022). "FourCastNet: A Global Data-Driven High-Resolution Weather Model Using Adaptive Fourier Neural Operators." *arXiv:2202.11214*. — AFNO-based weather model; demonstrated FNO scalability to 0.25deg global grids.
10. **[Wen2022]** Wen, G. et al. (2022). "U-FNO: An Enhanced Fourier Neural Operator-Based Model for Multiphase Flow." *Advances in Water Resources*, 163, 104180. — U-Net + FNO hybrid for subsurface flow; 60,000x speedup.
11. **[Wang2022deeponet]** Wang, S., Wang, H. & Perdikaris, P. (2022). "Improved Architectures and Training Algorithms for Deep Operator Networks." *Journal of Scientific Computing*, 92, 35. — NTK-adaptive DeepONet training; 10-50x accuracy gains.
12. **[Hao2023gnot]** Hao, Z. et al. (2023). "GNOT: A General Neural Operator Transformer for Operator Learning." *ICML 2023*. — Transformer-based operator with heterogeneous attention for irregular meshes.
13. **[Kovachki2023]** Kovachki, N. et al. (2023). "Neural Operator: Learning Maps Between Function Spaces." *JMLR*, 24(89), 1-97. — Unified mathematical framework for FNO, GNO, DeepONet.
14. **[Li2023geofno]** Li, Z. et al. (2023). "Fourier Neural Operator with Learned Deformations for PDEs on General Geometries." *JMLR*, 24(388), 1-26. — Geo-FNO: learned domain deformations for irregular geometries.
15. **[Li2023oformer]** Li, Z.J., Meidani, K. & Farimani, A.B. (2023). "Transformer for Partial Differential Equations' Operator Learning." *TMLR*, 2023. — OFormer: cross-attention operator learning.
16. **[Li2023gino]** Li, Z. et al. (2023). "Geometry-Informed Neural Operator for Large-Scale 3D PDEs." *NeurIPS 2023*. — GINO: SDF encoding + graph-Fourier hybrid; 26,000x speedup on industrial 3D CFD.
17. **[Tran2023]** Tran, A. et al. (2023). "Factorized Fourier Neural Operators." *ICLR 2023*. — Separable spectral layers reducing FNO error by up to 83%.
18. **[Bonev2023sfno]** Bonev, B. et al. (2023). "Spherical Fourier Neural Operators: Learning Stable Dynamics on the Sphere." *ICML 2023*. — SFNO: spherical harmonics for stable weather rollouts.
19. **[Lam2023]** Lam, R. et al. (2023). "Learning Skillful Medium-Range Global Weather Forecasting." *Science*, 382(6677), 1416-1421. — GraphCast: GNN weather model outperforming HRES; proof of GNN scalability.
20. **[Raonic2024]** Raonic, B. et al. (2024). "Convolutional Neural Operators." *NeurIPS 2023*. — CNO preserving continuous function structure for multi-scale PDEs.
21. **[Wu2024]** Wu, H. et al. (2024). "Transolver: A Fast Transformer Solver for PDEs on General Geometries." *ICML 2024*. — Physics-attention slicing mechanism; SOTA on 6 benchmarks.
22. **[Takamoto2023]** Takamoto, M. et al. (2023). "PDEBench: An Extensive Benchmark for Scientific Machine Learning." *NeurIPS 2022 Datasets and Benchmarks*. — Standardized benchmark for neural PDE solvers.
23. **[Lu2024]** Lu, L. et al. (2024). "A Comprehensive and Fair Comparison of Two Neural Operators Based on FAIR Data." *CMAME*, 393, 114778. — FNO vs DeepONet head-to-head with practical guidelines.
24. **[Ranade2025]** Ranade, R., Nabian, M.A., Tangsali, K. et al. (2025). "DoMINO: A Decomposable Multi-scale Iterative Neural Operator for Modeling Large Scale Engineering Simulations." *arXiv:2501.13350*. — Point-cloud neural operator for industrial-scale CFD; NVIDIA PhysicsNeMo.

## Ch5: 從單任務到基礎模型 (target: 10-15)

1. **[Subramanian2024]** Subramanian, S. et al. (2024). "Towards Foundation Models for Scientific Machine Learning: Characterizing Scaling and Transfer Behavior." *NeurIPS 2023*. — Empirical scaling laws and transfer learning for scientific ML.
2. **[Hao2024]** Hao, Z. et al. (2024). "DPOT: Auto-Regressive Denoising Operator Transformer for Large-Scale PDE Pre-Training." *ICML 2024*. — 0.5B-parameter foundation model; denoising pretraining on 10+ PDE datasets.
3. **[McCabe2024]** McCabe, M. et al. (2024). "Multiple Physics Pretraining for Physical Surrogate Models." *NeurIPS 2024*. — Joint pretraining across heterogeneous physics improves downstream tasks.
4. **[Ohana2024well]** Ohana, R. et al. (2024). "The Well: A Large-Scale Collection of Diverse Physics Simulations for Machine Learning." *NeurIPS 2024 Datasets and Benchmarks*. — 15TB multi-physics dataset with unified PyTorch interface.
5. **[Herde2024]** Herde, M. et al. (2024). "Poseidon: Efficient Foundation Models for PDEs." *NeurIPS 2024*. — Multiscale operator transformer; pretrained on fluid dynamics, excels on 15 tasks.
6. **[Rahman2024]** Rahman, M.A. et al. (2024). "Pretraining Codomain Attention Neural Operators for Solving Multiphysics PDEs." *NeurIPS 2024*. — CoDA-NO: codomain tokenization for multi-physics pretraining; 36%+ gains.
7. **[Bodnar2024]** Bodnar, C. et al. (2024). "Aurora: A Foundation Model of the Atmosphere." *Nature*, 2025. — 1.3B-param atmospheric foundation model; orders-of-magnitude cheaper than NWP.
8. **[Price2024]** Price, I. et al. (2024). "GenCast: Diffusion-Based Ensemble Forecasting for Medium-Range Weather." *Nature*, 2024. — Diffusion weather model outperforming ECMWF ENS on 97.4% of targets.
9. **[Kochkov2024]** Kochkov, D. et al. (2024). "Neural General Circulation Models for Weather and Climate." *Nature*, 632, 1060-1066. — NeuralGCM: hybrid differentiable solver + ML parameterization.
10. **[Huang2024]** Huang, J. et al. (2024). "DiffusionPDE: Generative PDE-Solving Under Partial Observation." *NeurIPS 2024*. — Diffusion model for joint coefficient-solution inference.
11. **[Mardani2025]** Mardani, M. et al. (2025). "Residual Corrective Diffusion Modeling for Km-Scale Atmospheric Downscaling." *BAMS*, 2025. — CorrDiff: 25km to 2km super-resolution; deployed operationally by NVIDIA.
12. **[Wang2024lno]** Wang, T. et al. (2024). "Latent Neural Operator for Solving Forward and Inverse PDE Problems." *NeurIPS 2024*. — Physics-cross-attention latent operator; SOTA on Darcy, NS2d, Pipe.
13. **[Magnani2024]** Magnani, E. et al. (2024). "Approximate Bayesian Neural Operators: Uncertainty Quantification for Parametric PDEs." *arXiv:2208.01565*. — Laplace-approximation UQ for neural operators.
14. **[Nguyen2025physix]** Nguyen, T. et al. (2025). "PhysiX: A Foundation Model for Physics Simulations." *arXiv:2506.17774*. — 4.5B-param autoregressive generative model; SOTA on The Well benchmark.
15. **[McCabe2025walrus]** McCabe, M. et al. (2025). "Walrus: A Foundation Model for Fluids." *arXiv:2502.06267*. — Polymathic AI fluid foundation model pretrained on The Well 15TB dataset.
16. **[Alkin2025]** Alkin, B. et al. (2025). "Universal Physics Transformers: A Framework for Efficiently Scaling Neural Operators." *ICML 2025*. — Unified transformer backbone across physics types and resolutions.

## Ch6: 比較、選型與展望 (target: 3-5)

Cross-references from earlier chapters; no unique new papers. Key comparison references:
- **[Kovachki2023]** (Ch4) — unified mathematical framework
- **[Lu2024]** (Ch4) — FNO vs DeepONet comparison
- **[Takamoto2023]** (Ch4) — PDEBench
- **[Ohana2024well]** (Ch5) — The Well benchmark

---
**Total: 57 papers** (Ch1: 3, Ch2: 7, Ch3: 12, Ch4: 24, Ch5: 16, Ch6: cross-refs)
