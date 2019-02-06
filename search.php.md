It generates the [_Search_](http://invfestdb.uab.cat/search.php) menu from the website, from which queries can be made that will be sent to `search_invdb2.php`. However, almost all the information is imported from other files, the only element in the [_Search_](http://invfestdb.uab.cat/search.php) page that is contained in [`search.php`](https://github.com/caceres-lab/InvFEST-code/wiki/search.php) is the guidance about the accepted queries in the search bar. 

### Included files

*  [`php/select_index.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_index.php): sends multiple queries to the database to select/store specific data into variables which are retrieved in other PHP pages.
*  [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php): this file will receive the obtained inversion id from the query and process it to fill the corresponding _Report_ page. **WHY IS THIS HERE?**
*  [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page.php): contains predefined structure HTML sections and PHP variables to build the _Search inversions_, _Add inversion prediction_, and _Add inversion validation_ sections of the _Search inversions_ menu in the web page. 
* `php/echo_menu.php` : it is included after closing the header around line 48, to add the menus of the page.
* `php/footer.php`: it is included at the end of the code to print the footer of the page. 

### Description

Basically, after closing the header banner from InvFEST, it prints `$search_inv`, which corresponds to the _Search inversions_ section, and if the user is logged in, it also prints `$add_pred` to include the _Add inversion predictions_ and _Add inversion validation_ sections. After that, they are written all the examples to use the search bar. 
