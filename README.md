# Climate-Risk-and-Health-Prediction
This capstone project predicts whether a death record from Uganda is climate-sensitive. The target column is `is_climate_sensitive` (1 = climate-sensitive, 0 = not). The records include age, gender, zone (rural or peri-urban), village, date of death and the weather on that day.
Five models are compared with **grouped cross-validation** (each village is kept inside one fold). Random Forest and Gradient Boosting are improved with **grid search**, and the final model (tuned Gradient Boosting) is used to predict the unseen test records.

> The project-description file in the supplied archive was empty, so the work follows the assignment steps communicated separately. The supplied data dictionary describes extra satellite climate variables (rainfall, temperature, vegetation, elevation, slope), but their values are not in the supplied train/test CSV files. They were not used and no missing measurements were invented.
## Repository structure
```
Group_61_Climate_Risk_Capstone/
├── Group_61_Climate_Risk_Capstone_Project.ipynb   # the completed notebook
├── README.md
├── requirements.txt                               # Python libraries needed
├── data/
│   ├── Climate_train.csv                          # labelled training records (3,146 rows)
│   ├── Climate_test.csv                           # records to predict (1,030 rows)
│   ├── downloaded_climate_features_data_dictionary.csv
│   └── data_dictionary.csv
├── outputs/
│   ├── Climate_Test_Predictions.csv               # predicted class and probability for each test record
│   └── project_summary.json                       # short summary of the run
```

## Dataset
- Training: 3,146 rows and 13 columns, including the target.
- Test: 1,030 rows and 12 columns, without the target.
- The data files are the original files supplied for the project, unchanged.
- Important finding: only 2.5% of the test rows come from villages that appear in the training data, so `location` was not used as a feature and validation was grouped by village.

## Notebook sections
1. Project Overview and Objectives
2. Import and Setup
3. Loading Dataset (first look at the data)
4. Data Quality Checks (missing values, duplicates, target, categories, test locations)
5. Exploratory Data Analysis (target, demographics, climate variables, time, locations)
6. Feature Engineering (year, month, day of year, month encodings, temperature range, child flags, age group, rainy-season flag)
7. Modelling Strategy and Validation (preprocessing pipeline, 5-fold grouped cross-validation)
8. Model Training and Comparison (baseline, Logistic Regression, Random Forest, Gradient Boosting, Hist Gradient Boosting)
9. Hyperparameter Tuning (grid search for Random Forest and Gradient Boosting)
10. Final Model Evaluation (metrics, confusion matrix, ROC curve, cut-off table)
11. Feature Importance
12. Predictions on the Test Set
13. Conclusions, Limitations and Recommendations

## Validation results (5-fold grouped cross-validation)
| Model | Accuracy | Balanced accuracy | Precision | Recall | F1-score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|---:|
| Baseline (majority class) | 0.651 | 0.500 | 0.651 | 1.000 | 0.788 | 0.500 | 0.651 |
| Logistic Regression | 0.718 | 0.727 | 0.842 | 0.698 | 0.762 | 0.806 | 0.881 |
| Random Forest | 0.740 | 0.731 | 0.825 | 0.762 | 0.792 | 0.817 | 0.888 |
| Gradient Boosting | 0.746 | 0.708 | 0.787 | 0.835 | 0.810 | 0.817 | 0.889 |
| Hist Gradient Boosting | 0.733 | 0.701 | 0.787 | 0.809 | 0.797 | 0.804 | 0.882 |

After grid search, tuned Gradient Boosting (`learning_rate=0.05`, `max_depth=3`, `n_estimators=100`) had the best ROC-AUC (0.820, against 0.818 for tuned Random Forest) and became the final model:

| Final model: tuned Gradient Boosting | Score |
|---|---:|
| Accuracy | 0.745 |
| Balanced accuracy | 0.704 |
| Precision | 0.783 |
| Recall | 0.841 |
| F1-score | 0.811 |
| ROC-AUC | 0.819 |
| PR-AUC | 0.889 |

The two tuned models are practically equal. Every score is measured on villages the model had not seen.

## Important findings
- 2,047 records (65.07%) are labelled 1 and 1,099 (34.93%) are labelled 0.
- There are no missing values and no duplicates in either file.
- Age is the strongest signal. The share labelled 1 is about 0.82 to 0.91 for children aged 5 and under and 0.29 for people over 70. Age and year together account for about 86% of the final model's feature importance.
- The weather columns separate the two classes very little on their own. Zone and gender show small differences.
- The share labelled 1 falls over the years (about 0.77 to 0.80 in 2008 to 2010 and about 0.46 to 0.57 in 2017 to 2021), which may partly reflect changes in how records were kept.
- The final model finds 84% of the real class-1 records but only 57% of the real class-0 records.
- Test predictions: 727 records as class 1 and 303 as class 0.
- The model predicts the supplied label. It does not establish climate causation.

## Run the notebook
Anaconda users already have the libraries. Otherwise install them:
```bash
pip install -r requirements.txt
```
Start Jupyter from the project folder:
```bash
jupyter notebook Group_61_Climate_Risk_Capstone_Project.ipynb
```
Run the cells from top to bottom (Kernel → Restart & Run All). The grid search takes about a minute. Scores can differ very slightly with other library versions, and running the notebook rewrites the files in `outputs/`.

## Limitations
- The project-description file was empty.
- The formal definition of `is_climate_sensitive` was not supplied.
- The additional climate feature values described in the data dictionary were not supplied.
- Only 39 training villages are available, so the validation scores carry some uncertainty.
- The model is better at finding class 1 than class 0.
- Feature importance and observed patterns are associations and do not prove causation.
- The test file has no labels, so test accuracy cannot be calculated.
- This is an educational modelling exercise, not a validated climate-health decision-support system.
