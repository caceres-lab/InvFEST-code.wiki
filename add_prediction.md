It is a procedure that adds new predictions to the database, creating or updating inversions as needed. When a prediction matches more than one inversion, it is used as a bridge to merge them. When not all the predictions agree with the current inversion breakpoints, the inversion is marked as 'Complex'.



### Cursors

* `merge_inv_cur`: given a set of coordinates stored in `newInv_RBP1s_val`, `newInv_RBP1e_val`, `newInv_RBP2s_val`, `newInv_RBP2e_val` and `newInv_chr_val`, it finds the IDs of inversions that overlap [breakpoint-to-breakpoint](https://github.com/caceres-lab/InvFEST-code/wiki/Frequently-asked-questions) with the [latest inversion breakpoints](https://github.com/caceres-lab/InvFEST-code/wiki/Frequently-asked-questions), and counts the total amount of predictions that they have.

* `predictions_merged_cur`: it counts the amount of predictions that match [breakpoint-to-breakpoint](https://github.com/caceres-lab/InvFEST-code/wiki/Frequently-asked-questions) with the coordinates stored in `newInv_RBP1s_val`, `newInv_RBP1e_val`, `newInv_RBP2s_val`, `newInv_RBP2e_val` and `newInv_chr_val` for a given inversion ID stored in `inv_id_merged_val`.

### Description

First, the confidence interval of the study is stored in `prediction_error_val`. If the breakpoints provided as input are smaller than the confidence interval, this margin of error is added to either side of the breakpoints. The new coordinates are stored in `newInv_RBP1s_val`, `newInv_RBP1e_val`, `newInv_RBP2s_val` and `newInv_RBP2e_val`.

The information processing is prepared: the amount of lines returned by `merge_inv_cur` is stored into `num_rows_merged` and a new automatic inversion name and research ID are prepared. 

