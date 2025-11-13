# Data Preparation Notes

**Notebook:** 00_setup_and_prep.ipynb  
**Purpose:** Build a clean anonymised dataset for supervised classification of appeal likelihood.

### Filtering logic
Removed:
- Not guilty verdicts (`verdict ng`, `verdict not guilty`)
- Mental illness, unfit, or not criminally responsible
- Remitted to local court
- Vacated or no further proceedings

### Outcome grouping
- Plea of guilty → `plea_guilty`
- Jury verdicts of guilty → `verdict_guilty`
- Judge-alone verdicts of guilty → `judge_alone_verdict`
- All others excluded or reassigned

### Privacy steps
- Replaced `case_id` with sequential `synthetic_case_id`
- No personal data retained
- Output stored at `data/anonymised/court_outcomes_anonymised.csv`

### Verification checks
- Asserted no unmapped outcomes
- Confirmed three unique outcome categories
- Confirmed presence of target variable `is_case_appealed`
