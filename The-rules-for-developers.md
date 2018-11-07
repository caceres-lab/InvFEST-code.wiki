## Wiki edition rules

This Wiki was created to have well documented all the files that are necessary to make InvFEST work correctly. It is aimed to be especially useful to new members of the team, but it is also a great tool to those already familiarized with InvFEST, as it is not always easy to remember everything. 

### Information to include

Anything considered useful for the Wiki objectives may be included. In the case you are not sure about what kind of information is interesting, there is a list below with the sections that can be found in the different pages: 

**PHP documentation**

| Section | Content | Example |
| -------|--------------|---|
| Included files |  It lists the files that are called with the function `include()` in the PHP of interest and summarizes its role. In general, the summary is the same that you can find in the [PHP files list](https://github.com/caceres-lab/InvFEST-code/wiki/PHP-Documentation), sometimes with additional specifications. It is useful to know where the used information came from. |  [`report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/report.php) |
| Description | Summary of the tasks performed by the program, usually in order of appearance. | [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page.php) |
| History | Major changes in the file. When a big problem is found, it may be summarized here with the solution. This will allow us to know which parts of the code are delicate or to solve similar problems in other programs. |[`php/insert_bp_features.php`](https://github.com/caceres-lab/InvFEST-code/wiki/insert_bp_features.php) | 
| Pro tip | This is a special kind of section formatted  as a blockquote that can be incorporated anywhere in the Wiki page. There, users are supposaed to share those tips and tricks that they use when editing that file and make their lives easier. |   [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php) |

### Format rules

People editing the Wiki must follow some rules in order to maintain it homogeneous:

1. Connect the different Wiki pages as much as possible. Example: "Here a link is provided to the [`index.php`](https://github.com/caceres-lab/InvFEST-code/wiki/index.php) corresponding page, which can be also accessed from the [list of PHP files](https://github.com/caceres-lab/InvFEST-code/wiki/php-documentation)". 
1. Spare no efforts in including and maintaining updated as much tables of contents as possible, with their corresponding links. Take especial care of the [custom sidebar and main page](https://github.com/caceres-lab/InvFEST-code/wiki/_Sidebar).
1. Files and folders must be provided with the complete path starting from the `invdb` main folder.  Example: `invdb/php/examplefile.php`. Tables and columns from the database must also be specified with the complete path, starting from the schema. Example: `INVFEST-DB.inversions.id`.
1. The paths to files, folders, tables and columns mentioned in rule 3 must be formatted as in-line code, as well as the names of elements in the code, like variables and functions. Example: `$echo_frequency`. 
1. Menus, pages, sections etc. in the InvFEST web page must be written in italics and capitalized when mentioned, and it is always a good idea to provide the corresponding link, if possible. Example: "In the [_Main page_](http://invfestdb.uab.cat/index.php) of InvFEST there is a _News_ section and a _How to cite_ section".
1. When some code is included, it must be shown in a block; in-line code format is reserved to those elements specified in rule 4. Please, comment thoroughly all the code, indent it using two spaces and keep it uncluttered. Example: 

```
# This code is to list all the files in invdb from the command line

  ls invdb/
```



## Rules for PHP developers

See the [rules for developers](https://github.com/caceres-lab/InvFEST-code/wiki/rules-for-developers)

## Rules for DB developers

See the [rules for DB developers](https://github.com/caceres-lab/InvFEST-code/wiki/rules-for-db-developers)