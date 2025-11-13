# Data Profiling and Cleaning Notes

**Notebook:** 01_data_profile_cleaning.ipynb  
**Purpose:** Profile and clean the anonymised court outcomes dataset to create a single modelling-ready file for the Risk of Appeal prediction pilot.

---

### Summary
This notebook transforms the anonymised dataset into a consistent and analysable form suitable for modelling.  
It standardises column names, normalises categorical values, removes duplicates, consolidates rare categories, and documents feature relevance for modelling decisions.

**Input:**  
`data/anonymised/court_outcomes_anonymised.csv`

**Output:**  
`data/anonymised/court_outcomes_model.csv`

---

### Cleaning and transformation steps
1. Standardised column names to lowercase with underscores  
2. Trimmed whitespace and cleaned text fields  
3. Dropped duplicate rows  
4. Confirmed data types (numeric and boolean consistent)  
5. Consolidated raw `court_outcome` into a grouped version (`court_outcome_grouped`)  
6. Combined rare categories (<1%) into `other`  
7. Managed suburb cardinality (top 25 suburbs retained; others grouped as `other`)  
8. Removed redundant columns (`court_outcome`, `is_guilty`)  
9. Produced a single, modelling-ready dataset

---

### Feature relevance summary
| Feature | Relevance |
|----------|------------|
| **court_suburb** | Relevant – location may correlate with appeal rates |
| **charge** | Relevant – offence category predictive |
| **court_outcome_grouped** | Relevant – captures disposition outcome type |
| **case_size** | Relevant – proxy for case scale or complexity |
| **is_special_interest** | Relevant – rare but likely predictive |
| **is_anti_corruption** | Relevant – often appealed |
| **is_domestic_violence** | Relevant – potential driver of appeal likelihood |
| **has_victim_death** | Relevant – severity indicator |
| **is_victimless** | Consider – may be weak or redundant |
| **has_multiple_accused** | Consider – possible proxy for complexity |
| **has_first_nation_subjects** | Consider – use with governance awareness |
| **is_case_appealed** | Target variable |
| **court_outcome** | Dropped – replaced by grouped version |
| **is_guilty** | Dropped – constant across dataset |

---

### Quality checks
- Verified presence of target variable `is_case_appealed`  
- Confirmed grouped outcome categories are correct (three valid values)  
- Checked absence of duplicates and identifiers  
- Confirmed consistent column data types

