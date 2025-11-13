# 03 Modelling Trees

This notebook tested a decision tree model to predict the likelihood of appeal, building on the baseline logistic regression model from `02_modelling_baseline.ipynb`.

The decision tree achieved a ROC AUC of **0.53** and PR AUC of **0.18**, well below the logistic baseline (**ROC AUC 0.78**, **PR AUC 0.37**).  
The model’s overall accuracy was **0.58**, with **precision 0.18** and **recall 0.55** for the appeal class, indicating it identified about half of true appeals but generated many false positives.  
The ROC and precision–recall curves confirm low discriminative power, with performance only marginally above random.  

Despite modest predictive accuracy, the tree added interpretability.  
Top features by Gini importance — `has_first_nation_subjects`, `has_victim_death`, `is_domestic_violence`, `has_multiple_accused`, and `is_special_interest` — align with expectations that complex, sensitive, or high-profile matters are more likely to be appealed.

| Metric | Value | Interpretation |
|---------|--------|----------------|
| ROC AUC | 0.530 | Weak discrimination; close to random |
| PR AUC  | 0.180 | Slightly above random baseline (~0.14) |
| Accuracy | 0.577 | Low accuracy; many false positives |
| Precision (appeal) | 0.177 | Low positive predictive value |
| Recall (appeal) | 0.550 | Detected about half of true appeals |

For the proof of concept, the **logistic regression** remains the preferred model for predicting appeal likelihood, offering stronger generalisation and precision–recall balance.  
The **decision tree** supports interpretability and governance by confirming that certain pre-sentencing characteristics, particularly those related to case complexity and sensitivity, are consistently associated with higher appeal risk.
