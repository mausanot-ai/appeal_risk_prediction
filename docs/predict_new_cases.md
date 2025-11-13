# 04 Predict New Cases

This module applies the trained logistic regression model from `02_modelling_baseline.ipynb` to a dataset of new matters prepared with the same feature structure as the modelling data. The model assigns each case an appeal probability based on pre-sentencing information only.

The output includes  
- an appeal probability for each matter  
- a simple high-risk flag using a 0 point 5 threshold  
- a file that can be imported into Power BI for further analysis and visualisation

This step completes the end-to-end workflow by showing how the model can be used to support early triage and operational reporting.
