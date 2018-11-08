Retrieves the InvFEST matched inversions from the [`search.php`](https://github.com/caceres-lab/InvFEST-code/wiki/search.php) query.

### Included files

This file takes information from:

* [`php/select_index.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_index.php): sends multiple SQL queries to the database to select/store specific data into variables which are retrieved in other PHP pages.
* [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page.php): contains predefined structure HTML sections and PHP variables to build the _Search inversions_, _Add inversion prediction_, and _Add inversion validation_ sections of the _Search inversions_ menu in the web page. 
*  [`php/php_global_variables.php`](https://github.com/caceres-lab/InvFEST-code/wiki/php_global_variables.php): it defines the correct formatting for some inversions attributes (i.e. makes the _Status_ red when is False and green when is Validated.
* `php/db_conexion.php`:  it controls to which database is connected the web page depending on whether the user is logged or not, and if it is an admin user or a lab user. To do so, it uses the variable `$_SESSION[]`. 
* `php/echo_menu.php`: prints the header banner from InvFEST.
* `php/footer.php`: it is included at the end of the code to print the footer of the page. 

### Description

The program uses the query made in the search bar from the [_Search inversions_](http://invfestdb.uab.cat/search.php) menu, with all the filters, to fill a  MySQL query template. The result of that query is then printed as an output. The MySQL query template that is the following one (you can find it around line 480):

```
$sql=" SELECT DISTINCT $select FROM $from_string";
if (count($where)>0) {
  $sql .= " WHERE $where_string";
}
$sql.= $order;
$sql .= ";";
```
This code above can be used as a summary of the information that we need to obtain the desired output:

* `$select`: does not change with the query because the output table will have always the same columns. You can find it around line 462. 
` *$order`: does not change with the query because the output table will have always the rows sorted the same way. You can find it around line 477. 
* `$from_string`: which tables will be used. There are some default ones, but additional ones may be necessary depending on the user's filters. It is the variable `$from`  converted into a string suitable to include it into the mySQL query. 
* `$where`: it is an array that contains all the conditions established by the user, and some default ones.
* `$where_string`: it is the variable `$where` converted into a string suitable to include it into the mySQL query. 

So at the end, most of the code is limited to build the `$where` variable and complement the `$from` variable if necessary. 

After importing variables and defining some empty arrays, the default `$from` and `$where` arrays are defined around line 124. The default `$from` has only the tables `inversions` and `breakpoints` (the schema will depend on the user; it is given by `php/db_conexion.php`). The default `$where` connects the tables in `$from` and gives priority to the latest and most curated inversion breakpoint, which are the basics to give the correct information about any of the inversions that will be shown in the output. 

Then, the search field is parsed and the coordinate search converted to the human genome assembly used in the database, if necessary. The coordinates, genes or inversion IDs in the user search are incorporated to the `$where` array in the form of a suitable query to add to the template. Around line 235 a loop starts to apply the additional filters in the search. Each filter is identified and incorporated to a specific array for the filter type. Then, each array that is not empty is converted into a string that contributes to the `$where` array. Sometimes, the `$from` variable has some elements incorporated too.  

> **Pro tip:** Remember after adding new filters in [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page.php) to edit the code between line 235 and 480 to take them into account; you should add a new condition in the loop that fills a specific array for the new filter and a code block after the loop to complete `$where` and  `$from` if the mentioned array is not empty. We recommend you to find a filter that works similarly to the new ones and copy the structure that they follow. 

`$from` and `where` are imploded into strings that are stored in `$from_string` and `$where_string`, respectively. `$select` and `$order` are defined too, and finally the query is made  and the page is printed again. After closing the header banner from InvFEST, it prints `$search_inv` (corresponding to the _Search inversions_ section), a table with the search results and the footer.
