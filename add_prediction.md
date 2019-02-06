It is a procedure that adds new predictions to the database, creating or updating inversions as needed. When a prediction matches more than one inversion, it is used as a bridge to merge them. When not all the predictions agree with the current inversion breakpoints, the inversion is marked as 'Complex'.

### Required input

* `newInv_chr_val` - `VARCHAR(255)`: Chromosome for the new prediction.
* `newInv_bp1s_val`, `newInv_bp1e_val`, `newInv_bp2s_val`, `newInv_bp2e_val` - `INT`: Coordinates for the new prediction.
*  `newInv_studyName_val` - `VARCHAR(255)`: Study name for the new prediction.
* `user_id_val` - `INT`: User ID


### Cursors

* `merge_inv_cur`: given a set of coordinates stored in `newInv_RBP1s_val`, `newInv_RBP1e_val`, `newInv_RBP2s_val`, `newInv_RBP2e_val` and `newInv_chr_val`, it finds the IDs of inversions that overlap [breakpoint-to-breakpoint](https://github.com/caceres-lab/InvFEST-code/wiki/Frequently-asked-questions) with the [latest inversion breakpoints](https://github.com/caceres-lab/InvFEST-code/wiki/Frequently-asked-questions), and counts the total amount of predictions that they have.

* `predictions_merged_cur`: it counts the amount of predictions that match [breakpoint-to-breakpoint](https://github.com/caceres-lab/InvFEST-code/wiki/Frequently-asked-questions) with the coordinates stored in `newInv_RBP1s_val`, `newInv_RBP1e_val`, `newInv_RBP2s_val`, `newInv_RBP2e_val` and `newInv_chr_val` for a given inversion ID stored in `inv_id_merged_val`.

### Description

First, the confidence interval of the study is stored in `prediction_error_val`. If the breakpoints provided as input are smaller than the confidence interval, this margin of error is added to either side of the breakpoints. The new coordinates are stored in `newInv_RBP1s_val`, `newInv_RBP1e_val`, `newInv_RBP2s_val` and `newInv_RBP2e_val`.

The information for the processing is prepared: the amount of overlapping inversions (`num_rows_merged`), possible new inversion name (`name_val`) and possible new research ID (`newInv_id_val`).

Then there are three possible situations:

* New inversions (`num_rows_merged` =0): The new information is incorporated to the inversions table and predictions table; the procedure `update_BP` makes automatic breakpoints for the new inversion. 
* Unique match (`num_rows_merged` = 1): The existing inversion is updated (tables `predictions` and `inversions` are modified). 
* Bridge prediction (`num_rows_merged` > 1): A list is build with the IDs of all the overlapping inversions, and the procedure `merge_inversions` is called to join them together. However, if there was a previous split event between some of the inversions in the list, a message warns about it.

Finally, in all cases the breakpoints are updated with `update_BP` and the complexity is revised with `revise_compexity`.

