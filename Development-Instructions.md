# Initial Configuration


This project is developed using Ubuntu 18.04. Already installed LAMP (Linux Apache Mysql PHP) suite using taskel. 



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

This project was created using the CakePhp framework

![Cakephp](https://www.google.com/imgres?imgurl=https%3A%2F%2Fcakephp.org%2Fimg%2Ftrademarks%2Flogo-1.jpg&imgrefurl=https%3A%2F%2Fcakephp.org%2Flogos&docid=2ndIyy-rAoq-nM&tbnid=w0JQ5hZLJ_2jEM%3A&vet=10ahUKEwjt3ob-hrnlAhUSmuAKHdeWDWgQMwhNKAcwBw..i&w=750&h=250&client=firefox-b-d&bih=702&biw=1440&q=cake%20php&ved=0ahUKEwjt3ob-hrnlAhUSmuAKHdeWDWgQMwhNKAcwBw&iact=mrc&uact=8)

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

Once you already downloaded the project, move to the recent cloned directory and install all the necessary dependencies

```bash
composer install 
```

Copy app.default.php file inside the /config directory. Change parameters appropriately.

```bash
$ cp app.default.php app.php
``` 


Make migrations to the database and seed tables.


```bash
$ bin/cake migrations migrate
$ bin/cake migrations seed

```

Start server in development mode using the cake utilities .

```bash
$ bin/cake server
```

Clean cache.

```bash
$ bin/cake cache clear_all
```

## Testing 

Add new database used for testing.


```bash
$ sqlite3 test_mydatabase.db
```

Test fixtures and controllers using the _phpunit_ command located inside the vendors directory. 

```bash
  vendor/bin/phpunit 
```