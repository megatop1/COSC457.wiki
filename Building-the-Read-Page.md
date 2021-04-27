1. Open up **style.css** so we can make the page look nicer
2. Since it looks horrible, add in the following
```
table {
  border-collapse: collapse;
  border-spacing: 0;
}

td,
th {
  padding: 5px;
  border-bottom: 1px solid #aaa;
}
```
3. Open up **read.php** and add in the following try/catch block along with the require statement to force config.php and common.php to be included. This will also ensure the database connection is successful from our read page to the database
```
if (isset($_POST['submit'])) {
  try {
    require "../config.php";
    require "../common.php";

    $connection = new PDO($dsn, $username, $password, $options);
        // fetch data code will go here
  } catch(PDOException $error) {
    echo $sql . "<br>" . $error->getMessage();
  }
}
?>
```
4. Now we'll write a SELECT SQL query. We're going to select all (*) from the users table, and filter by location. This query will get the information that will be displayed to the webpage. Store it in a variable so we can use it later
```
$sql = "SELECT *
  FROM users
  WHERE location = :location";
```
5. Then we'll put our $_POST into a varable: `$location = $_POST['location'];`
6. Prepare, bind, and execute the statement: 
```
$statement = $connection->prepare($sql);
$statement->bindParam(':location', $location, PDO::PARAM_STR);
$statement->execute();
```
7. Finally, we'll fetch the result: `$result = $statement->fetchAll();`
8. The final connection code should be:
```
$connection = new PDO($dsn, $username, $password, $options);

$sql = "SELECT *
FROM users
WHERE location = :location";

$location = $_POST['location'];

$statement = $connection->prepare($sql);
$statement->bindParam(':location', $location, PDO::PARAM_STR);
$statement->execute();

$result = $statement->fetchAll();
```
9. To print the code, outside of the try/catch connection block and below the header, insert the code to print out our SQL tables.
```
if (isset($_POST['submit'])) {
    	if ($result && $statement->rowCount() > 0) {
    		// open table
    		foreach ($result as $row) {
    			// table contents
    		}
    		// close table
    	} else 	{
    		// no results
    	}
    }
```
10. Test the read page on the web UI and ensure locations return data