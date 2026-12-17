# Titanic: Survival Prediction

A machine learning project based on Kaggle's Titanic challenge. I explored the passenger data, prepared features, compared classification models, checked validation errors and made a Kaggle submission.

## Project structure

```text
titanic-survival-prediction/
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── gender_submission.csv
├── notebooks/
│   ├── 01_eda.ipynb
│   └── 02_modeling.ipynb
├── submissions/
│   └── submission_first_attempt.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## Dataset

The `data` folder contains the CSV files from the Titanic competition download:

- `train.csv`: 891 labelled passenger records.
- `test.csv`: 418 passenger records where the survival label is hidden.
- `gender_submission.csv`: the example submission supplied by Kaggle.

Kaggle marks the dataset license as subject to the competition rules. Check those terms before redistributing the CSV files in a public repository. The notebooks expect these files in `data/`.

## Running the notebooks

1. Install the packages in `requirements.txt`.
2. Start Jupyter from the project folder.
3. Run `notebooks/01_eda.ipynb` for the data exploration.
4. Run `notebooks/02_modeling.ipynb` for preprocessing, model training, validation and error analysis.

The notebooks find the `data` folder whether Jupyter is started from the repository root or from `notebooks/`.

## What I tried

The modelling notebook includes feature creation (titles, sex/class combinations, family size, and ticket group size), imputation, transformations, one-hot encoding, and these classifiers:

- Logistic Regression
- Random Forest
- XGBoost
- A Stacking Classifier combining the three models

I also compared a sample-weighted Random Forest and looked at false positives and false negatives across passenger groups.

## Results

The current notebook uses all 891 labelled rows and a stratified 25% validation split. On that split, the stacking model gave:

| Metric | Validation result |
|---|---:|
| Accuracy | 0.8206 |
| Precision | 0.7556 |
| Recall | 0.7907 |
| F1 | 0.7727 |
| ROC-AUC | 0.8664 |

My first Kaggle submission received a public leaderboard score of **0.75598**. The file is kept in `submissions/submission_first_attempt.csv`. The Kaggle score and the local validation results are different measurements, so they should not be compared as if they were the same split.

## Notes

- The model settings are fixed in the notebook; the XGBoost settings are not presented as the winner of a valid XGBoost grid search.
- `Family_size` and `IsAlone` are created and used in error analysis, but are not currently included in the transformed model features.
- The weighted stacking experiment is optional and turned off by default.
- The notebook does not create a new submission automatically. Set `MAKE_SUBMISSION = True` in the last code cell to save `submissions/submission.csv`.
