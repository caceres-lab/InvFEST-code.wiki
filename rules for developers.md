The platform has the following scheme:

![scheme invfest](https://raw.github.com/lpantano/InvFest-code/gh-pages/images/scheme_invfest.jpg)

### Just one time

Go to your space in the server:

`cd /var/www/mcaceres-lab/$USER-space`

Clone the repository:

`git clone https://github.com/caceres-lab/InvFest-code.git invdb`

Some configuration to allow push commits:

`cd invdb`

`git remote set-url origin https://$USERNAME@github.com/caceres-lab/InvFest-code.git`

Change to dev branch:

`git checkout dev`

### Repeat steps for each change you want to do

To get the last version of dev

`git pull`

Change to your own branch

`git checkout -b $NAME_YOUR_BRANCH`

Do some changes somewhere:

`git add $FILE_CHANGED`
`git commit -a -m '$MESSAGE'`

From here you can see your changes at: **http://158.109.215.162/mcaceres-lab/$USER-space/invdb/**

When you are sure your changes work well, just push to server:

`git push -u origin $NAME_YOUR_BRANCH`

When you are ready to test all your changes to dev version:

Merge your branch to dev (more links related to merging [1](http://git-scm.com/book/en/Git-Branching-Basic-Branching-and-Merging), [2](http://www.gitguys.com/topics/temporarily-stashing-your-work/) )

`git checkout dev`

`git merge $NAME_YOUR_BRANCH`

`git push -u origin dev`

From here your changes are at the developing version **http://158.109.215.162/mcaceres-lab/invdb-dev**

When everything is ready, just mark the issue as solved, and the admin will update the stable version.

* To remove a local branch that you didn't commit
`git branch -d $NAME_BRANCH`


### update dev version

admin user should go to `/var/www/mcaceres-lab/invdb-dev` and do:

```
git pull
```

### update stable version 
This should be done after main developers agree that the dev version is stable.admin user should go to `/var/www/mcaceres-lab/invdb-dev` and do:

```
git checkout master
git merge dev
git push
```
After that you should update the stable version in the right web server folder. Got to `/var/www/mcaceres-lab/invdb`, and do:

```
git pull
```

