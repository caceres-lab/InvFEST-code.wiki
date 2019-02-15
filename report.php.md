It generates the _Report_ page for the InvFEST inversions, which is the central part of the web page. In general, the inversion-specific information in this page comes from the mysql query at the start of the  [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php) file that is stored in the array `$r[]`. 




> **Pro tip:** to directly access an inversion report, you can modify the link (http://invfestdb.uab.cat/report.php?q=), adding the ID for your inversion of interest at the end. You can check all the IDs in the `INVFEST-DB.inversions.id` column in the database.

### Included files 

This file takes information from:

*  [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php): depending on the section, from this file comes part or all of the information that is finally printed, which is usually contained in variables following the structure `$echo_` + something similar to the name of the section (e.g. `$echo_predictions`, `$echo_validations`). Another important variable that comes from this file is `$r[]`.
*  [`php/php_global_variables.php`](https://github.com/caceres-lab/InvFEST-code/wiki/php_global_variables.php): it defines the correct formatting for some inversions attributes (i.e. makes the _Status_ red when is False and green when is Validated.
* `php/db_conexion.php`:  it controls to which database is connected the web page depending on whether the user is logged or not, and if it is an admin user or a lab user. To do so, it uses the variable `$_SESSION[]`. 
* `php/echo_menu.php` it is included after defining the needed functions, around line 1489, to add the menus of the page. 
* `php/footer.php`: it is included at the end of the code to print the footer of the page. 

###  Description

The page is subdivided in sections, so it is the file. All the forms to add information are hidden for not logged users, as well as the _Advanced inversion edition_ section. 


> **Pro tip:** when working in this file, remember that each section has a commented title that you can search to quickly find what you want to edit, e.g. <!------ GENERAL INFORMATION ------>,  <!------- BREAKPOINTS ------->, etc.

- _General information_: contains general information about the inversion, like the name, status, size etc. The displayed information is contained in the array `$r[]`, that comes from  [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php).  
- _Region map_: it is a static image redirecting to an UCSC custom session in the public version, although you can find in the development version the first attempts to replace it by a Jbrowse  genome browser. 
- _Predictions_: information about the publications in which the inversion of interest has been predicted, the printed information is actually contained in the variable `$echo_predictions`, which is generated in  [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php).
- _Validation and genotyping_: information about the publications in which the inversion of interest has been validated. The printed information is actually contained in the variable `$echo_validations`, which is generated in  [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php). It also contains all the code for the form called `new_validation` that is processed by the file `php/add_validation.php`. 
- _Frequency_: it has two parts, a world map and a table with the inversion frequencies in different populations. The world map is contained in the variable `$Newgraphs` and the frequency table in the variable `$echo_frequency`, which is generated in  [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php).
- _Breakpoints_: it contains information about the inversion breakpoints, which is obtained from the array `$r[]`, that comes from  [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php).  It also contains the form to add information to this section, which is processed by [`php/insert_bp_features.php`](https://github.com/caceres-lab/InvFEST-code/wiki/insert_bp_features.php).
- _Evolutionary history_: it contains information about the evolutionary history of the inversion, which is obtained from the array `$r[]`, that comes from  [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php).  It also contains the form `new_evol_info` to add information to this section, which is processed by `php/add_evol_info.php`.
- _Functional effects_: it contains information about the inversion functional effects, which is contained in the variables `$echo_functional_effect` and `$echo_phenotypical_effect`, that come from  [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php). 
- _Report history_: it gives a history of the changes made in the breakpoints. The information is contained in the variables `$history` and `$bp_history` that come from  [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php).
- _Advanced inversion edition_: it only appears for logged users. Contains the forms to make inversion merges and splits, which are processed by the files `php/add_merge_inversions.php` and `add_split_inversions`, respectively. 



