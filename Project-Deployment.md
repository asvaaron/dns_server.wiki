# Apache Deployment 

Since using PHP is easier on Linux, this project is developed using Ubuntu 18.04. Already installed LAMP (Linux Apache Mysql PHP) suite using taskel. 



```bash
$ sudo apt-get install taskel
```


Then is necessary to install some dependencies for PHP in order to work propertly with any framework 


```bash
$ sudo apt-get install php7.2-intl php7.2-mbstring php7.2-sqlite
$ sudo service apache2 restart 
```


## Composer 

Download composer using the Official page instructions


```bash
  $ php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
  $ php -r "if (hash_file('sha384', 'composer-setup.php') === 'a5c698ffe4b8e849a443b120cd5ba38043260d5c4023dbf93e1558871f1f07f58274fc6f4c93bcfd858c6bd0775cd8d1') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
  $ php composer-setup.php
  $ php -r "unlink('composer-setup.php');"
  $ sudo mv composer.phar /usr/local/bin/composer
```


Install composer on your machine using the following command 

```bash 
$ sudo mv composer.phar /usr/local/bin/composer
```

## SQLLite

Install SQLite using the next command


``` bash

$ sudo apt-get install sqlite3 libsqlite3-dev 
```

Create initial database

```bash
$ sqlite3 mydatabase.db
```

## Project Configuration 


Clone the repository inside the /var/www/ directory. Once you already downloaded the project, move to the recent cloned directory and install all the necessary dependencies

```bash
composer install 
```


Make the respective migrations to the database and seed tables


```bash
$ bin/cake migrations migrate
$ bin/cake migrations seed

```


Open Apache global configuration file (apache2.conf) using your text editor, change the AllowOverrride line:

```
<Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride **All**
        Require all granted
</Directory>
```


Next, you will need to instruct Apache to point to the webroot directory in the CakePHP project. Apache stores its configuration files in /etc/apache2/sites-available. These files govern how Apache processes web requests.
Open this file etc/apache2/sites-available/example.com-le-ssl.conf using you preferred command line text editor and set the following lines:

> DocumentRoot /var/www/example.com/html/dns_server/webroot


This way Apache is pointing to the project's webroot directory  


In this section, you will disable the debug mode in CakePHP. This is crucial because in debug mode the app shows detailed debugging information, which is a security risk. You’ll complete this step after you’ve completed the development of your application.

Open the config/app.php file using your favorite editor:

```bash
    sudo nano config/app.php
```
Near the start of the file there will be a line for the 'debug' mode. Change this to false as per the following:
config/app.php

```
'debug' => filter_var(env('DEBUG', false), FILTER_VALIDATE_BOOLEAN),
```


## References 


[Digital Ocean CakePHP configuration](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-cakephp-application-with-lamp-on-ubuntu-18-04)