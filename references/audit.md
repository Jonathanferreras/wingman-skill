# AUDIT

Inventory the behaviors at risk. Rank simplifications by evidence, benefit, effort and regression risk. Check consumers, runtime registration, configuration and tests before declaring code unused. Suggest a before-and-after check for each removal. No edits.

Inventory features by input and observable output. Trace callers across packages and dynamic entry points. Separate safe removals from candidates needing evidence. For each high-value candidate give a baseline check, smallest reversible change and rollback trigger. Preserve independent deployability and meaningful test seams. Recommend one first task the developer can own. Do not delete or refactor during the audit.
