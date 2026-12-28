# Predicting Learning Styles from Personality Traits using Fuzzy Support Vector Machines

[View the analysis, plots and classification reports](Learning_Styles_Fuzzy_SVM_Complete.ipynb)

Can five personality scores predict a person's highest VARK questionnaire score? I explored this question using 227 questionnaire records and compared Fuzzy SVM with a conventional SVM, Random Forest, XGBoost, logistic regression and a voting classifier.

## My contribution

I contributed to the exploratory analysis and machine learning experiments in the original research project. This repository presents my subsequent reanalysis of the classification task. I examined how class imbalance, feature selection and tied questionnaire scores affected the results.

## Findings

The five personality scores alone produced nearly identical macro F1 scores for Fuzzy SVM and conventional SVM. Adding four learning preferences to the candidate features improved Fuzzy SVM performance on the full sample. The result reversed when I excluded the 43 records with tied highest scores.

| Records | Candidate features | Fuzzy SVM macro F1 | SVM macro F1 | Majority macro F1 |
|---|---|---:|---:|---:|
| All 227 | OCEAN | 0.272 | 0.270 | 0.196 |
| All 227 | Combined | 0.332 | 0.321 | 0.196 |
| 184 with a single maximum | OCEAN | 0.254 | 0.275 | 0.221 |
| 184 with a single maximum | Combined | 0.228 | 0.216 | 0.221 |

Kinesthetic accounted for 146 of 227 records. Predicting Kinesthetic for everyone gave 64.3% accuracy while missing every other class. Macro F1 gives each of the four classes equal weight. The small minority groups make these estimates sensitive to individual errors.

## Method

- I assigned the highest VARK score to Visual, Aural, Read/Write or Kinesthetic. Ties followed that column order in the full sample.
- I compared the five OCEAN traits with a pool of nine features that included Activist, Reflector, Theorist and Pragmatist. In the combined experiment, I selected five features within each training fold.
- I used five outer folds for evaluation and three inner folds to tune the SVM regularization parameter. Identical nine-score profiles stayed in the same fold.
- I fitted the scaler and applied SMOTE within training folds. For Fuzzy SVM, each training observation received a weight based on its distance from its own class centre.
- I also examined feature importance and fitted a separate decision tree to interpret the splits.

These results concern questionnaire preferences. The study did not measure academic achievement or the effectiveness of teaching methods.

## Running the notebook

The notebook includes the saved figures and results. Rerunning the analysis requires authorized access to the original Excel workbook, which is excluded from the repository.

1. Use Python 3.12 and install dependencies with `python -m pip install -r requirements.txt`.
2. Place one workbook matching `LearningAnalyticsRaw*.xlsx` beside the notebook or set `DATA_PATH` in the first code cell.
3. Open the notebook in VS Code or Jupyter, select the Python environment and run the cells in order.

The workbook uses numeric columns named Extraversion, Agreeableness, Conscientiousness, Neuroticism, Openness, Activist, Reflector, Theorist, Pragmatist, V, A, R and K.
