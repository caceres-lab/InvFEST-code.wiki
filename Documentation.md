### scripts function

* search_invdb2.php: queries to database
* php/db_conexion.php: decide how to connect to the database
* php/logincontrol.php: login of private users
* php/login.php: login form

### functions description

### show hits
The page `statistics.php` show the last hits. It is base on the output of a bash script: `monthsum.sh`, which produce each month data per day: `2014.month.xday.txt.bz2` and compressed to `bz2` the raw hits: `2014.month.raw.bz2`. It runs the first day of each month. The file `hits.txt` is the raw files containing the hits for the current month.

### show inversion track
The page `php/showinv.php` will show a track containing the info of gbk files. The files used are in `gbk` folder, and are `*.tab`. These files are converted with the script that are in the same folder `gb2bed.py`. It needs as input the gbk files created by lab people and Biopython (so probably cannot run at the server). Standard step to update files:

1. get new gbk files from dropbox in a computer that has installed Biopython
2. run the script `python gb2bed.py file.gbk`
3. copy tab files to `gbk` folder at server

To add new inversions:

1. Do previous steps
2. Add to the variable `$filelist` the new inversion: name => file_name

To change colors or add features:

1. The `switch` function in the script handle the colors of different features: SD, BP, Genes... Just add a new line of code
2. To filter out a new feature (like Primers), go to the `if` line, and add `or strpos($feat[0],"NEWFEATURE")`. That will avoid to plot that feature.