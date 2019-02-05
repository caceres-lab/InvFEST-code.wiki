Adds the new ID of a new validation entry to an existing inversion. This process automatically updates the status of the inversion.

### Required input

*`inv_name_val` - `VARCHAR(255)`: Name of the inversion to modify.
* `research_name_val` - `VARCHAR(255)`: Name of the study that validated the inversion. 
* `validation_val` - `VARCHAR(255)`: Status that the new validation specifies
* `valiadtion_method_val` - `VARCHAR(255)`: Validation method
* `PCRconditions_val` - `VARCHAR(255)`: Specifications about the experiment
* `primer_val` - `VARCHAR(255)`: Specifications about the experiment.
* `validation_comment_val` - `TEXT`: Validation comments.
* `checked_val` - `VARCHAR(255)`: This indicates if the status should be forced or not.
* `user_id_val` - `INT`: User ID.

### Cursors

* `prediction_cur`: Selects the research ID and research name for the predictions in the inversion. 

## Description

First, since only the inversion name is inputed, the inversion ID is stored in `inv_id_val`. After that, a new validation entry is included in the `validation` table and the validations amount in the `inversions` table modified accordingly. 

Then, a consensus status for the inversion is calculated:

* If the `checked_val` is 'yes', the status of the validation has to be forced to the inversion, and the previous checked validations are unchecked.
* If the `checked_val` is not 'yes' but there is a checked value from another validation, the inversion status does not change. 
* If the `checked_val` is not 'yes' and there is not a previous checked value, a consensus status is calculated: always a TRUE or FALSE status will have preference, and in the case that both TRUE and FALSE statuses are present, they marked as Ambiguous inversions.

All the predictions are updated with their inversion's status with the `prediction_cur`.
