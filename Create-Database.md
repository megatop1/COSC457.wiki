1. Before we can create our database, we need to create our database initializing code. Create a file named init.sql: `touch init.sql`
2. Add the below into the file:
```
CREATE DATABASE test;

  use test;

  CREATE TABLE users (
    id INT(11) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    firstname VARCHAR(30) NOT NULL,
    lastname VARCHAR(30) NOT NULL,
    email VARCHAR(50) NOT NULL,
    age INT(3),
    location VARCHAR(50),
    date TIMESTAMP
  );
```
   - We're going to create a database called test. Then we're going to make sure we're using test for the rest of our code. In the test database, we'll create a table called users with 7 fields inside - id, firstname, lastname, email, age, location, and date. Next to each field is more information, options, and settings for each.
   - INT() - this is an Integer. We specified INT(11), which means up to 11 characters
   - AUTO_INCREMENT - this is a number that will automatically increase with each entry.
   - VARCHAR() - meaning Variable Character, this is a string that can contain letters and numbers. The number inside is the max amount of characters allowed.
   - TIMESTAMP - this will add the current time in YYYY-MM-DD HH:MI:SS format by default.

3. Give init.sql full permissions to the mysql user: `sudo chown mysql: init.sql`
6. Open the mysql CLI: `sudo mysql -u root -p`
7. Use the source command to create the database which currently contains the one table we have created so far.
Source(s): https://www.taniarascia.com/create-a-simple-database-app-connecting-to-mysql-with-php/