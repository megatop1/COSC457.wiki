### Install MariaDB

1. Install the MariaDB package: `sudo apt install mariadb-server`
2. Run the included mysql_secure_installation security script to restrict access to the server. This is so the server can have enhanced security. This removes the test database, extra uses, and performs basic additional hardening: `sudo mysql_secure_installation`
3. This will take you through a series of prompts where you can make some changes to your MariaDB installation’s security options. The first prompt will ask you to enter the current database root password. Since you have not set one up yet, press **ENTER** to indicate “none”.
```
NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MariaDB
      SERVERS IN PRODUCTION USE!  PLEASE READ EACH STEP CAREFULLY!

In order to log into MariaDB to secure it, we'll need the current
password for the root user.  If you've just installed MariaDB, and
you haven't set the root password yet, the password will be blank,
so you should just press enter here.

Enter current password for root (enter for none):
```
4. The first prompt asks you whether you’d like to set up a database root password. On Ubuntu, the root account for MariaDB is tied closely to automated system maintenance, so we should not change the configured authentication methods for that account. Doing so would make it possible for a package update to break the database system by removing access to the administrative account. Type **N** and then press ENTER.
5. The next prompt will asj you Remove anonymous users. Enter **Y**
```
Remove anonymous users? [Y/n] 
```
6. Disallow root login remotely? Enter **Y**
7. Remove test database and access to it? [Y/n] **Y**
8. Reload privilege tables now? [Y/n]: **Y**
9. Enable the mariadb service so the service will survive a reboot: `systemctl enable mariadb`

Source(s): https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-20-04