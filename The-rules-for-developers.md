## Wiki style rules

1. Connect the different Wiki pages as much as possible. Example: "Here a link is provided to the [`index.php`](https://github.com/caceres-lab/InvFEST-code/wiki/index.php) corresponding page, which can be also accessed from the [list of PHP files](https://github.com/caceres-lab/InvFEST-code/wiki/php-documentation)". 
1. Spare no efforts in including and maintaining updated as much tables of contents as possible, with their corresponding links. Take especial care of the [custom sidebar and main page](https://github.com/caceres-lab/InvFEST-code/wiki/_Sidebar).
1. Files and folders must be provided with the complete path starting from the `invdb` main folder.  Example: `invdb/php/examplefile.php`. Tables and columns from the database must also be specified with the complete path, starting from the schema. Example: `INVFEST-DB.inversions.id`.
1. The paths to files, folders, tables and columns mentioned in rulw 3 must be formatted as in-line code, as well as the names of elements in the code, like variables. Example: `$echo_frequency`. 
1. Menus, pages, sections etc. in the InvFEST web page must be written in italics and capitalized when mentioned, and it is always a good idea to provide the corresponding link, if possible. Example: "In the [_Main page_](http://invfestdb.uab.cat/index.php) of InvFEST there is a _News_ section and a _How to cite_ section".
1. When some code is included, it must be shown in a block; in-line code format is reserved to those elements specified in rule 4. Example: 

```
# This code is to list all the files in invdb from the command line
ls invdb/
```


## Rules for PHP developers

See the [rules for developers](https://github.com/caceres-lab/InvFEST-code/wiki/rules-for-developers)

## Rules for DB developers

See the [rules for DB developers](https://github.com/caceres-lab/InvFEST-code/wiki/rules-for-db-developers)