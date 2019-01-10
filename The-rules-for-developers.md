### Index
* [Wiki edition rules](#wiki)
  * [Information to include](#wiki1)
  * [Format rules](#wiki2)
* [Rules for PHP developers](#php)
  * [Establishing your personal version](#php1)
  * [Version control of the personal space](#php2)
  * [Version control for invdb-dev and invdb (for admins)](#php3)


******

<a name="wiki"></a>
## Wiki edition rules


This Wiki was created to have well documented all the files that are necessary to make InvFEST work correctly. It is aimed to be especially useful to new members of the team, but it is also a great tool to those already familiarized with InvFEST, as it is not always easy to remember everything. 

<a name="wiki1"></a>
### Information to include

Anything considered useful for the Wiki objectives may be included. In the case you are not sure about what kind of information is interesting, there is a list below with the sections that can be found in the different pages: 

**PHP documentation**

| Section | Content | Example |
| -------|--------------|---|
| Included files |  It lists the files that are called with the function `include()` in the PHP of interest and summarizes its role. In general, the summary is the same that you can find in the [PHP files list](https://github.com/caceres-lab/InvFEST-code/wiki/PHP-Documentation), sometimes with additional specifications. It is useful to know where the used information came from. |  [`report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/report.php) |
| Description | Summary of the tasks performed by the program, usually in order of appearance. | [`php/structure_page.php`](https://github.com/caceres-lab/InvFEST-code/wiki/structure_page.php) |
| History | Major changes in the file. When a big problem is found, it may be summarized here with the solution. This will allow us to know which parts of the code are delicate or to solve similar problems in other programs. |[`php/insert_bp_features.php`](https://github.com/caceres-lab/InvFEST-code/wiki/insert_bp_features.php) | 
| Pro tip | This is a special kind of section formatted  as a blockquote that can be incorporated anywhere in the Wiki page. There, users are supposaed to share those tips and tricks that they use when editing that file and make their lives easier. |   [`php/select_report.php`](https://github.com/caceres-lab/InvFEST-code/wiki/select_report.php) |

<a name="wiki2"></a>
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


<a name="php"></a>
## Rules for PHP developers

The most important rule to remember as a PHP developer is to **maintain the repository updated**. Please, learn to use GitHub, make small changes at a time and don't hesitate to pull as much as possible the new changes from other developers. 

The InvFEST web page has many versions: the official version, that shown in http://invfestdb.uab.cat/, and the development versions. Each developer has his own space in the server named `mcaceres/invdb-$USER`. In addition, there is a collective development version, `mcaceres/invdb-dev`. Each of these versions should correspond to a branch in the repository: the official version is in `main`, the development version in the `dev` branch, and each personal version in a `$USER-dev` branch. When a developer makes an improvement and it is stable, its branch shall be merged with `dev`, and the same happens when a change in `dev` is approved and stable - it will be merged with `main`. Changes in `dev` and `main` should be incorporated to the `dev` and `$USER-dev` branches as soon as possible. 

Here there is a scheme:
![scheme invfest](https://raw.github.com/lpantano/InvFest-code/gh-pages/images/scheme_invfest.jpg)

<a name="php1"></a>
### Establishing your personal version

1. Request a space in the server for you. It should be named as `/var/www/html/mcacereslab/invdb-$USER`.
1. Get a GitHub account. 
1. Go to `mcacereslab`:
```
cd /var/www/html/mcacereslab
```
4. Clone the repository into your folder:
```
git clone https://github.com/caceres-lab/InvFest-code.git invdb-$USER
```
5. Configure the repository to allow your GitHub account to push commits:
```
cd invdb-$USER
git remote set-url origin https://$USERNAME@github.com/caceres-lab/InvFest-code.git
```
<a name="php2"></a>
### Version control of the personal space

**Before making changes:**

1. Change to `dev` branch:

```
git checkout dev
```

> **Pro tip:** You can check your current branch with `git branch`

2. Get the last version of branch `dev`:

```
git pull
```

3. Change to your own branch:

```
# If the branch is a new one
git checkout -b $NAME_YOUR_BRANCH

# If it is an existing branch
git checkout $NAME_YOUR_BRANCH
```

**After making changes:**

1. Add any new files to track:

```
# Add one
git add $FILE_CHANGED

# Add all
git add *
```
2. Commit your changes:

```
git commit -m '$MESSAGE'
```

3. Make sure that what you changed works well and is stable. You can access to your personal version through http://$SERVER_ID/mcacereslab/invdb-$USER/. Ask your administrator for the server ID. 

4. Push to server:

```
git push -u origin $NAME_YOUR_BRANCH
```
> **Pro tip:** `git status` provides valuable information; it can guide you to know when you need to add, commit or push your changes. 

5. When you are ready to test all your changes to `dev` version, merge your branch to `dev` (more links related to merging [1](http://git-scm.com/book/en/Git-Branching-Basic-Branching-and-Merging), [2](http://www.gitguys.com/topics/temporarily-stashing-your-work/) )

```
git checkout dev
git merge $NAME_YOUR_BRANCH
git push -u origin dev
```
6. Now you can test your changes at the developing version http://$SERVER_ID/mcacereslab/invdb-dev/. 
7. When everything is ready, just mark the issue as solved, and the admin will update the stable version. It is a good idea to check in the GitHub page that everything was correctly stored. You can also make a pull request to ask the administrator to incorporate your changes to `dev`. 

<a name="php3"></a>
### Version control for invdb-dev and invdb (for admins)

**Update development version**

Admin user should go to `/var/www/html/mcacereslab/invdb-dev` and do:

```
git pull
```

**Update official version** 

This should be done after main developers agree that the development version is stable. 

1. Admin user should go to `/var/www/html/mcacereslab/invdb-dev` and do:

```
git checkout master
git merge dev
git push
```
2. After that you should update the stable official in the right web server folder. Got to `/var/www/html/invdb`, and do:

```
git pull
```





## Rules for DB developers

See the [rules for DB developers](https://github.com/caceres-lab/InvFEST-code/wiki/rules-for-db-developers)