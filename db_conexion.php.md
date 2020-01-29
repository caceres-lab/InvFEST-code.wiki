It controls to which database is connected the web page depending on whether the user is logged in or not, and if it is an admin user or a lab user.

### Description

There are three possible databases to connect to: `INVFEST-DB`, `INVFEST-DB-dev` or `INVFEST-DB-PUBLIC` (`INVFEST-DB-FREEZE` also exists  but it is for the legacy version). 

To select between public (`INVFEST-DB-PUBLIC`) or private (`INVFEST-DB`, `INVFEST-DB-dev`) databases, it will check the login information. Also, depending on the user group of a successfully logged-in member, it is supposed to have either visualization or editing permissions, but this isn't currently working. 

When logged in, the database will change to `INVFEST-DB` or `INVFEST-DB-dev` depending on the parent directory of the script: `invdb/` will connect to `INVFEST-DB` and `invdb-dev` or any other developer's personal folder to `INVFEST-DB-dev`. 