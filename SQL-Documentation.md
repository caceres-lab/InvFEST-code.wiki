### Stored procedure

* [add_validation](#add_validation)
* [add_study](#add_study)

***

#### add_validation 
<a name="add_validation"></a>

**Input**
>  **`inversion ID`** _int_, **`research name`** _varchar_, **`validation outcome`** _varchar_, **`valiadtion method`** _varchar_, **`PCR conditions`** _varchar_, **`primer`** _varchar_, **`validation comment`** _varchar_, **`user ID`** _int_

**Output**
>  **`validation ID`** _int_

**Description**
> It is a funtion that adds and retur the new ID of a new validation entry to an existing inversion. This process automatically updates the status of the inversion. 

***

#### add_study
<a name="add_study"></a>

**Input**
> **`study name`** _varchar_, **`PubMed ID`** _int_, **`year`** _int_, **`journal`** _varchar_, **`author`** _varchar_, **`pred_error_val`** _int_, **`aim`** _varchar_, **`method`** _varchar_, **`description`** _varchar_, **`user ID`** _int_

**Description**
> It is a procedure that adds a new study that predict or validates inversions. The information is taken from the PubMed.