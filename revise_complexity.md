It updates the complexity tag on the inversions.

### Required input
* `inversion_id_val` - `VARCHAR(255)`: A list of inversions to revise its complexity. When it is null, all the database will be revised. ex. "1,2,3,4,5". 
* `user_id_val` - `VARCHAR(255)`: The user ID. 

### Cursors
* `predi_cur_new`: select the coordinates to compare the predictions with themselves (from the new inversion). Excludes those filtered for any reason.
* `invs`: it selects the id of all the inversions when there are not inversion IDs specified. 
* `invs_id`: it replaces `invs` when there is a list of IDs specified.
* `predictions_merged_cur`: find all the predictions in the new inversion overlapping with the query prediction, unless they are filtered for any reason. 

### Description

First, the cursor `invs` or `invs_id` is opened according to the input. Then, it will loop through the list of IDs, fetch the corresponding predictions and count how many of them mach with all of the other ones. Depending on the result, the complexity tag will be updated unless the stored value is already correct. 



