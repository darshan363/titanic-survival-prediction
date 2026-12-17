# Titanic Survival Prediction

This is my project for Kaggle's **Titanic: Machine Learning from Disaster** competition. The task is to predict whether each passenger survived.

## What I worked on

- Explored the training and test data with Pandas, Matplotlib, and Seaborn.
- Created features such as passenger title, family size, sex and passenger class, and ticket group size.
- Built preprocessing pipelines for missing values, scaling, and categorical encoding.
- Compared Logistic Regression, Random Forest, and XGBoost.
- Tried a Stacking Classifier and inspected false-positive and false-negative predictions.

## Results

These are the accuracy scores from one stratified 75/25 train-validation split in `02_modeling.ipynb`:

| Model | Validation accuracy |
|---|---:|
| Logistic Regression | 0.8072 |
| XGBoost | 0.7937 |
| Random Forest | 0.8161 |
| Stacking Classifier | 0.8206 |

My first Kaggle submission received an accuracy score of **0.75598**. The file for that submission is `submission_first_attempt.csv`. The difference between the validation score and the Kaggle score suggests that this validation split was not a perfect estimate of performance on the unseen test data.

The final modelling notebook keeps all labelled training rows. In an earlier version, I had removed one row during experimentation; after checking it, I found it was a valid passenger record and stopped excluding it. The existing first-submission CSV is kept as a record of the earlier attempt.

## Project files

```text
titanic-survival-prediction/
├── data/
│   └── README.md
├── notebooks/
│   ├── 01_eda.ipynb
│   └── 02_modeling.ipynb
├── submission_first_attempt.csv
├── requirements.txt
└── README.md
```

## Run the notebooks

1. Download `train.csv` and `test.csv` from the [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic).
2. Put both files inside the `data/` folder. See `data/README.md`.
3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Open Jupyter from the project folder and run `01_eda.ipynb`, followed by `02_modeling.ipynb`.
5. In the last section of `02_modeling.ipynb`, change `MAKE_SUBMISSION` to `True` to create a new `submission.csv`.

The competition data is not included in this repository. Download it from Kaggle after joining the competition.
