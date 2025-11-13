Data dictionary for court_outcomes_anonymised.csv

synthetic_case_id  
  Integer synthetic identifier mapped one to one from the internal case id.  
  Not used in the model. Kept only for traceability in the anonymised file.

court_outcome  
  Categorical outcome recorded by the court in the source data.  
  Not used directly in the model. Replaced by court_outcome_grouped.

court_suburb  
  Categorical suburb for the court location.  
  Used as a categorical predictor in the model.

charge  
  Categorical principal charge category or law code.  
  Used as a categorical predictor in the model.

case_size  
  Categorical matter size bucket.  
  Used as a categorical predictor in the model.

case_weighting  
  Integer complexity weighting used for internal workload management.  
  Available for profiling and potential future models, not used in the current model.

case_complexity  
  Integer subjective or rules based complexity score.  
  Available for profiling and potential future models, not used in the current model.

is_special_interest  
  Boolean True if the case is flagged as special interest.  
  Used as a binary predictor in the model.

is_guilty  
  Boolean True if any finding of guilt is recorded, including plea guilty or verdict guilty.  
  Derived from court_outcome. Not used in the current model.

is_anti_corruption  
  Boolean True if the matter relates to anti corruption.  
  Used as a binary predictor in the model.

is_domestic_violence  
  Boolean True if the matter involves domestic or family violence.  
  Used as a binary predictor in the model.

has_victim_death  
  Boolean True if any victim death is involved.  
  Used as a binary predictor in the model.

no_of_victims  
  Integer number of victims involved.  
  Available for profiling and potential future models, not used in the current model.

is_victimless  
  Boolean True if there is no direct victim.  
  Convenience flag derived from no_of_victims. Used as a binary predictor in the model.

no_of_subjects  
  Integer number of accused subjects.  
  Available for profiling and potential future models, not used in the current model.

has_multiple_accused  
  Boolean True if more than one accused subject is involved.  
  Convenience flag derived from no_of_subjects. Used as a binary predictor in the model.

no_of_witnesses  
  Integer number of witnesses.  
  Available for profiling and potential future models, not used in the current model.

first_nation_subjects  
  Integer number of First Nations subjects involved.  
  Available for profiling and potential future models, not used in the current model.

has_first_nation_subjects  
  Boolean convenience flag True if any First Nations subjects are involved.  
  Derived from first_nation_subjects. Used as a binary predictor in the model.

case_count  
  Integer count of related matters grouped administratively into a single case.  
  Available for profiling and potential future models, not used in the current model.

is_case_appealed  
  Boolean target variable True if the case proceeded to appeal.  
  This is the outcome the model is trained to predict.

court_outcome_grouped  
  Categorical grouped court outcome used in the model.  
  Derived from court_outcome to combine similar detailed outcomes into broader groups.  
  Current values include:  
    plea_guilty for any plea guilty outcome  
    verdict_guilty for any jury or magistrate guilty verdict  
    judge_alone_verdict for guilty verdicts in judge alone trials
