Description: Since in this case we're going to print out a $_POST variable to the HTML, we need to properly convert the HTML characters, which will aid in preventing XSS attacks.

1. Create a new file named **config.php** in the root of the project so not in the templates folder. This file is used to store functions for later use. In this case we are going to make an HTML escaping function.
2. Open the file and add the below function
```
<?php

/**
  * Escapes HTML for output
  *
  */

function escape($html) {
  return htmlspecialchars($html, ENT_QUOTES | ENT_SUBSTITUTE, "UTF-8");
}
```
3. With this function, we can wrap any variable in the escape() function, and the HTML entities will be protected. Open up **create.php**
4. On line 36, below the header and above the add user, add the following. This will print a success that includes the first name of the user if he was successfully added
```
<?php if (isset($_POST['submit']) && $statement) { ?>
  <?php echo escape($_POST['firstname']); ?> successfully added.
<?php } ?>
```