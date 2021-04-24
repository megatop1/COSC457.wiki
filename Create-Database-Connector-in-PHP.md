### Overview
We're going to use PDO (PHP Data Objects) to connect to the database. The other major option is MySQLi. The critical difference between the two is that you can use PDO to connect to any number of databases, and mysqli code will only work with MySQL. Although we're using a MySQL database, PDO is more extendable in the future, and generally the preferred choice for new projects. So let's create that connection.

1. Create a file called install.php in the root of your directory: `touch /var/www/html/cosc-457-project/install.php`
2. We'll create a new PDO() object and place it into a variable named $connection. In this connection variable, it will declare the parameters required for a database connection: `$connection = new PDO(data source name, username, password, options);`
3. We will now fill everything into the connection. It will require the database source, username, password and any additional parameters: 
```
new PDO("mysql:host=localhost", "root", "root",
  array(
      PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION
  );
);
```
4. We can further organize everything by creating variables to place our values in to make the code look more clean:
```
$host       = "localhost";
$username   = "root";
$password   = "root";
$dbname     = "test"; // will use later
$dsn        = "mysql:host=$host;dbname=$dbname"; // will use later
$options    = array(
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION
              );
```
5. Create config.php. Then specify the connector to require config.php so it can pull data from it. 
```
require "config.php";

$connection = new PDO("mysql:host=$host", $username, $password, $options);
```
6. Lets tell the database connector to look for the database information in data/init.sql. 
```
$sql = file_get_contents("data/init.sql");
$connection->exec($sql);
```
7. Leys add a try and catch statement to catch any errors and alert us in case they may arise
```
<?php

/**
  * Open a connection via PDO to create a
  * new database and table with structure.
  *
  */

require "config.php";

try {
  $connection = new PDO("mysql:host=$host", $username, $password, $options);
  $sql = file_get_contents("data/init.sql");
  $connection->exec($sql);

  echo "Database and table users created successfully.";
} catch(PDOException $error) {
  echo $sql . "<br>" . $error->getMessage();
}
```
8. To run the install, just navigate to your install.php file on the front end. 127.0.0.1/cosc457-project/install.php. If you get prompted with **could not find driver** then install the following package: `sudo apt install php-mysql`
9. Restart apache: `systemctl restart apache2`

### Create Database Connection User
1. This user will connect the database to our apache web server. This is more secure than using root. Lets begin by opening the mysql CLI: `sudo mysql -u root -p`
2. Create the user: `CREATE USER 'connection'@'localhost' IDENTIFIED BY 'towson';`
3. Grant all permission to the user at localhost: `GRANT ALL PRIVILEGES ON *.* TO 'connection'@'localhost';`
4. Flush the privileges table for changes to take effect: `FLUSH PRIVILEGES;`
5. Open config.php and change the username to use the user we created named `connection`
6. Save the file and refresh the webpage. If you get the following error **General error: 1007 Can't create database 'test'; database exists** then delete the current test database. `DROP DATABASE TEST;`
7. Refresh the webpage and you should be prompted with **Database and table users created successfully.**
