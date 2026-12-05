# Predicting Height from Gender and Weight

A Jupyter notebook exploring exploratory data analysis and linear regression for predicting height from weight and gender. The project compares single-feature models with a multiple linear regression model and evaluates prediction errors on a held-out test set.

## Project overview

The notebook uses the `Gender`, `Height`, and `Weight` columns from a 10,000-row dataset. It examines feature distributions and relationships, encodes gender as a numeric feature, compares three regression experiments, and analyzes residuals overall and by gender.

> **Units:** The notebook uses the source dataset values without converting them. The commonly circulated Kaggle Weight-Height dataset records height in inches and weight in pounds. Some notebook comments and plot labels refer to centimeters and kilograms; do not interpret the raw values as converted measurements.

## Repository contents

| File | Description |
| --- | --- |
| `simple-linear-regression.ipynb` | Complete analysis, visualizations, model comparison, evaluation, and residual analysis. |

## Dataset

The notebook reads `weight-height.csv` from the Kaggle dataset `muhammaddawood42/regression-dataset` and expects these columns:

| Column | Description | Model use |
| --- | --- | --- |
| `Gender` | Category (`Female` or `Male`) | Predictor, encoded as Female = 0 and Male = 1 |
| `Height` | Target measurement in the source dataset's raw units | Prediction target |
| `Weight` | Weight measurement in the source dataset's raw units | Predictor |

The analyzed data contains 10,000 rows, with 5,000 observations for each gender. The notebook reports no missing values or duplicate rows. To use the notebook outside Kaggle, download the dataset from [Kaggle](https://www.kaggle.com/datasets/muhammaddawood42/regression-dataset), extract `weight-height.csv`, and update the `pd.read_csv(...)` path in the notebook to the file's location.

## Run the notebook

### Option 1: Kaggle

1. Open `simple-linear-regression.ipynb` in Kaggle or upload it as a notebook.
2. Attach the `muhammaddawood42/regression-dataset` dataset to the notebook.
3. Run all cells.

The notebook's existing data path is configured for its Kaggle environment.

### Option 2: Run locally

1. Clone this repository and download the dataset as described above.
2. Create and activate a Python virtual environment (recommended).
3. Install the notebook dependencies:

   ```bash
   python -m pip install jupyter pandas numpy seaborn matplotlib scikit-learn scipy
   ```

4. Update the dataset path in the notebook, then start Jupyter:

   ```bash
   jupyter notebook simple-linear-regression.ipynb
   ```

The notebook uses Python with pandas, NumPy, Seaborn, Matplotlib, and scikit-learn; SciPy is used for the residual Q-Q plot.

## Analysis and methodology

The notebook includes:

- Basic data checks and descriptive statistics.
- Univariate distributions, boxplots, and gender counts.
- Height-weight scatterplots and gender-specific correlation analysis.
- Gender encoding and a reproducible 70/30 train-test split (`random_state=42`).
- Five-fold shuffled cross-validation (`random_state=42`) to compare linear regression using:
  1. Gender only.
  2. Weight only.
  3. Gender and weight together.
- Evaluation of the selected two-feature model using MAE, RMSE, and R².
- Residual plots and gender-specific error summaries.
<img width="2764" height="1362" alt="height_weight_gender_comparison" src="https://github.com/user-attachments/assets/14aa5227-ed58-4b35-92c8-930c5e6c5f31" />
<img width="1173" height="1006" alt="height-weight-by-gender" src="https://github.com/user-attachments/assets/c6e214f5-d6dd-4b89-8319-9d9b2ad90a1a" />

## Results

The notebook's recorded five-fold cross-validation results on the training portion are:

| Predictors | MAE | RMSE | R² |
| --- | ---: | ---: | ---: |
| Gender only | 2.220 | 2.795 | 0.471 |
| Weight only | 1.173 | 1.470 | 0.853 |
| Gender + weight | 1.149 | 1.439 | 0.860 |

<img width="2768" height="886" alt="model_comparison" src="https://github.com/user-attachments/assets/0ee55d75-da9e-4c7e-8f35-e99e3bb3d40e" />

The model using both predictors performed best in cross-validation. On the 30% held-out test set, its recorded results were:

| Metric | Test result |
| --- | ---: |
| MAE | 1.137 |
| RMSE | 1.428 |
| R² | 0.863 |

These are results from the notebook's saved run and may vary if the input data or evaluation setup changes. Error values are expressed in the same raw units as the source dataset. The analysis is an educational example; the associations in this dataset do not establish that weight or gender causes height, and the model should not be treated as a measurement or medical tool.

## License

This project is distributed under the MIT License. See [`LICENSE`](LICENSE) for the full text.
