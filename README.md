# Early Tool Adoption and Second-Month Activity

An anonymized case study from a joint SDS307 Modern Regression project at SDU University.

## Question

Among customers who start paying in their first 30 days, does the number of different AI tools they use add predictive value for activity in days 31–60, beyond the number of days they were already active?

## Analysis

- Built a first-month cohort and defined a separate second-month activity outcome.
- Compared a baseline logistic regression based on active days with an extended model that also included tool breadth.
- Evaluated the models on a later cohort, keeping predictors in the first-month window.
- Framed the result as a predictive comparison, not as evidence that using more tools causes a customer to stay active.

The case study intentionally excludes the company name, dataset, customer-level records, notebook outputs, charts, and internal metrics. A future reproducible example can show the same method using simulated data rather than employer records.
