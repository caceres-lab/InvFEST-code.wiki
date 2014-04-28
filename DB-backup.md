`backup.sh` is the main script to check updates and push to repository. It runs everyday at **0:05**. You could increase the time by changing `cron`. 

```
05 00 * * * /var/www/mcaceres-lab/lpantano-space/invfest-db/backup.sh > /var/www/mcaceres-lab/lpantano-space/invfest-db/backup.cron.log 2>&1
25 00 * * * /var/www/mcaceres-lab/lpantano-space/invfest-db/check-run.sh > /var/www/mcaceres-lab/lpantano-space/invfest-db/check-run.cron.log 2>&1
```

Right now the code is under /var/www/mcaceres-lab/lpantano-space/invfest-db. @soniacas can work there as well. This code is under https://bitbucket.org/lorena_pantano/invfest-db/src (private)

1. call `checksum-public.sql>current.changes`:current md5 values for public tables DB. It compares to `public.last.commit`. If there is any difference, it will dump the table again,and push to repository
2.  call `checktime-routines.sh INVFEST-DB-PUBLIC >current.changes`:current last time updates for public routines DB. It compares to `public.routines.last`. If there is any difference, it will dump the routine again,and push to repository
3. call `checksum-private.sql>current.changes`:current md5 values for private tables DB. It compares to `privaate.last.commit`. If there is any difference, it will dump the table again,and push to repository
4. call `checktime-routines.sh INVFEST-DB >current.changes`:current last time updates for public routines DB. It compares to `private.routines.last`. If there is any difference, it will dump the routine again,and push to repository

`check-run.sh` checks that backup.sh runs correctly everyday,if not, it will push a commit to the repository with errors.

`mysqldump.sh` and `procedures.sh` are scripts used by `backup.sh` to get updated mysql data/routines. 