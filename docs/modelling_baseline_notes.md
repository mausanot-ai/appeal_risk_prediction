# Modelling baseline notes

## Objective
Establish a transparent and interpretable baseline model to predict the likelihood of a case being appealed using only pre sentencing variables. This is the benchmark for later models.

## Source data
- Input: data anonymised court outcomes anonymised csv
- Prepared in 01 data preparation ipynb
- Identifiers replaced with synthetic ids
- Only pre sentencing variables included

## Method
1. Data loading and schema checks
2. Feature selection excluding identifiers and target
3. Preprocessing
   - Numeric median imputation and standard scaling
   - Categorical most frequent imputation and one hot encoding
   - Combined with a column transformer
4. Model logistic regression with balanced class weights
5. Train test split 75 and 25 random state 42
6. Evaluation
   - ROC AUC
   - Precision recall AUC
   - Classification report at threshold 0.5
   - Top decile lift analysis

## Model performance summary
**ROC AUC:** 0.786  
**Average precision PR AUC:** 0.438  

### Report at threshold 0.5
| Class | Precision | Recall | F1 score | Support |
|:------|:----------:|:-------:|:---------:|:--------:|
| 0 not appealed | 0.927 | 0.745 | 0.826 | 153 |
| 1 appealed | 0.291 | 0.640 | 0.400 | 25 |

| Metric | Score |
|:-------|:------:|
| Accuracy | 0.730 |
| Macro avg F1 | 0.613 |
| Weighted avg F1 | 0.766 |

### Confusion matrix
| | Pred 0 | Pred 1 |
|:--|:--:|:--:|
| True 0 | 114 | 39 |
| True 1 | 9 | 16 |

### Top decile summary
| Metric | Value |
|:--------|:------:|
| k | 0.10 |
| Cutoff probability | 0.7820484835563284 |
| Share selected | 0.10112359550561797 |
| Base rate | 0.1404494382022472 |
| Top segment rate | 0.3888888888888889 |
| Lift | 2.7688888888888887 |
| Cases in top segment | 18 |

### Top decile cases
| synthetic_case_id | is_case_appealed | proba |
|:------------------:|:----------------:|:------:|
| 9000003 | 1 | 0.957628 |
| 9000123 | 1 | 0.924085 |
| 9000229 | 0 | 0.914775 |
| 9000165 | 1 | 0.896955 |
| 9000195 | 0 | 0.896715 |
| 9000051 | 1 | 0.881454 |
| 9000308 | 0 | 0.858782 |
| 9000598 | 1 | 0.855487 |
| 9000622 | 0 | 0.855484 |
| 9000637 | 1 | 0.848880 |

![ROC and PR curves](../figures/fd777c5c-3509-49d5-a1eb-a15de23846e4.png)

## Audit
- Notebook 02 modelling baseline
- Random state 42
- Executed in Sydney local time
