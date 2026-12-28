# Predicting Learning Styles from Personality Traits Using Fuzzy Support Vector Machines

[**Explore the Research Methodology, Experimental Results, and Comparative Model Analysis**](Learning_Styles_Fuzzy_SVM_Complete.ipynb)

## Research Overview

This study investigates whether the Big Five personality traits can predict an individual's dominant VARK learning preference. Using 227 questionnaire responses, I evaluated the performance of a Fuzzy Support Vector Machine (FSVM) against five classification models, including conventional SVM, Random Forest, XGBoost, Logistic Regression, and a Voting Classifier.

## Research Contribution

I was one of the initial contributors to this research project. My responsibilities included exploratory data analysis, feature selection, machine learning model development, and comparative performance evaluation. I also investigated how class imbalance and tied VARK scores influenced classification performance.

The research was subsequently presented at the **3rd International Conference on Emerging Trends and Applications in Artificial Intelligence (ICETAI 2026)** in Istanbul, Türkiye.

[**View Official Conference Programme – ICETAI 2026 (Paper ID 113)**](https://icetai.net/schedule.php)

## Research Methodology

- **Target Classification:** Assigned each record to one of four VARK categories (Visual, Aural, Read/Write, or Kinesthetic) based on the highest questionnaire score. Ties were resolved according to the original column order in the full dataset.
- **Feature Selection:** Compared the five OCEAN personality traits with a combined pool of nine features incorporating Activist, Reflector, Theorist, and Pragmatist scores. Five features were selected within each training fold for the combined experiment.
- **Cross-Validation:** Applied nested cross-validation with five outer folds for performance evaluation and three inner folds for SVM hyperparameter tuning. Identical nine-score profiles were kept within the same fold.
- **Data Preprocessing:** Performed feature scaling and SMOTE exclusively within training folds to prevent data leakage.
- **Fuzzy Membership:** Assigned weights to training observations based on their distance from their respective class centres.
- **Model Interpretation:** Examined feature importance and trained a separate decision tree to interpret classification patterns.

## Experimental Results

| Dataset | Candidate Features | Fuzzy SVM Macro F1 | SVM Macro F1 | Majority Baseline Macro F1 |
|---|---|---:|---:|---:|
| All 227 records | OCEAN | 0.272 | 0.270 | 0.196 |
| All 227 records | Combined | 0.332 | 0.321 | 0.196 |
| 184 records without ties | OCEAN | 0.254 | 0.275 | 0.221 |
| 184 records without ties | Combined | 0.228 | 0.216 | 0.221 |

## Key Findings

- Fuzzy SVM and conventional SVM achieved nearly identical macro F1 scores when using personality traits alone across all 227 records.
- Incorporating additional learning preference features improved the Fuzzy SVM macro F1 score from 0.272 to 0.332 on the full dataset.
- Excluding the 43 records with tied highest VARK scores reversed this improvement, highlighting the sensitivity of classification performance to target assignment.
- Kinesthetic was the dominant category, accounting for 146 of 227 records. A majority-class classifier achieved 64.3% accuracy despite failing to identify any of the remaining three classes.
- Macro F1 provided a more informative evaluation of classification performance by assigning equal importance to all four categories.

## Limitations

The relatively small sample size, uneven class distribution, and presence of tied questionnaire scores limit the generalizability of the findings. The results suggest that personality traits alone have limited predictive ability for distinguishing between VARK learning preferences in this dataset.

## Technologies and Libraries

- Python
- NumPy and Pandas
- Scikit-learn
- XGBoost
- Matplotlib and Seaborn
- Jupyter Notebook

## Reproducibility

The notebook includes saved visualizations, classification reports, and experimental results. Reproducing the analysis requires authorized access to the original Excel workbook, which is excluded from this repository.

1. Use Python 3.12 and install the required dependencies using `python -m pip install -r requirements.txt`.
2. Place a workbook matching `LearningAnalyticsRaw*.xlsx` in the notebook directory or specify `DATA_PATH` in the first code cell.
3. Open the notebook in VS Code or Jupyter, select the appropriate Python environment, and execute the cells in sequence.

### Required Dataset Columns

- **Personality Traits:** Extraversion, Agreeableness, Conscientiousness, Neuroticism, Openness
- **Learning Preferences:** Activist, Reflector, Theorist, Pragmatist
- **VARK Scores:** V, A, R, K
