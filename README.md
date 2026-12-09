# Pima diabetes screening with a neural network

Final project for CSS322 Scientific Computing (SIIT, Thammasat University), 2026.

A small PyTorch neural network that ranks patients by their risk of diabetes, so that a clinic can test the patients most at risk first. Every setting is chosen by 5-fold cross-validation on the training data, with the data preparation learned inside each fold (no leaks).

**Status:** finished (due 11 December 2026).

## Results

| | AUC (5-fold cross-validation) |
|---|---|
| Course template as given | 0.484 |
| Final network | **0.842 ± 0.028** |
| Logistic regression (baseline) | 0.834 |

- Final setting: median fill for impossible zeros, z-score scaling, Insulin, SkinThickness and BloodPressure left out, one hidden layer of 16 sigmoid neurons, Adam (learning rate 0.01), 40 epochs, 5 networks averaged.
- The network is only slightly better than logistic regression, and the gap is within the noise.
- Screening cut-off 0.266 catches 85% of the diabetic patients (182 of 214), with specificity 0.68.

The commit history follows the experiments in order, one change at a time.

The full write-up is in [report.pdf](report.pdf) (IEEE conference format).

## Data

The Pima Indians Diabetes dataset: 768 women of Pima Indian heritage, aged 21 or older, 8 measurements each, first published in 1988. The course's train/test split is not included in this repository. The public dataset is available from the UCI Machine Learning Repository and Kaggle.

## How to run

Python 3.12 with torch 2.15.0, numpy 2.5.4, pandas 3.1.1, scikit-learn 1.9.1, matplotlib 3.11.2 and jupyterlab 4.6.6.

Put `pima-train.csv` and `pima-test-features.csv` in `notebook/data/`, then open `notebook/my-project.ipynb` and run all cells from top to bottom (about 2 minutes on a laptop CPU). It writes `predictions.csv`; its sha256 should start with `5814a6c4`.

## Credits

The notebook is built from the CSS322 course template, which holds the lessons and the helper functions. My additions are the experiment runs in Part 7, the `drop` setting in `prepare()`, the final settings and the screening cut-off in Part 8.

AI use: Claude (Anthropic) first built a reference version of this project and drafted the report. I then rebuilt this notebook myself from the template, with Claude explaining each step, and my predictions file matches the reference exactly. See the AI-use note in the report.
