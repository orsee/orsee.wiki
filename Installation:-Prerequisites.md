
You need 
  * a webserver like **Apache**;
  * **PHP** >= 8 installed to be interpreted by the webserver (`apache2-mod_php8`) and to be run on command line (php8-cli), with the following extensions: `pdo_mysql`, `mbstring`, `gd`, `json`, `filter`, `session`, `openssl`, `curl`.
  * **MySQL/MariaDB** >=8 ;
  * the **cron** daemon (available all unix/linux systems, you need a replacement on Windows systems); and
  * the **webalizer** log file analyzer (only needed if you want to analyze your server logs).

All of these software packages are part of standard Linux distributions like Debian, Ubuntu, RedHat, SuSE and others. However, ORSEE runs on Microsoft Windows Servers as well, since Apache, PHP and webalizer run there, too. Only for cron you will have to find a substitute (e.g. pycron).
