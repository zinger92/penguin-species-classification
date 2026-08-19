# Penguin Species Classification
Decision tree classification project predicting penguin species from morphological features.

## Objective
Classify penguins as Adelie, Chinstrap, or Gentoo using a Decision Tree classifier.

## Dataset
- **Source:** [Palmer Penguins Dataset – Kaggle](https://www.kaggle.com/datasets/parulpandey/palmer-archipelago-antarctica-penguin-data)
- **Records:** 344 penguins
- **Target:** `species`

## Key Findings
- Test accuracy: **98.6%**
- The optimized tree (`max_depth = 2`) matched the baseline test performance.
- Only one test sample was misclassified.
- Flipper length was the strongest predictor (**58.7%**).
- Gini and entropy produced the same test accuracy.

## Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Repository Structure

- `data` – source dataset
- `penguin_species_classification.ipynb` – complete classification workflow
- `plots` – project visualizations
- `requirements.txt` – required Python packages