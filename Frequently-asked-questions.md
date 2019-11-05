There are some queries, modifications and unfortunately some errors too, that are recurrent and it is worth to have here documented to quickly solve them when they appear. 

| Question | Short answer | 
|----------|------------|
| [How to add new filters to the search bar in the _Search inversions_ section.](https://github.com/caceres-lab/InvFEST-code/wiki/Add-new-filters) | The form is defined in [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page.php)	and the information processed in [`search_invdb2.php`](https://github.com/caceres-lab/InvFEST-code/wiki/search_invdb2.php) | 
| Appears a message, similar to: 'Could not create \<certain file\>' instead of loading the page or after trying to use the _Batch query_ tool. | Empty the `invdb/tmp_files/` folder |
|How to know the current breakpoints of inversions with a MySQL query. | There is a procedure made to check the correct breakpoint for each inversion (change 'hg18' to look for another assembly breakpoints): `
CALL INVFEST-DB.get_last_bp('hg18');
SELECT * FROM last_bp_output;
`|
|How to solve any error message mentioning problems with `DEFINER` such as: " The user specified as a definer ('invfest'@'%') does not exist" | The database procedures have a `DEFINER` field mentioning a user by default; this can be deleted without having any problem and solves the errors. Simply log in to the database as `admin` and delete the `DEFINER` definition so that the procedure starts as `CREATE PROCEDURE <name>`. When applying the changes a working `DEFINER` will appear.  |
|What does mean breakpoint-to-breakpoint?| To keep the wiki text short, this is the name that we give to an inversion match where the first breakpoint of the query corresponds to the first breakpoint of the match, and the same with the second one.  |