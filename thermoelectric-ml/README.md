# Thermoelectric ML

Learning machine learning for materials science by predicting thermoelectric performance.

**Goal:** predict the thermoelectric figure of merit **zT** from a material's chemical
composition and the measurement temperature. Later: predict the Seebeck coefficient, then
move to a larger computed dataset (BoltzTraP).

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
6. Improve the model (e.g. gradient boosting, predicting log zT to help with the best materials)
7. Move to the larger computed BoltzTraP dataset

## Data

`ucsb_thermoelectrics` from [matminer](https://hackingmaterials.lbl.gov/matminer/):
~1,100 experimental measurements collected from 108 papers
(Gaultois et al., *Chem. Mater.* 2013, doi:10.1021/cm400893e).
The notebook downloads it automatically the first time it runs.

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
