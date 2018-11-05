
In the database, the information is usually summarized in codes or tags that cannot be shown in the web page as they are, because they are not comprehensive enough. The file `php/php_global_variables.php` was created to convert those tags into a readable information, and to add a color code as well, except in the case of `$array_status_no_format`. In the table below, each array has been associated to the database column that is formatted this way. 


| **Array name** | **Database column**|
|:---------------|-----------|
| `$array_status` |`INVFEST-DB.inversions.status` |
| `$array_status_no_format`|`INVFEST-DB.inversions.status` | 
| `$array_effects`|`INVFEST-DB.genomic_effect.gene_relation`|
| `$array_definitionmethod`|  `INVFEST-DB.breakpoints.definition_method`|