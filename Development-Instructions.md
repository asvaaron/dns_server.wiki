# Initial Configuration

Since using PHP is easier on Linux, this project is developed using Ubuntu 18.04. Already installed LAMP (Linux Apache Mysql PHP) suite using taskel. 



```bash
$ sudo apt-get install taskel
```


Then is necessary to install some dependencies for PHP in order to work propertly with any framework 


```bash
$ sudo apt-get install php7.2-intl php7.2-mbstring 
$ sudo service apache2 restart 
```