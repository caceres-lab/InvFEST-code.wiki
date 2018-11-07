Sends multiple SQL queries to the database to select/store specific data into variables which are retrieved in other php pages.

### Included files

* `php/db_conexion.php`: it controls to which database is connected the web page depending on whether the user is logged or not, and if it is an admin user or a lab user. To do so, it uses the variable `$_SESSION[]`.
*  [`php/php_global_variables.php`](https://github.com/caceres-lab/InvFEST-code/wiki/php_global_variables.php): it defines the correct formatting for some inversions attributes (i.e. makes the _Status_ red when is False and green when is Validated.

### Description

Basically, for multiple SQL queries that are needed in different places of the web page, there is a sequence of query variable, query execution, and result fetching loop in which the required variables are filled. 