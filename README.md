# Farm Yield Estimation and Productivity Risk Analysis

**Project owner:** Pathuri Lakshmi Pradeepthi  
**Domain:** Agricultural analytics | Artificial Neural Networks

## Overview

This project demonstrates an end-to-end ANN workflow using the Agricultural Intelligence dataset. It investigates three related tasks: estimating crop yield, screening for low-yield risk, and assigning a productivity band (Low, Moderate, or High).

The notebook includes data inspection and cleaning, exploratory analysis, preprocessing, model training, validation-based experiments, final test evaluation, scenario analysis, debugging examples, and model persistence.

## Project structure

| Item | Purpose |
|---|---|
| `Crop_Yield_ANN.ipynb` | Main notebook and complete analysis workflow |
| `Agricultural_Intelligence_ANN.csv` | Original synthetic dataset |
| `Agricultural_Intelligence_cleaned.csv` | Cleaned dataset generated during analysis |
| `experiment_tracker.csv` | Recorded model experiment configurations and metrics |
| `models/yield_regression.keras` | Saved yield regression network |
| `models/low_yield_risk.keras` | Saved low-yield risk classifier |
| `models/productivity_classifier.keras` | Saved productivity classifier |
| `models/preprocessing_pipeline.joblib` | Fitted preprocessing and classification metadata |

## Run the project

1. Install Python packages:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn tensorflow joblib
   ```

2. Open `Crop_Yield_ANN.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
3. Keep the CSV files in the same working directory as the notebook.
4. Run the notebook from the first cell to the last cell. This recreates the analysis and saved model artefacts.

A compatible TensorFlow installation is required to load the `.keras` models. Small metric differences can occur across library versions and hardware.

## Evaluation approach

The workflow separates observations by year: earlier years are used for training, a later year for validation, and the final year for test evaluation. Preprocessing is fitted on the training data and then applied to validation and test records. This helps prevent information from the evaluation periods leaking into model fitting.

The notebook compares the ANN regression model with a Linear Regression reference and reports classification metrics for the risk and productivity models. Validation results are used for model selection; the final test set is reserved for the last evaluation.

## Important interpretation notes

- The supplied dataset is synthetic. Its relationships and scores should not be assumed to represent real agricultural conditions.
- Model predictions are associations learned from the available features, not evidence that changing one farm variable will cause a particular yield change.
- What-if scenarios are educational demonstrations, not farming recommendations.
- The risk classifier's precision and recall should be considered together; accuracy alone can hide missed low-yield cases.
- The notebook should be rerun and its outputs checked in the environment used for assessment.

## Individual review before submission

Pathuri Lakshmi Pradeepthi should be able to explain the dataset, cleaning decisions, train/validation/test split, ANN architecture, activation and loss functions, backpropagation, evaluation metrics, experiment comparisons, and limitations. Any external dataset, reference material, or reused code should be acknowledged according to the course's citation rules.
