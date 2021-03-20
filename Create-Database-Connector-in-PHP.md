### Overview
We're going to use PDO (PHP Data Objects) to connect to the database. The other major option is MySQLi. The critical difference between the two is that you can use PDO to connect to any number of databases, and mysqli code will only work with MySQL. Although we're using a MySQL database, PDO is more extendable in the future, and generally the preferred choice for new projects. So let's create that connection.

1. Create a file called install.php in the root of your directory: `touch /var/www/html/cosc-457-project/install.php`
2. We'll create a new PDO() object and place it into a variable named $connection. In this connection variable, it will declare the parameters required for a database connection: `$connection = new PDO(data source name, username, password, options);`
3. 