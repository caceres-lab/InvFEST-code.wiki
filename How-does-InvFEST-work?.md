The InvFEST database is managed with MySQL and contains three schemas: INVFEST-DB, INVFEST-DB-dev and INVFEST-DB-PUBLIC. They correspond to the private (user and password are required), the development and the public version of InvFEST. 

The associated web page (invfestdb.uab.cat for the private and public version and invfestdb-dev.uab.cat for the development version)  is mainly written in php. 

In this section, the [php files][php] and the [MySQL procedures][sql] are documented, and how are they related to each other is exemplified with the explanation of [common processes][proc] such as the incorporation of new predictions and validations to the database. 

[php]: https://github.com/caceres-lab/InvFEST-code/wiki/PHP-Documentation-2.0
[sql]: https://github.com/caceres-lab/InvFEST-code/wiki/SQL-Documentation
[proc]: https://github.com/caceres-lab/InvFEST-code/wiki/Common-processes