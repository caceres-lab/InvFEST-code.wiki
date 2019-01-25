It is a procedure to merge two or more inversions into the same one. It can also incorporate other inversion's information to an original one. 

### Required input

* `old_inv_list` - `VARCHAR(255)`: List of inversions to merge, ex. "6979,6980". DOES NOT INCLUDE the optional.
* `optional_id` - `INT`: Host inversion, can be null. 
* `old_mech_list` - `VARCHAR(255)`:  List of inversions that contribute with mechanism, ex. "6979,6980". Does not include the optional and can be null. 
* `old_bp1s_val` - `INT(11)`: Value for the start in breakpoint 1. Can be null. 
* `old_bp1e_val` - `INT(11)`: Value for the end in breakpoint 1. Can be null. 
* `old_bp2s_val` - `INT(11)`: Value for the start in breakpoint 2. Can be null. 
* `old_bp2e_val` - `INT(11)`: Value for the end in breakpoint 2. Can be null. 
* `old_evo_id` - `INT`: Inversion to provide the evolution info. Does not include the optional and can be null. 
* `old_func_id` - `INT`: Inversion to provide the functional info,ex. "6979,6980". Does not include the optional and can be null. 
* `old_comm_list` - `VARCHAR(255)`: List of inversions that contribute with comments,  ex. "6979,6980". Does not include the optional and can be null.
* `old_status_id` - `VARCHAR(255)`: The status to apply to the inversion.
* `user_id_val` - `INT`: User ID.

> Example of procedure call : `CALL merge_inversions('822',821,'822', 18851311, 18852214, 18854152, 18855268, 822, 822,'822', 'ND', '21', @newinv);`

### Output
*  `new_Inv_id_val` - `INT`: The ID for the new/updated inversion. 

### Cursors
* `predi_cur`: selects all the predictions from the involved inversions (except that giving the name), without repetition.
* `predi_cur_new`: it is a cursor to iterate over all the predictions in a given inversion stored in `working_inv_id`. It returns the coordinates to compare the predictions with themselves.
* `evo_cur`: select orientation of the inversions (except that giving the name) in other species. 
* `vali_cur`: select  all the validations from  the involved inversions (except that giving the name), without repetition.

### Description

First, a basic checkpoint looks for a merging event that involves the same inversions in the input, just to make sure that we are not repeating a merge. 

#### Inversion
If did not select to keep one of the inversions' name, then a new inversion is created. If the user wishes to keep one of the names, then that inversion information is stored in the variables. 

#### Predictions
When the inversion is created or restarted (the id is stored in `working_inv_id`), all the predictions involved in the merge, except for those that were already linked to the current inversion ID, are incorporated to the tables `INVDEST-DB.predictions` and `INVFEST-DB.individuals_detection` again. This new incorporation (instead of editing the inversion ID ) is to make available the access for the other inversions as an historical record. 

#### Validations
The validations are incorporated similarly. All the validations that are not linked to the merged inversion already  are incorporated to the tables `INVDEST-DB.validation` and `INVFEST-DB.individuals_detection` again.

### Set breakpoints
When all the 4 breakpoints have been specified to come from the inversions and are all in the correct order, the procedure `add_BP` is called to add a new line into `INVFEST-DB.breakpoints` as a manual curation. If there is not such list, the procedure `update_BP` will make an default automatic definition. 

#### Status and amount of predictions and validations
The new status is estimated if there is not a previous one that the user wishes to apply. This time, both the list of inversions and the inversion giving the name are taken into account, with the condition:

```WHERE FIND_IN_SET(id, old_inv_list) > 0 OR id = working_inv_id```  

The amount of predictions and validations associated to `working_inv_id` is adjusted and finally all the inversions that are now obsolete are marked. 

#### History
A message is added to the table `INVFEST-DB.inversion_history` to keep track of the merges that have been done. 

#### Mechanism, evolutionary history, functional consequences, comments
If there is an ID list of these fields that have to be incorporated into the inversion, the corresponding tables are updated. 










