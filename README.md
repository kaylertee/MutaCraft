# MutaCraft: A Hybrid Mutation-De Novo Algorithm for Accelerated Protein Binder Design

## Abstract
De novo protein binder design using AlphaFold-based methods has enabled rapid generation of novel binding interfaces, but current pipelines rely on repeated cold-start trajectories, leading to low sample efficiency, particularly for difficult targets. At the same time, purely mutational strategies risk becoming trapped in local optima and failing to explore novel binding modes. 

Here, we introduce MutaCraft, a hybrid “mutation + de novo” algorithm that combines warm-start mutational refinement with stochastic exploration to balance local optimization and global search. Starting from seed binders, MutaCraft preserves high-confidence structural features while injecting controlled randomness to avoid mode collapse and explore new interface configurations. 

We benchmark MutaCraft against the BindCraft pipeline on two targets from the BindCraft paper (Der f 7 and CD45) and on a single-binder refinement case (HL6 VHH). Under matched AlphaFold-Multimer evaluation, MutaCraft improves interface confidence, fold confidence, and the probability of obtaining high-quality designs on the easy target while maintaining performance on the hard target. In addition, MutaCraft is able to refine an existing binder from failing to passing a confidence gate in the HL6 case study. 

The results demonstrate that hybrid mutation-de novo strategies can improve the efficiency of structure-guided binder design without additional training or experimental data.
