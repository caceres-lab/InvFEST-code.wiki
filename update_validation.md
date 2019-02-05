This procedure serves both for adding or editing the basic information of validations.

### Required input

* `type` - `VARCHAR(255)`: Either 'ADD' or 'UPDATE', specifies the aim of the procedure call. 
* `inv_name_val` - `VARCHAR(255)`: Name of the inversion to modify. **Specific for 'ADD'.**
* `research_name_val` - `VARCHAR(255)`: Name of the study that validated the inversion. **Specific for 'ADD'.**
* `val_id` - `INT`: The validation ID. **Specific for 'UPDATE'.**
* `validation_val` - `VARCHAR(255)`: Status that the validation specifies.
* `valiadtion_method_val` - `VARCHAR(255)`: Validation method.  **Specific for 'ADD'.**
* `PCRconditions_val` - `VARCHAR(255)`: Specifications about the experiment.
* `primer_val` - `VARCHAR(255)`: Specifications about the experiment.
* `validation_comment_val` - `TEXT`: Validation comments.
* `checked_val` - `VARCHAR(255)`: This indicates if the status should be forced or not.
* `user_id_val` - `INT`: User ID.

> **Example of procedure call for adding validations:** CALL update_validation('ADD', 'HsInv0004', 'Researcher et al. 2000', NULL, TRUE, 'Polymerase chain reaction (PCR)', '50-75 ng DNA, Taq Biotherm, 0,4 ÂµM/primer, 35 cyc, Tann=57ÂºC, text=1 min.', 'A1B1D1', 'Polymorphic inversion', 'yes', 21 )

> **Example of procedure call for updating validations:** CALL update_validation('UPDATE', NULL, NULL, 26, TRUE, NULL, '50-75 ng DNA, Taq Biotherm, 0,4 ÂµM/primer, 35 cyc, Tann=57ÂºC, text=1 min.', 'A1B1D1', 'Polymorphic inversion', 'yes', 21 )

## Description

First, the inversion ID is stored in `inv_id_val`. After that, a new validation entry is included in the `validation` table and the validations amount in the `inversions` table modified accordingly, or the validation entry is updated, depending on the `type` variable. 

Then, a consensus status for the inversion is calculated:

* If the `checked_val` is 'yes', the status of the validation has to be forced to the inversion, and the previous checked validations are unchecked.
* If the `checked_val` is not 'yes' but there is a checked value from another validation, the inversion status does not change. 
* If the `checked_val` is not 'yes' and there is not a previous checked value, a consensus status is calculated: always a TRUE or FALSE status will have preference, and in the case that both TRUE and FALSE statuses are present, they marked as Ambiguous inversions.

All the predictions are updated with their inversion's status with the `prediction_cur`.
