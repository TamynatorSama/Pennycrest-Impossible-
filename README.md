# Tracking and Forecasting Pennycress Growth Under Nickel Stress

Analysis of the APPL-CORE pennycress experiment (experiment 67): 360 pots, 12 genotypes, 6 nickel levels (0–1000 µM), 5 replicates each. The pots were weighed and photographed several times a day from Apr 6 to May 7, 2026. The project asks two questions: what uses the water in each pot (soil or plant), and how big each plant will get.

**ML** in the table marks notebooks that train and test machine-learning models (scikit-learn) or use clustering. The rest are data exploration, plots and statistics.

## What is in this repository

| File | What it does 
| --- | --- | 
| `Analysis_1/Amber_initial_analysis.ipynb` | First look: plant weight vs leaf area, mean leaf area by nickel level (95% confidence interval), and pot weights with and without the pot, before and after watering | 
| `Analysis_1/izzy_inital_analysis.ipynb` | First look: which photo features correlate with pot weight; water gain; canopy area vs weight and vs water gain; leaf-area growth vs weight growth | 
| `Analysis_1/sam_initial_analysis.ipynb` | First look at water use, step by step: how the pots were watered, water loss between weigh-ins (day vs night), empty pots as the soil baseline, plant water use vs leaf area, and an ANOVA test of whether genotype or metal changes water use per leaf area | 
| `Amber_UpdatedGraphs.ipynb` | Updated presentation plots: plant weight vs leaf area, and mean leaf area by nickel level | 
| `SuccessRates.ipynb` | Which genotypes and nickel levels grew best (peak leaf area); water loss rate vs largest leaf area and vs days with visible leaves; peak vs mean leaf area by genotype | 
| `QuadraticRegression+WaterLoss.ipynb` | A quadratic curve of mean leaf area against nickel level, and water loss rate by time of day and plant size (Apr 21–30) | 
| `IzzyPennycressRegression.ipynb` | Linear and polynomial regression predicting pot weight, then convex area, from photo features, with a train/test split and an overfitting check |
| `Regressionclean.ipynb` | Cleaned version of the regression work: removes duplicates, merges the tables, picks features by correlation, fits a degree-2 polynomial model for weight (80/20 split), and two linear models for convex area |
| `pennycress_water_use_analysis_plus_model_building.ipynb` | Full analysis in one notebook (described below) | ML |
| `water_use_and_growth_ML.ipynb` | Water follow-up: when pot weights can see plant size; the May water shortage; leaf grown per gram of water; whether water can predict final leaf area (random forest) |
| `water_features_and_nickel.ipynb` | Water features for every pot; what nickel does to water use (less in total, same per piece of leaf); ranking genotypes by nickel tolerance from water use alone | 
| `water_clusters_ML.ipynb` | k-means clustering of the pots' daily water-use curves: four water-use patterns, set mostly by genotype; the May shortage hit the early risers hardest |

`pennycress_water_use_analysis_plus_model_building.ipynb` has two parts:
- **Part A, what uses the water:** splits each pot's water loss into soil evaporation (measured on the empty pots) and plant use.
- **Part B, how big each plant will get:** predicts each plant's final leaf area (May 6–7) from data up to Apr 25. It adds one group of inputs at a time, compares random forest, extra trees and gradient boosting, and scores every step on plants and genotypes the model never saw.

## Data
The data is not included in this repository because the files are too large. These are the experiment export files the notebooks use:
- `plant-weights.csv`: pot weight before and after each watering
- `rgb2-design.csv`: each plant's genotype, nickel level and replicate
- `rgb2-features.csv`: leaf area and other measurements from the top-down photos

