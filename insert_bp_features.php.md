This file is to incorporate Inverted Repeats (IRs) and Transposable elements (TEs) to the _Sequence features_ row in the table from the _Breakpoints_ section in the _Inversion Report_. 

### Included files

* `php/db_conexion.php`: it controls to which database is connected the web page depending on whether the user is logged or not, and if it is an admin user or a lab user. To do so, it uses the variable `$_SESSION[]`. 

### Description

After importing the information from the form found in [`report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/report.php), it checks that the information is correct and then adds the TE information to `INVFEST-DB.TE_in_BP` or the IR information to `INVFEST-DB.IR_in_BP`.  

### History

* **November 6th, 2018:** We were experiencing errors trying to use the form to add IRs and TEs information to the inversions. Finally, we found that it was because the user was not being correctly identified by `php/db_conexion.php`, so the program was trying to use `INVFEST-DB-PUBLIC` instead of `INVFEST-DB`. The problem was solved by adding `session_start()` in line 3 and placing the function to include the file `php/db_conexion.php` in line 55. In addition, we noted that the MySQL procedures `INVFEST-DB.add_TE` and `INVFEST-DB.add_IR` consisted in an unique query to insert the information into the tables `INVFEST-DB.TE_in_BP` and `INVFEST-DB.IR_in_BP` respectively, so instead of calling them we made `php/insert_bp_features.php` to insert the information itself. 

