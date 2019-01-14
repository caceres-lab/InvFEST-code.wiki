There are some queries, modifications and unfortunately some errors too, that are recurrent and it is worth to have here documented to quickly solve them when they appear. 

| Question | Short answer | 
|----------|------------|
| [How to add new filters to the search bar in the _Search inversions_ section.](https://github.com/caceres-lab/InvFEST-code/wiki/Add-new-filters) | The form is defined in [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page.php)	and the information processed in [`search_invdb2.php`](https://github.com/caceres-lab/InvFEST-code/wiki/search_invdb2.php) | 
| Appears a message, similar to: 'Could not create \<certain file\>' instead of loading the page or after trying to use the _Batch query_ tool. | Empty the `invdb/tmp/` folder |
|How to know the current breakpoints of inversions with a MySQL query. | A general query that can be customized: `SELECT *  FROM inversions i INNER JOIN breakpoints b ON b.id = (SELECT id FROM breakpoints b2 WHERE b2.inv_id=i.id  ORDER BY FIELD (b2.definition_method, 'manual curation', 'default informatic definition'), b2.id DESC LIMIT 1);`|