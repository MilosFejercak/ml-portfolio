# Thermoelectric ML

Learning machine learning for materials science by predicting thermoelectric performance.

**Goal:** predict the thermoelectric figure of merit **zT** from a material's chemical
composition and the measurement temperature, then predict the Seebeck coefficient, and test
whether a much larger computed dataset (BoltzTraP) gives better results.

## Roadmap

1. Project setup
2. Explore the data – `notebooks/01_explore_data.ipynb`
3. Turn compositions into numbers – `notebooks/02_features.ipynb`: 132 Magpie features plus temperature
4. **First model** – `notebooks/03_random_forest.ipynb`: random forest scored with MAE and R²,
   comparing a random split with splits by composition and by chemical family.
   Honest result (new chemical family): MAE ≈ 0.13, R² ≈ 0.60; a random split overstates it (R² ≈ 0.81)
5. **Seebeck coefficient** – `notebooks/04_seebeck.ipynb`: same model and splits, target S (µV/K).
   The p-type/n-type sign is predicted well (88 % right for a new chemical family), the size of S
   poorly. Honest result: MAE ≈ 94 µV/K, R² ≈ 0.42 (random split: R² ≈ 0.89)
6. **More data: the computed BoltzTraP dataset** – `notebooks/05_boltztrap.ipynb`: 37,390 DFT-computed
   materials (35× more rows). No zT in this data, so the target is the p-type Seebeck coefficient at
   300 K and fixed doping. Honest result (new chemical family): MAE ≈ 129 µV/K, R² ≈ 0.67, almost
   the same as a random split (0.71). Most of that is telling metals from semiconductors; among
   semiconductors R² is only ≈ 0.29. A learning curve shows each 10× more data adds about 0.1 R².
   Computed and measured S agree poorly for the 28 formulas in both datasets.
7. **Crystal-structure features** – `notebooks/06_structure_features.ipynb`: adds 132 features computed
   from each material's crystal structure (density, symmetry, neighbour geometry, layered or not) to the
   Magpie features, on the same splits as step 6. A small but real gain: new chemical family R² 0.67 → 0.70,
   semiconductors only 0.29 → 0.33. The model still barely tells polymorphs apart. Adding the computed band
   gap jumps semiconductors to R² 0.77, but that is a near-cheat (it comes from the same DFT calculation as S)
8. Improve the model further (e.g. predict the band gap first, graph neural networks, gradient boosting)

## Data

`ucsb_thermoelectrics` from [matminer](https://hackingmaterials.lbl.gov/matminer/):
~1,100 experimental measurements collected from 108 papers
(Gaultois et al., *Chem. Mater.* 2013, doi:10.1021/cm400893e).
The notebook downloads it automatically the first time it runs.

`ricci_boltztrap_mp_tabular` from matminer (step 6): ~48,000 Materials Project compounds with
transport properties computed by DFT + BoltzTraP
(Ricci et al., *Sci. Data* 2017, doi:10.1038/sdata.2017.85). About a 50 MB download.

## Layout

```
notebooks/   step-by-step Jupyter notebooks (saved with their outputs, readable on GitHub)
figures/     plots exported by the notebooks
data/        local data cache (not committed)
src/         reusable code, once there is some
```

## Running it yourself (optional)

```
pip install -r requirements.txt
jupyter lab
```
