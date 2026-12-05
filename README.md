# Pima diabetes screening with a neural network

Final project for CSS322 Scientific Computing (SIIT, Thammasat University), 2026.

A small PyTorch neural network that ranks patients by their risk of diabetes, so that a clinic can test the patients most at risk first. Every setting is chosen by 5-fold cross-validation on the training data, with the data preparation learned inside each fold (no leaks).

**Status:** in progress (due December 2026).

## Data

The Pima Indians Diabetes dataset: 768 women of Pima Indian heritage, aged 21 or older, 8 measurements each, first published in 1988. The course's train/test split is not included in this repository. The public dataset is available from the UCI Machine Learning Repository and Kaggle.

## How to run

Python 3.12 with torch 2.15.0, numpy 2.5.4, pandas 3.1.1, scikit-learn 1.9.1, matplotlib 3.11.2 and jupyterlab 4.6.6.

Put `pima-train.csv` and `pima-test-features.csv` in `pima-nn/data/`, then run the notebook from top to bottom.

## Credits

The notebook is built from the CSS322 course template. Claude (Anthropic) wrote the code and drafted the report. I am studying it step by step so I can explain every part; see the AI-use note in the report.
