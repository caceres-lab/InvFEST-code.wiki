Retrieves the InvFEST inversions that match with an input file that comes from  [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page.php).  When the query is done, the ([_Search_](http://invfestdb.uab.cat/search.php)  page is reloaded and the matches are listed in a downloadable table. 

### Included files

*  [`php/select_index.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_index.php): sends multiple queries to the database to select/store specific data into variables which are retrieved in other PHP pages.
*  [`php/php_global_variables.php`](https://github.com/caceres-lab/InvFEST-code/wiki/php_global_variables.php): it defines the correct formatting for some inversions attributes (i.e. makes the _Status_ red when is False and green when is Validated.
*  [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page): contains predefined structure HTML sections and PHP variables to build the _Search inversions_, _Add inversion prediction_, and _Add inversion validation_ sections of the _Search inversions_ menu in the web page. 
* `php/db_conexion.php`:  it controls to which database is connected the web page depending on whether the user is logged or not, and if it is an admin user or a lab user. To do so, it uses the variable `$_SESSION[]`. 
* `php/echo_menu.php` : it is included after closing the header around line 48, to add the menus of the page.
* `php/footer.php`: it is included at the end of the code to print the footer of the page. 


### Description

First of all there is a checkpoint to confirm that there is a file to make the query. Then each line in the file is checked to confirm that it has the correct format, a query to the database is made taking into account the type of search specified in the form, and the results are stored both in the array `$array_results` and in the file specified in the variable `$output`.

The header and the menus are included, the _Search inversions_ section is printed (it is contained in `$search_inv`,  which comes from [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page.php) ) and then a table header for the output is established. 	The table is filled with each line in the array  `$array_results`. In addition, before the table any warnings stored in `$echoarray` are printed too. Finally the footer is included. 
