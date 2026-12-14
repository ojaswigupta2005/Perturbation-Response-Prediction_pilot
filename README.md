# Perturbation-Response-Prediction_pilot
# Predicting IFN-β response of unknown cell types: a "mini virtual cell" pilot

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

Leave one cell type and train on the other seven p
predict change in mean expression (stimulated minus control) of the held-out type
Score on that type's 100 most differentially expressed genes

Controls

- Exact shuffle test Ridge is linear in its training targets, so all 5,039 alternative pairings of training control profiles with training responses can be scored without refitting. `p` is the fraction of wrong pairings that do at least as well as the real one.
- Per-donor check Does ridge beat mean shift in each donor separately?
