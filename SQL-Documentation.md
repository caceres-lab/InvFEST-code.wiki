### Stored procedure

* [add_validation](#add_validation)
* [add_study](#add_study)
* [add_individual_genotype](#add_individual_genotype)
* [add_phenotipic_effect](#add_phenotipic_effect)
* [inv_frequency](#inv_frequency)

***

#### add_validation 
<a name="add_validation"></a>

**Input**
>  **`Inversion ID`** _int_, **`Research name`** _varchar_, **`Validation outcome`** _varchar_, **`Valiadtion method`** _varchar_, **`PCR conditions`** _varchar_, **`Primer`** _varchar_, **`Validation comment`** _varchar_, **`User ID`** _int_

**Output**
>  **`validation ID`** _int_

**Description**
> It is a funtion that adds and return the new ID of a new validation entry to an existing inversion. This process automatically updates the status of the inversion. 

***

#### add_study
<a name="add_study"></a>

**Input**
> **`Study name`** _varchar_, **`PubMed ID`** _int_, **`Year`** _int_, **`Journal`** _varchar_, **`First author`** _varchar_, **`Method`** _varchar_, **`Description of the study`** _varchar_, **`User ID`** _int_

**Description**
> It is a procedure that adds a new study that predict or validates inversions. The information is taken from the PubMed.

***

#### add_individual_genotype
<a name="add_individual_genotype"></a>

**Input**
> **`Individual code`** _varchar_, **`Gender`** _varchar_, **`Population`** _varchar_, **`Region`** _varchar_, **`Family code`** _varchar_, **`Relationship within the family`** _varchar_, **`Genotype`** _varchar_, **`Allele comment`** _varchar_, **`Panel`** _varchar_, **`Inversion ID`** _int_, **`Validation ID`** _int_, **`User ID`** _int_

**Description**
> It is a procedure that adds the individual information from genotyping assays associated to a validation.

***

#### add_phenotipic_effect
<a name="add_phenotipic_effect"></a>

**Input**
> **`Inversion ID`** _int_, **`Effect`** _text_, **`Data source`** _varchar_, **`User ID`** _int_

**Description**
> It is a procedure that adds the information of phenotypic consequence of the inversion.

***

#### inv_frequency
<a name="inv_frequency"></a>

**Input**
> **`Inversion ID`** _int_, **`Population`** _varchar_, **`Region`** _varchar_, **`Study`** _varchar_

**Output**
>  **`value of population frequency`** _varchar_

**Description**
> It is a funtion that computes and return the frequency of population of a inversion. The calculation can be done globally or filtering by population, region and even for a specific genotyping study. The result is a concatenated string with the values of total alleles; inverted alleles; inversion frequency; and the statistic values of the HW equilibrium.

***