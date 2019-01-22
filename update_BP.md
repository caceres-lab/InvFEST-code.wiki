This procedure updates all the information related to the inversion breakpoints, and adds all the breakpoints calculated with the 'default informatic definition'. It  is necessary after procedures like merges, splits, predictions, the incorporation of a new manual curation and the update of the genome assembly. 

### Required input 

* `inversion_id_val` - `INT`:  the ID of the inversion to update.  
* `description_val` - `VARCHAR(255)`: a description for the default breakpoint that will be added. 
* `origin` - `VARCHAR(255)`: which procedure called `update_BP`. It is important because each procedure has a different logic to follow. The options are 'MERGE', 'SPLIT', 'PREDICTION', 'VALIDATION' or 'TRANSLATE'. 
* `user_id_val` - `INT`: the ID for the user that called the procedure. 


### Cursors

* `inversion_cur`: it fetches all predictions unless there has been a change in assembly and are now unlifted, or they were filtered for any reason. 

### Description

First of all, the procedure requires the user to specify the origin of the update. The accepted origins are 'MERGE', 'SPLIT', 'PREDICTION', 'VALIDATION' or 'TRANSLATE'. 

Then, first of all it will obtain the current breakpoint coordinates and their corresponding ID if it is from a manual curation. When the update is required for a merge or a split, it will calculate the maximum possible region. 

> **Hint:** If some breakpoints were specified in the the merge or split form, that is a manual curation that will be added with the `add_BP` procedure, which will execute the `update_BP` procedure with the origin specified as 'VALIDATION'

If the update was required after a prediction, validation  or from an assembly update, first it searches for the coordinates and breakpoint ID of the last manual curation. Since it needs to know the assembly to run the manual curation, it is queried from `Information_Schema.Columns`. **This query will need to be changed from schema to schema**.  When no manual curation breakpoints are found, the predictions from `inversion_cur` are compared to find the minimum common region. In the cases that this is not possible, the breakpoints will be calculated as in the merges and splits: the maximum region. 

> Note that the query for 'MERGE', 'SPLIT' and this last case of no overlap is the same, so when one of the sections is edited the others should change accordingly. 

If no breakpoint ID has been obtained this means that other than a manual curation was applied and that the custom breakpoint must be added. Some filters to avoid repeating breakpoints would be useful, but we assume that this procedure won't be called unnecessarily. 

If the new calculation makes the inversion range change, it is applied and reported. Finally, all the predictions inside that inversion are revised to overlap with the current breakpoints. This is especially important when a manual curation is applied. 





 