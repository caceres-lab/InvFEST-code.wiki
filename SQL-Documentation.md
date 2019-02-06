| Procedure | Function | 
|-----------|----------|
| [`add_BP`](https://github.com/caceres-lab/InvFEST-code/wiki/add_BP)  | Adds a new manual curation to the `breakpoints` table. |
| `add_evolutionary_info`  | Adds information to three possible tables: `inv_origin`, `inv_age` and `inversions_in_species` |
| `add_fosmid`  | Adds fosmid information to the `fosmids` table.  |
| `add_fosmid_prediction`  | |
| `add_fosmid_validation`  | |
| `add_individual`  |  Adds new individuals or fills the gaps when new information is retrieved about an existing individual.|
| `add_individual_genotipy`  | Apparently, it has been replaced by `add_individual_genotype`, and this version is not used anymore. |
| `add_individual_genotype`  | Adds the individual information from genotyping assays associated to a validation. |
| `add_individual_prediction`  | Associates to a prediction the corresponding used individuals and their information.  |
| `add_info`  | |
| `add_IR`  | |
| `add_news`  | Adds news to the _News_ section in the [_Main page_](http://invfestdb.uab.cat/index.php) of InvFEST. |
| `add_phenotipic_effect`  | Adds the information of phenotypic consequence of the inversion.|
| [`add_prediction`](https://github.com/caceres-lab/InvFEST-code/wiki/add_prediction) | Adds new predictions to the database, creating or updating inversions as needed. When not all the predictions agree with the current breakpoints, the inversion is marked as 'Complex'|
| `add_study`  | Adds a new study that predicts or validates inversions. Part of the information is taken from PubMed, and part is given by the user filling an 'Add study' form in the [_Search page_](http://invfestdb.uab.cat/search.php) of InvFEST. |
| `add_TE`  | |
| `calltest`  | It is a test procedure. |
| `change_inversion_status`  | |
| `checking_prediction_in_rmsk`  | Forces mandatory FALSE status and adds a 'prediction within repeats' comment for the desired prediction. |
| `data_add_fosmid_validation`  | |
| `delete_news`  | Deletes news from the _News_ section in the [_Main page_](http://invfestdb.uab.cat/index.php) of InvFEST. |
| `delete_validation`  | |
| `get_inv_gene_realtion`  | |
| `get_last_bp`  | Gives as an output a temporary table with the last breakpoint for all the inversions in the database. A target assembly has to be specified. |
| `get_SD_in_BP`  | |
| `inv_iterator`  | |
| [`merge_inversions`](https://github.com/caceres-lab/InvFEST-code/wiki/merge_inversions)  |  It merges two or more inversions together. There is an option to keep one of the inversions' names. |
| `redo_gene_realtion_allBPs`  | |
| [`revise_complexity`](https://github.com/caceres-lab/InvFEST-code/wiki/revise_complexity)  | It updates the complexity tag on the selected inversions.|
| `save_log`  | It is to save a history of the changes in the database, especially those related to the tables `inversions`, `validation`, `predictions` and `breakpoints`.|
| `set_individual_inv_data`  | |
| `set_pred_check_modif`  | |
| `set_prediction_checking`  | |
| `setup_korbel_validation`  | |
| `setup_prediction`  | |
| `setup_validation` ||
| `simpleproc`  | |
| [`split_inv`](https://github.com/caceres-lab/InvFEST-code/wiki/split_inv)  | Manages the information initially in a single inversion to split it in two new ones and redistribute the predictions, validations and all the associated data. |
| `test`  | |
| `test_prediction_boot`  | |
| [`update_BP`](https://github.com/caceres-lab/InvFEST-code/wiki/update_BP)  | Updates all the information related to the inversion breakpoints, and adds all the breakpoints calculated with the 'default informatic definition'. It is necessary after procedures like merges, splits, predictions, the incorporation of a new manual curation and the update of the genome assembly. |
| `update_BP_newmerge`  | |
| `update_BP_public_info`  | |
| `update_genomic_effect`  | |
| `update_info`  | |
| `update_inv_range`  | |
| `update_study`  | |
| [`update_validation`](https://github.com/caceres-lab/InvFEST-code/wiki/update_validation)  |This procedure serves both for adding or editing the basic information of validations. |





