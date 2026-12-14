# Perturbation-Response-Prediction_pilot

Cells respond differently to the same perturbation depending on their state. According to our model, if a model has seen how seven immune cell types respond to a stimulus, can it predict how the 8th unknown cell type responds, using only that cell type's unstimulated profile? And how much of that is just a shared "average" response?

# Data
Kang et al. 2018 PBMCs 

| Cell type         | Control cells | Stimulated cells |
| ----------------- | ------------- | ---------------- |
| CD4 T             | 5,560         | 5,678            |
| CD14+ monocytes   | 2,932         | 2,765            |
| B                 | 1,316         | 1,335            |
| NK                | 855           | 861              |
| CD8 T             | 811           | 810              |
| FCGR3A+ monocytes | 520           | 569              |
| Dendritic         | 258           | 271              |
| Megakaryocytes    | 63            | 69               |

# Approach

- Leave one cell type and train on the other seven p
- Predict change in mean expression (stimulated minus control) of the held-out type
- Score on that type's 100 most differentially expressed genes

# Controls

- Exact shuffle test Ridge is linear in its training targets, so all 5,039 alternative pairings of training control profiles with training responses can be scored without refitting. `p` is the fraction of wrong pairings that do at least as well as the real one.
- Per-donor check Does ridge beat mean shift in each donor separately?

# Results

Numbers are from one run of the notebook. Baselines and ridge are deterministic; autoencoder values are mean ± SD over 3 seeds.

### Held-out error (MSE on top-100 DEGs, lower is better)

| Held-out type     | no_change  | mean_shift | sim_weighted | ridge      | autoencoder     |
| ----------------- | ---------- | ---------- | ------------ | ---------- | --------------- |
| B                 | 0.5510     | 0.1198     | 0.1131       | **0.0972** | 0.1282 ± 0.0055 |
| CD14+ monocytes   | 2.4494     | 1.1200     | 0.9253       | **0.3769** | 1.1113 ± 0.0033 |
| CD4 T             | 0.3322     | 0.1490     | 0.1139       | **0.0396** | 0.1522 ± 0.0050 |
| CD8 T             | 0.3996     | 0.2057     | 0.1291       | **0.0411** | 0.1915 ± 0.0031 |
| Dendritic         | 1.3946     | 0.3778     | 0.2909       | **0.1755** | 0.3863 ± 0.0058 |
| FCGR3A+ monocytes | 1.4429     | 0.3847     | 0.2642       | **0.1434** | 0.3759 ± 0.0099 |
| Megakaryocytes    | **0.0254** | 0.4639     | 0.4343       | 0.2806     | 0.4953 ± 0.0154 |
| NK                | 0.5269     | 0.1866     | 0.1208       | **0.0525** | 0.1807 ± 0.0054 |

### Response size (predicted / true; 1 = correct)

| Held-out type     | mean_shift | ridge | autoencoder |
| ----------------- | ---------- | ----- | ----------- |
| B                 | 1.00       | 0.95  | 1.02        |
| CD14+ monocytes   | 0.42       | 0.74  | 0.42        |
| CD4 T             | 1.34       | 1.16  | 1.35        |
| CD8 T             | 1.21       | 1.04  | 1.19        |
| Dendritic         | 0.59       | 1.04  | 0.59        |
| FCGR3A+ monocytes | 0.58       | 0.98  | 0.59        |
| Megakaryocytes    | 5.03       | 4.08  | 5.17        |
| NK                | 1.03       | 0.89  | 1.01        |

### Exact shuffle test for ridge (5,039 alternative pairings)

| Held-out type     | Wrong pairings as good as real | p      |
| ----------------- | ------------------------------ | ------ |
| B                 | 197                            | 0.039  |
| CD14+ monocytes   | 0                              | 0.0002 |
| CD4 T             | 389                            | 0.077  |
| CD8 T             | 36                             | 0.007  |
| Dendritic         | 213                            | 0.042  |
| FCGR3A+ monocytes | 266                            | 0.053  |
| Megakaryocytes    | 894                            | 0.178  |
| NK                | 420                            | 0.084  |

### Response heterogeneity (stimulated cells that look like controls)

A per-cell response score (mean log-expression of the 50 genes most increased by stimulation) is compared with the 95th percentile of each cell type's control cells.

| Cell type         | Median score (ctrl → stim) | Control-like stimulated cells |
| ----------------- | -------------------------- | ----------------------------- |
| CD14+ monocytes   | 0.40 → 2.00                | 0.0%                          |
| FCGR3A+ monocytes | 0.59 → 1.79                | 0.0%                          |
| Dendritic         | 0.42 → 1.60                | 0.0%                          |
| B                 | 0.24 → 0.78                | 0.3%                          |
| NK                | 0.36 → 0.89                | 4.1%                          |
| CD8 T             | 0.29 → 0.73                | 5.2%                          |
| CD4 T             | 0.21 → 0.61                | 4.6%                          |
| Megakaryocytes    | 0.06 → 0.11                | 69.6% (one usable donor)      |

Figures: `figures/fig1_model_comparison.png`, `figures/fig2_response_heterogeneity.png` (produced by the notebook).
