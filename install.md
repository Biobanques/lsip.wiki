#How to install (debian)
_<h2>1.Install MySql</h2>_


    root@debian# apt-get install mysql-server mysql-client
    libmysqlclient15-dev mysql-common

*During MySql install, you will be asked for your password. Next steps will use 'root' as MySql login and password.*

_<h2>2. Install Apache webserver</h2>_


    root@debian# apt-get install apache2

_<h2>3. Install Php with apache and mysql mods</h2>_

    root@debian# apt-get install php5-common libapache2-mod-php5 php5-cli php5-mysql php-apc

_<h2>4. Restart Apache webserver</h2>_

    root@debian# service apache stop
    root@debian# service apache2 start

_<h2>5. Download and unzip LSIP files</h2>_
[Download file here](https://github.com/Biobanques/lsip/archive/master.zip) or in command line :<br>

    root@debian# wget -P /your/target/directory https://github.com/Biobanques/lsip/archive/master.zip
Unzip the file into your server web directory.(default to /var/www) :

    root@debian# unzip master.zip -d /var/www/

_<h2>6. Configure software</h2>_
In order to work properly, webserver needs to have write access on the following directories :
  *  /protected/runtime
  *  /assets

Copy CommonProperties_default.php to CommonProperties.php. :

    root@debian#cp /var/www/lsip-master/CommonProperties_default.php /var/www/lsip-master/CommonProperties.php

Open the new file with an editor, and follow instructions to fill config file with your informations.

Note that the folder called 'MASS_IMPORT_FOLDER' must be reachable by external users for saving files.

You need to create 2 subfolders in that 'MASS_IMPORT_FOLDER', called 'saved' and 'treated'. 

Both must be reachable in writing for webserver, treated must be reachable in reading for external users to get back their files with patients informations replaced.

_<h2>7. Install database</h2>_
Connect to Mysql :

    root@debian# mysql -u root -p
    enter password :      --->Type 'root' here
    mysql>

Create database and connect to it:

    mysql>create database lsip;
    mysql>use lsip;

Init database with script :

    mysql> source /var/www/lsip-master/protected/data/LSIP_schema.sql

Script creates tables into database, and defines lsip administrator

***Default credentials are the following :
admin / lsip***<br>
***Don't forget to modify them at first connection (menu Manage users)***

If you want to add demo datas, simply apply init sql script : 

    mysql> source /var/www/lsip-master/protected/data/LSIP_init.sql
