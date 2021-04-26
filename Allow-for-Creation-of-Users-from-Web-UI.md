### Overview 
Description: We want to allow for the creation of users from our web frontend. When a user enters all the correct fields in the web frontend, then a new user will be added to the database. We can then query later on to see our registered users on our site.

1. Forms in web programming contain GET and POST requests, and PHP is no different. A A $_POST array is available in PHP to handle POST requests. We can create a form with an input type of text and give the form a name. Start by opening **create.php**. 
2. Right now, create.php is just a form with a header & footer being pulled in. Add the following to the top of the file. This **if statement** will tell the PHP code to run only if the form has been successfully submitted: `if (isset($_POST['submit'])) {}`
3. Just like with our installer, we need to add a require statement to require our config.php file and and add a try catch block to connect to the database and if it fails to throw an error
```
if (isset($_POST['submit'])) {
  require "../config.php";

  try {
    $connection = new PDO($dsn, $username, $password, $options);
    // insert new user code will go here

  } catch(PDOException $error) {
    echo $sql . "<br>" . $error->getMessage();
  }

}
```
4. Now lets create an array with all of our submitted form values
```
$new_user = array(
  "firstname" => $_POST['firstname'],
  "lastname"  => $_POST['lastname'],
  "email"     => $_POST['email'],
  "age"       => $_POST['age'],
  "location"  => $_POST['location']
);
```
5. Lets add an **INSERT** statement which is the command that will be ran in the background in order to create a new user with all the required information and add the new user to the database. More specifically, this is the SQL code that will be ran:
```
$sql = sprintf(
    "INSERT INTO %s (%s) values (%s)",
    "users",
    implode(", ", array_keys($new_user)),
    ":" . implode(", :", array_keys($new_user))
);
```
6. That code will print out the exact same thing, without having to write it multiple times. Now we'll just prepare and execute the code.
```
$statement = $connection->prepare($sql);
$statement->execute($new_user);
```
7. Now our code looks like 
```
$connection = new PDO($dsn, $username, $password, $options);

$new_user = array(
  "firstname" => $_POST['firstname'],
  "lastname"  => $_POST['lastname'],
  "email"     => $_POST['email'],
  "age"       => $_POST['age'],
  "location"  => $_POST['location']
);

$sql = sprintf(
    "INSERT INTO %s (%s) values (%s)",
    "users",
    implode(", ", array_keys($new_user)),
    ":" . implode(", :", array_keys($new_user))
);

$statement = $connection->prepare($sql);
$statement->execute($new_user);
```
8. Restart apache: `systemctl restart apache2`
9. Lets test it. Open the webpage, click **Create** -> fill out all the fields --> click **Submit**