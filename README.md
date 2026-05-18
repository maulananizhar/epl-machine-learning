# Football Match Prediction Thesis

This repository supports experiments, data processing, and model development for football match prediction. The overview below covers only the components that are available in the workspace and does not rely on artifacts excluded by `.gitignore`.

## Main structure

- `code-fix/knn/` contains experiment and repair notebooks for the KNN approach.
- `code-fix/lstm/` contains several LSTM notebooks with different training configurations.
- `epl-dataset/` stores Premier League season datasets, including `coach.csv` and the `season-0001.csv` through `season-2425.csv` files.
- `dist/` stores data processing outputs, especially artifacts produced during preprocessing and transformation steps.

## Usage guide

1. Open the relevant notebook under `code-fix/` based on the method you want to evaluate.
2. Use the data in `epl-dataset/` as the primary input source.
3. Keep new experiment outputs in the appropriate folder structure so the project remains organized.

## Notes

This README provides a concise summary of the repository components that are actually present in this workspace.