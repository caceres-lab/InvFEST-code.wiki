It is a procedure that adds manual curations to the database. 

### Required input 

*  `validation_id_val` - `INT`: the ID for the validation corresponding to the manual curation. 
* `inversion_id_val` - `INT`: the ID for the inversion corresponding to the manual curation. 
* `chr_val` - `VARCHAR(255)`: chromosome for the manual curation. 
* `bp1s_val`, `bp1e_val`, `bp2s_val`, `bp2e_val` - `INT`: manual curation's coordinates. 
* `description_val` - `TEXT`: description for the breakpoint created. 
* `user_id_val` - `INT`: the ID for the user that called the procedure.

### Description

The manual curation is added to the breakponits table and the change is correctly reported. It calls for `get_inv_gene_realtion` and `get_SD_in_BP`, and if the manual curation came from a validation this is also modified and reported. Finally, the procedure `update_BP` will update the inversion range and the accuracy of the predictions accordingly. 

