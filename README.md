# Appeal Risk Prediction Project

This project demonstrates an end to end workflow for estimating the likelihood that a matter will be appealed using only pre sentencing information. The dataset used throughout the project is fully invented and does not represent real cases or real people. It is suitable for demonstration, teaching, and reproducibility testing.

The project is designed to be clear, modular, and easy to follow. Each notebook represents a specific step in the workflow, from data preparation through to model training, comparison, and prediction.

## Project modules

### 01 Data preparation
Prepares the invented dataset for modelling.  
Includes cleaning, variable transformation, basic feature engineering, and creation of a synthetic case identifier.

### 02 Modelling baseline
Builds an interpretable logistic regression model using pre sentencing variables.  
This model provides the strongest performance in the project and serves as the reference point for other approaches.

### 03 Modelling trees
Tests a decision tree model for comparison.  
The tree is less accurate than the logistic regression model but offers interpretability and highlights potential drivers of appeal risk.

### 04 Predict new cases
Applies the trained logistic regression model to new matters prepared with the same feature structure.  
Each matter receives an appeal probability and a simple high risk flag.  
The output can be imported into Power BI for visualisation and reporting.

## Power BI example

A Power BI file is included in the `PowerBI` folder.  
It provides a simple visual overview of the predicted appeal risk and shows how model outputs can be explored interactively.

The report includes three pages.

**Summary page**  
Shows the total number of cases, the average predicted risk, and a distribution of risk probabilities.

**Case details and filters**  
Provides an interactive table of individual cases with slicers for key pre sentencing features such as charge category, complexity, and risk probability.

**Project information and governance**  
Summarises data sources, methods, limitations, and governance considerations.  
Confirms that all data is invented, all case identifiers are synthetic, and the project is intended for demonstration and reproducibility only.

The design is intentionally minimal so that the focus remains on clarity and transparency.

## Key outcome
The project shows that appeal likelihood can be estimated using pre sentencing variables alone.  
The logistic regression model performs reliably and remains the preferred approach for this proof of concept.

## Purpose and limitations
The dataset is entirely invented.  
The project focuses on method clarity and reproducibility.  
The structure is suitable for extension or adaptation to real data.

## Reproducibility
All notebooks use relative paths and can run on any machine once the repository is cloned.  
The logistic regression pipeline is saved as a model file and can be loaded directly for prediction.

_Last updated: 13 November 2025_
