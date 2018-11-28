Adds a new inversion prediction to the database. It is executed when new inversion prediction values (_Single prediction_ subsection) or a predictions file (_Multiple predictions_ subsection) are added by the _Add inversion prediction_ section in the  ([_Search_](http://invfestdb.uab.cat/search.php) menu from the website. After adding the new inversion predictions to the database, it executes automatically `php/run_breakseq.sh` for the inversion's BreakSeq annotation and retrieves the modified or added inversions.

### Included files

*  [`php/select_index.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_index.php): sends multiple queries to the database to select/store specific data into variables which are retrieved in other PHP pages.
*  [`php/php_global_variables.php`](https://github.com/caceres-lab/InvFEST-code/wiki/php_global_variables.php): it defines the correct formatting for some inversions attributes (i.e. makes the _Status_ red when is False and green when is Validated.
*  [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page): contains predefined structure HTML sections and PHP variables to build the _Search inversions_, _Add inversion prediction_, and _Add inversion validation_ sections of the _Search inversions_ menu in the web page. 
* `php/echo_menu.php` : it is included after closing the header around line 92, to add the menus of the page.
* `php/db_conexion.php`:  it controls to which database is connected the web page depending on whether the user is logged or not, and if it is an admin user or a lab user. To do so, it uses the variable `$_SESSION[]`.
* `php/footer.php`: it is included at the end of the code to print the footer of the page. 



### Description

First, if a table with information about individuals has been provided, it is stored in an array. Then, it opens the input file or makes a temporary file with the data from the form in the _Single prediction_ subsection. 

The header and the menus are included, the _Search inversions_ section is printed (it is contained in `$search_inv`,  which comes from [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page.php) ) and then a table header for the output is established. 

For each line in the input (the user file or the temporary file created from the form), all the information is stored in individual variables and many conditions are checked to be accomplished, in order to ensure that the input is correct and that no mistakes are included into the database. If all the conditions are met, it connects to the database by executing  `php/db_conexion.php`.  

The step that effectively includes the new prediction into the database is the call for the `setup_pred_to_inv_merge` procedure, using as input the variables created and tested previously. Then, other elements are included into the newly added or modified inversion such as the "between breakpoints" information to the `INVFEST-DB.breakpoints` table and the "prediction name" information to the `INVFEST-DB.predictions` table. 

If there is information about the individuals in the study (a.k.a. if the `$individuals_array` variable has information inside) it is parsed, associated to the inversion ID and included into the `INVFEST-DB.individuals_detection` table with the procedure `add_individual_prediction`. Any warning from the procedure is stored to be displayed later. 

Once all the predictions are included into the database, the information that is actually displayed as output in the web page is gathered with a query, processed and finally printed. 

The program creates a `.gff` file with the new breakpoints which is used by  `php/run_breakseq.sh` when it is executed to create inversion's BreakSeq annotation. Finally the footer is included. 



