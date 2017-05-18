When `PDO::ATTR_EMULATE_PREPARES` is on for a prepared statement, the PDO_SQLSRV driver internally replace the placeholders in a SQL query prepared by `PDO::prepare()` with parameters that are bounded with `PDOStatement::bindBparam()`, and a complete SQL string with no placeholders left is sent to the database.

For example, 
1. `$statement = $PDO->prepare("INSERT into Customers (CustomerName, ContactName) VALUES (:cus_name, :con_name)");`
2. `$statement->bindParam(:cus_name, "Cardinal");`
3. `$statement->bindParam(:con_name, "Tom B. Erichsen");`
4. `$statement->execute();`

With emulate prepare off, the information sent to the database are:
1. "INSERT into Customers (CustomerName, ContactName) VALUES (:cus_name, :con_name)"
2. Information on :cus_name parameter
3. Information on :con_name parameter
4. Let the database use its parameterized query feature for binding parameters and executing the query

With emulate prepare on, the information sent to the database are:
1. Nothing
2. Nothing
3. Nothing
4. "INSERT into Customers (CustomerName, ContactName) VALUES ('Cardinal', 'Tom B. Erichsen')"
    - binding is done internally in the driver and a complete query is sent to the database for execution

Because the parameters are not actually bounded using the database's parameterized query feature, there are some limitations to emulate prepare compared to a statement that is prepared without emulate prepare.

**Limitations:**
1. Does not work for parameters that are bound with `PDO::PARAM_INPUT_OUTPUT`.
    - When user specify `PDO::PARAM_INPUT_OUTPUT` in `PDO::bindParam()`, a PDO exception is thrown.
2. Does not work for parameters that are bound as output parameters.
    - When user creates a prepared statement with placeholders that are meant for output parameters (i.e., having an equal sign immediately after a placeholder (e.g., `SELECT ? = COUNT(*) FROM Table1`)), a PDO exception is thrown.
    - When user creates a prepared statement that calls a procedure and with a placeholder as argument for an output parameter, no exception is thrown since the driver cannot detect the output parameter. However, the variable that the user provide for the output parameter will not be changed as expected in a non emulate prepared statement.
3. Duplicated placeholders for a binary encoded parameter

**Remarks:**

If user wishes to bind parameter with different encodings (for instance, UTF-8 or binary), user needs to specify the encoding somewhere in his/her script.
The PDO_SQLSRV driver first looks at the encoding that is specified in `PDO::bindParam()` (e.g., `$statement->bindParam(:cus_name, "Cardinal", PDO::PARAM_STR, 10, PDO::SQLSRV_ENCODING_UTF8)`). If the user did not specify the encoding in PDO::bindParam(), the driver looks for the statement level encoding, which the user sets in `PDO::prepare()` or `PDOStatement::setAttribute()`. If the user did no specify the encoding at the statement level, then the driver looks for the connection level encoding, which the user sets in `PDO::__construt()` or `PDO::setAttribute()`.

**Example:**

    <?php
    $serverName = "yourservername";
    $username = "yourusername";
    $password = "yourpassword";
    $database = "tempdb";
    $connection = new \PDO("sqlsrv:server=$serverName;Database=$database",  $username, $password);

    $stmt_options = array();
    $stmt_options[PDO::ATTR_EMULATE_PREPARES] = TRUE;
    $stmt_options[PDO::SQLSRV_ATTR_ENCODING] = PDO::SQLSRV_ENCODING_UTF8;

    // Drop
    try {
        $st = $connection->prepare("DROP TABLE TEST", $pdo_options);
        $st->execute();
    }
    catch(\Exception $e) {}
    // Recreate
    $st = $connection->prepare("CREATE TABLE TEST([id] [int] IDENTITY(1,1) NOT NULL, [name] nvarchar(max))", $pdo_options);
    $st->execute();
    $prefix = '가각';
    $name = '가각ácasa';
    $name2 = '가각sample2';
 
    $st = $connection->prepare("INSERT INTO TEST(name) VALUES(:p0)", $pdo_options);
    $st->execute(['p0' => $name]);
 
    $statement = $connection->prepare("SELECT * FROM TEST WHERE NAME LIKE :p0", $pdo_options);
    $statement->execute(['p0' => "$prefix%"]);
    foreach ($statement as $row) {
        echo "\n" . 'FOUND: ' . $row['name'];
    }

    $stmt = NULL;
    $connection = NULL;
    ?>