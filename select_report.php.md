Queries and retrieves the data for the specified inversion that is required for the [`report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/report.php) to create the corresponding _Report_ page. 

### Included files

This file takes information from:

*  [`php/php_global_variables.php`](https://github.com/caceres-lab/InvFEST-code/wiki/php_global_variables.php): it defines the correct formatting for some inversions attributes (i.e. makes the _Status_ red when is False and green when is Validated.
* `php/db_conexion.php`:  it controls to which database is connected the web page depending on whether the user is logged or not, and if it is an admin user or a lab user. To do so, it uses the variable `$_SESSION[]`. 


### Description

First of all, it receives as an input any of the inversion IDs that are in `INVFEST-DB.inversions.id` and stores it in the variable `$id`. After that, multiple queries are made to the database to obtain the general information from the inversion necessary to fill the inversion _Report_. In addition, it is usual to find an additional SQL query accompanying the generation of a new print variable. In general, these variables are created in the same order as they appear in the inversion _Report_ page. 

> **Pro tip:** Remember that in general those variables that will be finally used by  [`report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/report.php) to print the information follow the structure `$echo_` + something similar to the name of the section (e.g. `$echo_predictions`, `$echo_validations`). You can search them to quickly find what you want to edit.


