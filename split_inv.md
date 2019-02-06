It is a procedure to split an inversion into two different ones.

### Required input

* `old_inv_id_val` - `INT`: ID for the inversion to split.
* `new_inv1_pred_list` - `VARCHAR(255)`: List of predictions that support one of the new inversions.
* `new_inv2_pred_list` - `VARCHAR(255)`: List of predictions that support the other inversion.
* `new_inv1_valid_list` - `VARCHAR(255)`: List of validations that support one of the new inversions.
* `new_inv2_valid_list` - `VARCHAR(255)`: List of validations that support the other inversion.
* `inv1_status_val` - `VARCHAR(255)`: Status for one of the inversions.
* `inv2_status_val` - `VARCHAR(255)`: status for the other inversion.
* `user_id_val` - `INT`: User ID.

### Cursors

* `table_pred1_cur`, `table_pred2_cur`,`table_val1_cur`,`table_val2_cur`: They iterate on the lines of a temporary table. 


### Description

For each new inversion, a copy of the original one is made in the `inversions` table, the predictions and validations associated to that are incorporated and a new name is given to the inversion. Once they are both incorporated to the database, the `update_BP` and `revise_complexity` procedures are called for each of them. 





