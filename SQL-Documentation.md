| Procedure | Function | 
|-----------|----------|
| `add_BP`  | |
| `add_evolutionary_info`  | |
| `add_fosmid`  | |
| `add_fosmid_prediction`  | |
| `add_fosmid_validation`  | |
| ``  | |
| ``  | |
| ``  | |
| ``  | |
| ``  | |
| ``  | |



### Stored procedure

* [add_BP](#add_BP)
* [add_evolutionary_info](#add_evolutionary_info)
* [add_fosmid](#add_fosmid)
* [add_fosmid_prediction](#add_fosmid_prediction)
* [add_fosmid_validation](#add_fosmid_validation)
* [add_individual](#add_individual)
* [add_individual_genotipy](#add_individual_genotipy)
* [add_individual_genotype](#add_individual_genotype)
* [add_individual_prediction](#add_individual_prediction)
* [add_info](#add_info)
* [add_IR](#add_IR)
* [add_news](#add_news)
* [add_phenotipic_effect](#add_phenotipic_effect)
* [add_study](#add_study)
* [add_TE](#add_TE)
* [add_validation](#add_validation)
* [calltest](#calltest)
* [change_inversion_status](#change_inversion_status)
* [checking_prediction_in_rmsk](#checking_prediction_in_rmsk)
* [data_add_fosmid_validation](#data_add_fosmid_validation)
* [delete_news](#delete_news)
* [get_inv_gene_realtion](#get_inv_gene_realtion)
* [get_last_bp](#get_last_bp)
* [get_SD_in_BP](#get_SD_in_BP)
* [inv_iterator](#inv_iterator)
* [redo_gene_relation_allBPs](#redo_gene_relation_allBPs)
* [save_log](#save_log)
* [set_individual_inv_data](#set_individual_inv_data)
* [set_pred_check_modif](#set_pred_check_modif)
* [set_prediction_checking](#set_prediction_checking)
* [setup_korbel_validation](#setup_korbel_validation)
* [setup_prediction](#setup_prediction)
* [setup_pred_to_inv_merge](#setup_pred_to_inv_merge)
* [setup_validation](#setup_validation)
* [simpleproc](#simpleproc)
* [split_inv](#split_inv)
* [test](#test)
* [test_prdiction_boot](#test_prdiction_boot)
* [update_BP](#update_BP)
* [update_BP_newmerge](#update_BP_newmerge)
* [update_BP_public_info](#update_BP_public_info)
* [update_genomic_effect](#update_genomic_effect)
* [update_info](#update_info)
* [update_inv_range](#update_inv_range)
* [update_study](#update_study)

***


### add_BP
<a name="add_BP"></a>

**Input**
> **`Validation ID`** _int_, **`Inversion ID`** _int_, **`Chromosome`** _varchar_, **`Breakpoint 1 start`** _int_, **`Breakpoint 1 end`** _int_, **`Breakpoint 2 start`** _int_, **`Breakpoint 2 end`** _int_, **`Description`** _text_, **`User ID`** _int_

**Description**
>This procedure adds a new row to the table `breakpoints` with the validation information and checks if there are any predictions in the inversion that don't fit with the new coordinates. 

***

### add_evolutionary_info
<a name="add_evolutionary_info"></a>

**Input**
> **`Species ID`** _int_, **`Inversion ID`** _int_,**`Table to modify`** _varchar_,**`New information`** _varchar_, **`Method`** _varchar_,**`Data source`** _varchar_,**`User ID`** _int_

**Description**
> This procedure adds information to three possible tables: `inv_origin`, `inv_age` and `inversions_in_species`. 

***

### add_fosmid
<a name="add_fosmid"></a>

**Input**
> **`Fosmid name`** _varchar_, **`Accession number`** _varchar_, **`Type`** _varchar_, **`Method`** _varchar_, **`User ID`** _int_

**Description**
> Adds fosmid information to the `fosmids` table. 

***

### add_fosmid_prediction
<a name="add_fosmid_prediction"></a>

**Input**
> **`Fosmid ID`** _int_, **`Prediction ID`** _int_, **`Data source`** _varchar_, **`User ID`** _int_

**Description**
> ?

***
### add_fosmid_validation
<a name="add_fosmid_prediction"></a>

**Input**
> **`Validation ID`** _int_,**`Inversion ID`** _int_, **`Fosmid name`** _varchar_, **`Data source`** _varchar_,  **`Result`** _varchar_, **`Comment`** _text_, **`User ID`** _int_

**Description**
> ?

***

### add_individual
<a name="add_individual"></a>


**Input**
> **`Individual code`** _varchar_, **`Gender`** _varchar_, **`Population`** _varchar_, **`Region`** _varchar_, **`Family code`** _varchar_,  **`Panel`** _varchar_, **`Relationship within the family`** _varchar_, **`Genotype`** _varchar_, **`Allele level`** _int_, **`Other code`** _varchar_, **`User ID`** _int_

**Description**
> It is a procedure that adds new individuals or fills the gaps when new information is retrieved about an existing individual.

***
### add_individual_genotypy
<a name="add_individual_genotypy"></a>

**Description**
> Apparently, it has been replaced by  [add_individual_genotype](#add_individual_genotype), and this version is not used anymore. 

***
### add_individual_genotype
<a name="add_individual_genotype"></a>


**Input**
> **`Individual code`** _varchar_, **`Gender`** _varchar_, **`Population`** _varchar_, **`Region`** _varchar_, **`Family code`** _varchar_, **`Relationship within the family`** _varchar_, **`Genotype`** _varchar_, **`Allele comment`** _varchar_,  **`Allele level`** _int_,  **`Panel`** _varchar_, **`Other code`** _varchar_, **`Inversion ID`** _int_, **`Validation ID`** _int_, **`User ID`** _int_

**Description**
> It is a procedure that adds the individual information from genotyping assays associated to a validation.

***

### add_individual_prediction
<a name="add_individual_prediction"></a>


**Input**
> **`Individual code`** _varchar_, **`Gender`** _varchar_, **`Population`** _varchar_, **`Region`** _varchar_, **`Family code`** _varchar_, **`Relationship within the family`** _varchar_, **`Genotype`** _varchar_, **`Allele comment`** _varchar_,  **`Allele level`** _int_,  **`Panel`** _varchar_, **`Other code`** _varchar_, **`Inversion ID`** _int_, **`Prediction ID`** _int_, **`User ID`** _int_

**Description**
> It is a procedure that associates to a prediction the corresponding used individuals and their information. 

***

### add_info
<a name="add_info"></a>

**Input**
> **`Inversion name`** _varchar_, **`Chromosome`** _varchar_, **`Breakpoint 1 start`** _int_, **`Breakpoint 1 end`** _int_, **`Breakpoint 2 start`** _int_, **`Breakpoint 2 end`** _int_, **`Description`** _varchar_, **`Inversion status`** _varchar_, **`Inversion origin`** _varchar_, **`Comment`** _varchar_, **`Inversion type`** _varchar_, **`User ID`** _int_

**Description**
>  ?

***
### add_IR
<a name="add_IR"></a>

**Input**


> **`Inversion ID`** _varchar_, **`Inversion name`** _varchar_, **`Chromosome 1`** _text_, **`Starting position 1`** _int_, **`Ending position 1`** _int_, **`Size 1`** _int_, **`Chromosome 2`** _text_, **`Starting position 2`** _int_, **`Ending position 2`** _int_, **`Size 2`** _int_, **`Identity`** _float_, **`Orientation`** _text_

**Description**
>  ?

***
### add_news
<a name="add_news"></a>

**Input**
> **`News title`** _text_, **`News comment`** _text_

**Description**
>?


***
### add_phenotipic_effect
<a name="add_phenotipic_effect"></a>


**Input**
> **`Inversion ID`** _int_, **`Effect`** _text_, **`Data source`** _varchar_, **`User ID`** _int_

**Description**
> It is a procedure that adds the information of phenotypic consequence of the inversion.

***

### add_study
<a name="add_study"></a>


**Input**
> **`Study name`** _varchar_, **`PubMed ID`** _int_, **`Year`** _int_, **`Journal`** _varchar_, **`First author`** _varchar_,**`Prediction error`** _int_,**`Aim`** _varchar_, **`Method`** _varchar_, **`Description of the study`** _varchar_, **`User ID`** _int_

**Description**
> It is a procedure that adds a new study that predict or validates inversions. Part of the information is taken from the PubMed, and part is given by the user filling an 'Add study' form.

***
### add_TE
<a name="add_TE"></a>

**Input**
> **`Inversion ID`** _int_, **`Subtype`** _text_, > **`Chromosome 1`** _varchar_, **`Starting position 1`** _int_, **`Ending position 1`** _int_, **`Size 1`** _int_, **`Chromosome 2`** _text_, **`Starting position 2`** _int_, **`Ending position 2`** _int_, **`Size 2`** _int_, **`Identity`** _float_, **`Orientation`** _text_

**Description**
> ?

***
### add_validation 
<a name="add_validation"></a>


**Input**
>  **`Inversion Name`** _varchar_, **`Research name`** _varchar_, **`Validation outcome`** _varchar_, **`Valiadtion method`** _varchar_, **`PCR conditions`** _varchar_, **`Primer`** _varchar_, **`Validation comment`** _varchar_, **`Force value`** _varchar_,  **`User ID`** _int_


**Description**
> It is a procedure that adds the new ID of a new validation entry to an existing inversion. This process automatically updates the status of the inversion. 

***
### calltest
<a name="calltest"></a>

**Description**
> It is a test procedure

***

### change_inversion_status
<a name="change_inversion_status"></a>

**Input**

>  **`Inversion ID`** _int_, **`Inversion status`** _varchar_,   **`User ID`** _int_

** Description ** 
>?

***
### checking_prediction_in_rmsk
<a name = "checking_prediction_in_rmsk"></a>

**Input**

>  **`Prediction ID`** _int_, **`Research name`** _varchar_,   **`User ID`** _int_

**Description**
> Forces mandatory FALSE status and adds a 'prediction within repeats' comment for the desired prediction. 


***
### data_add_fosmid_validation
<a name = "data_add_fosmid_validation"></a>

**Input**

>   **`Fosmid ID`** _int_, **`Prediction ID`** _int_, **`Research name`** _varchar_, **`Result`** _varchar_, **`Comment`** _varchar_, **`Chromosome`** _varchar_,**`Breakpoint 1 start`** _int_, **`Breakpoint 1 end`** _int_, **`Breakpoint 2 start`** _int_, **`Breakpoint 2 end`** _int_, **`User ID`** _int_

**Description**
>?

***
### delete_news
<a name = "delete_news"></a>

**Input**

> **`News ID`** _float_

**Description**
>?

***
### get_inv_gene_realtion
<a name = "get_inv_gene_realtion"></a>

**Input**

> **`Breakpoint ID`** _varchar_

**Description**
>?

***
### get_last_bp
<a name = "get_last_bp"></a>

**Input**

> **`Inversion ID`** _int_, **`User ID`** _int_

**Description**
>?

***

### get_SD_in_BP
<a name = "get_SD_in_BP"></a>

**Input**

> **`Breakpoint ID`** _varchar_

**Description**
>?

***

### inv_iterator
<a name = "inv_iterator"></a>


**Description**
>?

***

### redo_gene_relation_allBPs
<a name = "redo_gene_relation_allBPs"></a>


**Description**
>?

***
### save_log
<a name = "save_log"></a>

**Input**

> **`User ID`** _int_ , **`Performed task`** _text_ , **`Previous value`** _text_ , **`New value`** _text_ 


**Description**
>?

***
### set_individual_inv_data
<a name = "set_individual_inv_data"></a>

**Input**

> **`Individual code`** _varchar_ , **`Individual ID`** _int_ , **`Genotype`** _varchar_ , **`Primer`** _varchar_ , **`BAC`** _varchar_ , **`User ID`** _int_


**Description**
>?

***

### set_prediction_checking
<a name = "set_prediction_checking"></a>

**Input**

> **`Prediction ID`** _int_ ,  **`Research name`** _varchar_, **`Checking value`** _varchar_ , **`Checking type`** _varchar_ ,  **`User ID`** _int_

**Description**
>?

***

### setup_korbel_validation
<a name = "setup_korbel_validation"></a>

**Input**

> **`Prediction ID`** _int_ , **`Individual code`** _varchar_ ,  **`Celera validation`** _int_,   **`FISH validation`** _int_,    **`PCR validation`** _int_, **`Mechanism`** _varchar_ , **`User ID`** _int_

**Description**
>?

***
### setup_prediction
<a name = "setup_prediction"></a>

**Input**

>**`Inversion ID`** _int_, **`Chromosome`** _varchar_ , **`Breakpoint 1 start`** _int_, **`Breakpoint 1 end`** _int_, **`Breakpoint 2 start`** _int_, **`Breakpoint 2 end`** _int_,  **`Research name`** _varchar_, **`User ID`** _int_



**Description**
>?

***
### setup_pred_to_inv_merge
<a name = "setup_pred_to_inv_merge"></a>

**Input**

> **`Chromosome`** _varchar_ , *`Breakpoint 1 start`** _int_, **`Breakpoint 1 end`** _int_, **`Breakpoint 2 start`** _int_, **`Breakpoint 2 end`** _int_,   **`Research name`** _varchar_, **`User ID`** _int_

**Description**
> It is a procedure that adds new predictions to the database, creating or updating inversions as needed. When not all the predictions agree with the current breakpoints, the inversion is marked as 'Complex'. 

***
### setup_validation
<a name = "setup_validation"></a>

**Input**

>  **`Inversion name`** _varchar_, **`Research name`** _varchar_,  **`Validation`** _varchar_, **`Validation method`** _varchar_, **`PCR conditions`** _varchar_,**`Primer`** _varchar_, **`Validation comment`** _varchar_, **`BAC `** _varchar_, **`BAC result`** _varchar_, **`User ID`** _int_

**Description**
>? 

***

### simpleproc
<a name = "simpleproc"></a>

**Input**

>  **`Out parameter`** _int_,

**Description**
>? 



***

### split_inv
<a name="split_inv"></a>

**Input**

> **`Current Inversion ID for splilting`** _int_, **`Prediction list for first new one inversion`** _varchar_, **`Prediction list for second new one inversion`** _varchar_, **`Validation list for first new one inversion`** _varchar_, **`Validation list for second new one inversion`** _varchar_, **`Status for first new one inversion`** _varchar_, **`Status for second new one inversion`** _varchar_, **`User ID`** _int_

**Description**
> It is a procedure that manages the information initially in a single inversion to split it in two new ones and redistribute the predictions, validations and all the associated data.

***
### split_inv
<a name="split_inv"></a>

**Input**

> **`Current Inversion ID for splilting`** _int_, **`Prediction list for new inversion 1`** _varchar_, **`Prediction list for new inversion 2`** _varchar_,   **`Validation list for new inversion 1`** _varchar_,  **`Validation list for new inversion 2`** _varchar_, **`Status for new inversion 1`** _varchar_, **`Status for new inversion 2`** _varchar_,  **`User ID`** _int_


**Description**
> It is a procedure that manages the information initially in a single inversion to split it in two new ones and redistribute the predictions, validations and all the associated data.

***
### test
<a name="test"></a>

**Input**

> **`Test value`** _int_



**Description**
> ?

***
### test_prdiction_boot
<a name="test_prdiction_boot"></a>

**Input**

> **`Inversion ID`** _int_,  **`Chromosome`** _varchar_ , **`Breakpoint 1 start`** _int_, **`Breakpoint 1 end`** _int_, **`Breakpoint 2 start`** _int_, **`Breakpoint 2 end`** _int_,   **`Research name`** _varchar_, **`User ID`** _int_
**Description**
> ?

***
### update_BP
<a name="update_BP"></a>

**Input**
>**`Inversion ID`** _int_,   **`Description`** _varchar_ ,  **`User ID`** _int_
 
**Description**
>This procedure adds a new row to the table `breakpoints` with the predictions information and checks if there are any predictions in the inversion that don't fit with the new coordinates. 

***
### update_BP_newmerge
<a name="update_BP_newmerge"></a>

**Input**
>**`Inversion ID`** _int_,   **`Description`** _varchar_ ,  **`User ID`** _int_
 
**Description**
> ?

***
### update_BP_public_info
<a name="update_BP_public_info"></a>

**Input**
> **`Test value`** _int_

**Description**
> ?

***
### update_genomic_effect
<a name="update_genomic_effect"></a>

**Input**
>**`Gene ID`** _int_, **`Inversion ID`** _int_, **`Functional effect`** _text_,*`Functional consequence`** _varchar_, **`Research name`** _varchar_, **`User ID`** _int_

**Description**
> ?
> 
***
### update_info
<a name="update_info"></a>

**Input**
>**`Key`** _varchar_, **`Entry`** _varchar_, **`Information`** _text_,  **`User ID`** _int_

**Description**
> ?
> 
***
### update_inv_range
<a name="update_inv_range"></a>

**Description**
> ?

***
### update_study
<a name="update_study"></a>

**Input**
>**`Study name`** _varchar_,  **`Aim`** _varchar_, **`Method`** _varchar_, **`User ID`** _int_


**Description**
> ?

***





