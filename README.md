\# Server \& Homelab Administration Runbooks



&#x20;



Sanitized step-by-step runbooks for maintaining a self-hosted Nextcloud stack (Debian/Ubuntu, Apache, MariaDB, Redis, PHP) and recovering TrueNAS administrative access.



&#x20;



\## Environment Overview



&#x20;



\- \*\*Hypervisor:\*\* Proxmox VE



\- \*\*Nextcloud Stack:\*\* Debian/Ubuntu, Apache, MariaDB, Redis (Unix socket), PHP + APCu



\- \*\*Storage:\*\* TrueNAS



&#x20;



\## Table of Contents



&#x20;



1\. \[Nextcloud Database, Cache, and `occ` Maintenance](#1-nextcloud-database-cache-and-occ-maintenance)



2\. \[Upgrading PHP (8.2 to 8.3 / 8.4 / 8.5) on Apache](#2-upgrading-php-82-to-83--84--85-on-apache)



3\. \[Tuning MariaDB / MySQL for Nextcloud Database Checks](#3-tuning-mariadb--mysql-for-nextcloud-database-checks)



4\. \[Recovering a Forgotten TrueNAS Web GUI Password](#4-recovering-a-forgotten-truenas-web-gui-password)



\---



\## 1. Nextcloud Database, Cache, and `occ` Maintenance

&#x20;

Use this workflow to resolve missing database indices or columns, configure APCu local caching, and execute `occ` commands safely on a server running Apache, MariaDB, Redis, and PHP.



\### Steps



1\. \*\*Verify Redis is active\*\*



&#x20;  bash



&#x20;  systemctl status redis-server



&#x20;  systemctl start redis-server



&#x20;  systemctl enable redis-server



Verification: systemctl status redis-server shows active (running).



&#x20;



2.Run occ database commands as www-data When Redis listens on a Unix socket with restricted permissions, run occ as www-data rather than directly as root:        



&#x20;su -s /bin/sh www-data -c "php /var/www/nextcloud/occ config:system:set default\_phone\_region --value='US'"



&#x20;   \*Verification: The default phone region warning disappears under Administration settings -> Overview.





3.Enable APCu for CLI and Nextcloud local memcache Install the matching phpX.Y-apcu package, enable CLI support, and configure Nextcloud (replace <PHP\_VERSION> with your active version, such as 8.3):  



echo "apc.enable\_cli=1" >> /etc/php/<PHP\_VERSION>/mods-available/apcu.ini



su -s /bin/sh www-data -c "php /var/www/nextcloud/occ config:system:set memcache.local --value='\\OC\\Memcache\\APCu'"



systemctl restart apache2



&#x20;   \*Verification: The missing APCu notice clears on the Nextcloud Overview page.



&#x20;



4.Normalize web directory ownership



chown -R www-data:www-data /var/www/nextcloud



&#x20;   \*Verification: ls -la /var/www/nextcloud shows www-data:www-data ownership across Nextcloud files and directories.



&#x20;



\##  Troubleshooting



Error

Unit redi-server.service not found or unknown occ command



Cause

Typo in service or subcommand name (for example, redi-server instead of redis-server, or indicies instead of indices).



Fix

Use exact names: redis-server and db:add-missing-indices



Error

RedisException: Permission denied in RedisFactory.php



Cause

Running occ as root instead of www-data against a www-data-restricted Redis Unix socket.



Fix 

Prefix occ commands with su -s /bin/sh www-data -c "..."







\## 2. Upgrading PHP (8.2 to 8.3 / 8.4 / 8.5) on Apache



Use this sequence to upgrade PHP via the Sury repository without dropping required modules or resetting PHP memory and OPcache settings. Replace <OLD\_VER> (e.g., 8.2) and <NEW\_VER> (e.g., 8.3, 8.4, or 8.5) as needed.



\### Steps

1.Configure the Sury PHP repository (Debian/Ubuntu)



apt install -y lsb-release ca-certificates curl apt-transport-https

curl -sSLo /usr/share/keyrings/deb.sury.org-php.gpg \[https://packages.sury.org/php/apt.gpg](https://packages.sury.org/php/apt.gpg)

echo "deb \[signed-by=/usr/share/keyrings/deb.sury.org-php.gpg] \[https://packages.sury.org/php/](https://packages.sury.org/php/) $(lsb\_release -sc) main" | tee /etc/apt/sources.list.d/php.list

apt update



&#x20;   \*Verification: apt update completes without GPG or missing-repository errors.



2.Install the target PHP version and all required extensions



apt install -y \\

&#x20; php<NEW\_VER> php<NEW\_VER>-cli php<NEW\_VER>-common php<NEW\_VER>-curl \\

&#x20; php<NEW\_VER>-gd php<NEW\_VER>-intl php<NEW\_VER>-mbstring php<NEW\_VER>-mysql \\

&#x20; php<NEW\_VER>-xml php<NEW\_VER>-zip php<NEW\_VER>-opcache php<NEW\_VER>-bcmath \\

&#x20; php<NEW\_VER>-gmp php<NEW\_VER>-imagick php<NEW\_VER>-apcu php<NEW\_VER>-redis



&#x20;   \*Verification: php<NEW\_VER> -m lists gd, xml, apcu, redis, and Zend OPcache



3.Apply memory limit, OPcache, and APCu settings before switching Apache



sed -i 's/memory\_limit = .\*/memory\_limit = 512M/' /etc/php/<NEW\_VER>/apache2/php.ini

sed -i 's/memory\_limit = .\*/memory\_limit = 512M/' /etc/php/<NEW\_VER>/cli/php.ini

echo "opcache.interned\_strings\_buffer=16" >> /etc/php/<NEW\_VER>/apache2/conf.d/10-opcache.ini

echo "opcache.interned\_strings\_buffer=16" >> /etc/php/<NEW\_VER>/cli/conf.d/10-opcache.ini

echo "apc.enable\_cli=1" >> /etc/php/<NEW\_VER>/mods-available/apcu.ini



&#x20;   \*Verification: php<NEW\_VER> -i | grep -E "memory\_limit|interned\_strings\_buffer|enable\_cli" returns 512M, 16, and On



4.Switch Apache and system CLI to the new PHP version



a2dismod php<OLD\_VER>

a2enmod php<NEW\_VER>

update-alternatives --set php /usr/bin/php<NEW\_VER>

systemctl restart apache2



&#x20;   \*Verification: php -v outputs the new PHP version and systemctl status apache2 shows active (running)



5.Run Nextcloud background cron once to refresh CLI status



su -s /bin/sh www-data -c "php /var/www/nextcloud/cron.php"



&#x20;   \*Verification: Refresh Administration settings -> Overview; PHP version, memory limit, OPcache, module, and cron warnings are all cleared.





\###  Troubleshooting



Error

&#x20; Unable to locate package or version syntax errors



Cause

&#x20; Missing Sury repo or typos such as php8.3=mysql / php3.8-zip



Fix

&#x20; Ensure /etc/apt/sources.list.d/php.list is added, run apt update, and verify hyphenated package names.



Error

&#x20;  a2dismodphp8.2: command not found



Cause

&#x20;  Missing space between command and module name



Fix

&#x20;  Run a2dismod php8.2 with a space



Error

&#x20;  Cascading GD not installed, PHP memory limit, WebDAV, .well-known, and Cron errors after switching



Cause

&#x20;  Apache switched to the new PHP version before php<NEW\_VER>-gd and 512M memory limits were configured



Fix

&#x20;  Install php<NEW\_VER>-gd, set memory\_limit = 512M, restart apache2, and run cron.php as www-data. To roll back immediately while fixing, run a2dismod php<NEW\_VER> \&\& a2enmod php<OLD\_VER> \&\& systemctl restart apache2









\## 3. Tuning MariaDB / MySQL for Nextcloud Database ChecksUse this procedure when Database configuration reports a failing InnoDB log size check under Show the findings....



\### Steps



1.Inspect database check findings



In Nextcloud, navigate to Administration settings then to Overview and click Show the findings... 

next to Database configuration.



&#x20;   \* Verification: Identify items marked Failing (such as innodb\_log\_file\_size) versus informational Hint items (such as slow\_query\_log).



2.Update innodb\_log\_file\_size in MariaDB / MySQL configEdit /etc/mysql/mariadb.conf.d/50-server.cnf (or /etc/mysql/mysql.conf.d/mysqld.cnf on MySQL) and set under \[mysqld]:



Ini, TOML

\[mysqld]

innodb\_log\_file\_size = 256M



&#x20;   \*Verification: Confirm the setting is saved under the \[mysqld] block without syntax errors.



3.Restart the database service



Bash

systemctl restart MariaDB



(Use systemctl restart mysql on MySQL.)



&#x20;    \* Verification: systemctl status mariadb shows active (running), and refreshing Nextcloud's Database checks page shows zero failing checks.



\#### Troubleshooting



Error  



Findings still show 2 items after InnoDB passes



Cause

Slow query log and Long query time are optional tuning hints, not failures



Fix

Verify InnoDB shows 0 failing; configure slow query logging only if actively profiling queries.











\#4. Recovering a Forgotten TrueNAS Web GUI Password



Use this workflow when you have root shell access (console or SSH) but forgot the TrueNAS Web UI password.



\## Steps



1.Launch the TrueNAS console setup menu



Bash



cli --menu



&#x20;   \* Verification: The interactive TrueNAS console menu opens in the terminal.



2.Reset the Web GUI administrator password



TrueNAS SCALE: Select the local administrator password reset option in the menu and set a new password for admin or truenas\_admin, or run:



Bash



cli -c 'user account update username="admin" password="<NEW\_PASSWORD>"'



(Replace admin with truenas\_admin if your installation uses truenas\_admin.)



TrueNAS CORE: Select Option 7 (Reset Root Password) and follow the prompts.Verification: The CLI confirms the password update without errors.



3.Sign in to the Web GUI



Open the TrueNAS web interface in a browser and log in with the updated password.



&#x20;   \*Verification: The TrueNAS dashboard loads normally.





\### Troubleshooting



Error  

Cannot view or dump the current password



Cause

TrueNAS stores passwords as salted one-way hashes



Fix

Reset/overwrite the password using cli --menu or cli -c rather than attempting to read it.



Error

Web UI login still fails after running Linux passwd



Cause

Standard passwd does not update TrueNAS's internal configuration database



Fix

Reset the password through cli --menu or TrueNAS cli commands.

