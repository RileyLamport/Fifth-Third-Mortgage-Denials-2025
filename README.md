# Predicting Mortgage Denials at Fifth Third Bank

**Champion vs. challenger: logistic regression vs. random forest**
Riley Lamport · IS 8036 Survey of Machine Learning and AI · Final Project · December 2026

## Question

Can we predict whether Fifth Third Bank will deny a mortgage application, using only information the bank has before it decides? An early warning would let loan officers review likely denials sooner and let applicants hear about problems, like a high debt-to-income ratio, before they pay fees.

## Data

- **Source:** [HMDA Public Data](https://catalog.data.gov/dataset/hmda-public-data-starting-in-2017) (CFPB/FFIEC), the federal mortgage records lenders report each year
- **Subset:** Fifth Third Bank, Ohio, 2025, applications that were originated (approved) or denied
- **Size:** 18,011 applications, 99 columns; 68.8% approved, 31.2% denied
- **Kaggle dataset:** [Fifth Third Bank Mortgage Applications Ohio 2025](https://www.kaggle.com/datasets/rileylamport/fifth-third-bank-mortgage-applications-ohio-2025)

## Approach

- Kept 13 features the bank knows before deciding (loan purpose, type, lien, HELOC, occupancy, home type, units, co-applicant, loan amount, income, loan-to-value, debt-to-income, loan term)
- Removed columns that leak the answer (denial reasons, interest rate, fees, property value) and protected traits (race, ethnicity, sex, age, neighborhood)
- Compared both models on the same 10 stratified cross-validation folds, scored on AUC and on precision and recall for denials

## Results

| Model | AUC | Accuracy | Precision (denials) | Recall (denials) | F1 (denials) |
| --- | --- | --- | --- | --- | --- |
| Approve everyone (baseline) | 0.500 | 0.688 | – | 0.000 | 0.000 |
| Logistic regression (champion) | 0.770 | 0.764 | 0.689 | 0.446 | 0.541 |
| **Random forest (challenger)** | **0.882** | **0.865** | **0.888** | **0.648** | **0.749** |

**The challenger wins.** The random forest catches 1,138 more denied applications than logistic regression and wrongly flags 670 fewer approved ones. Its worst cross-validation fold (AUC 0.859) beats logistic regression's best (0.795).

**Why:** debt-to-income and loan-to-value have U-shaped relationships with denial. Above 60% debt-to-income, 99.7% of applications were denied. Logistic regression can only fit straight-line effects; giving it those two factors as ranges raises its AUC to 0.847, but the random forest still finishes ahead.

**Limitation:** public HMDA data has no credit scores, and credit history is the most common denial reason (45.2% of denials).

## Files

| File | What it is |
| --- | --- |
| `FifthThird_Mortgage_Denials_Report.docx` | Written report (7 pages) |
| `FifthThird_Mortgage_Denials_Presentation.pptx` | Slide deck (14 slides, with speaker notes) |
| `FifthThird_Mortgage_Denials_LR_vs_RF.ipynb` | Jupyter notebook with the full analysis |
| [Kaggle notebook](https://www.kaggle.com/code/rileylamport/fifth-third-mortgage-denials-lr-vs-random-forest) | The same analysis, runnable online |

## How to run the notebook

1. Download the CSV from the [Kaggle dataset](https://www.kaggle.com/datasets/rileylamport/fifth-third-bank-mortgage-applications-ohio-2025) and put it in the same folder as the notebook.
2. Install the packages: `pip install pandas scikit-learn matplotlib`
3. Open the notebook in VS Code or Jupyter and run all cells (about a minute).

## Tools

Python (pandas, scikit-learn, matplotlib), Jupyter, Kaggle. The comparison was also checked in Orange Data Mining, with results within 0.01.
