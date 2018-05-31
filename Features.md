## Contents
* <a href="#AzureAD">Azure Active Directory</a>
* <a href="#Emulate">Emulate prepare in PDO_SQLSRV driver</a>
* <a href="#ICR">Idle Connection Resiliency</a>
* <a href="#sql_variant">Querying sql_variant columns</a>
* <a href="#pooling">Connection pooling in Linux and Mac</a>
* <a href="#lastinsertid">lastInsertID</a>
* <a href="#alwaysencrypted">Using Always Encrypted with the PHP driver</a>
* <a href="#aebindparam">Always Encrypted: Bind Parameter</a>
* <a href="#aelimitation">Always Encrypted: Limitations</a>
* <a href="#driverConnOption">Optional "Driver" Connection option</a>
* <a href="#decimalParams">Binding Decimals as Parameters</a>
* <a href="#akv">Using Azure Key Vault for Column Encryption</a>

## 

<a name="AzureAD" />

## Azure Active Directory

Azure Active Directory (Azure AD) is a central user ID management technology that operates as an alternative to SQL Server authentication. Azure AD allows connections to Microsoft Azure SQL Database and SQL Data Warehouse with federated identities in Azure AD using a username and password or using Windows Integrated Authentication.

To handle Azure AD, a new connection keyword has been introduced in the PHP drivers for SQL Server. The **Authentication** keyword can take on two values: **SqlPassword** and **ActiveDirectoryPassword**. 

When using the **Authentication** keyword, the username and password must be passed into the connection string. By default, the **Encrypt** keyword is set to true, so the client will request encyrption; moreover, the server certificate will be validated irrespective of the encryption setting unless **TrustServerCertificate** is set to true. This is distinguished from the old, and less secure, login method, in which the server certificate is not validated unless encryption is specifically requested in the connection string. 

Before using Azure AD with the PHP drivers for SQL Server, ensure that you have installed the [Active Directory Authentication Library for SQL Server](https://www.microsoft.com/en-us/download/details.aspx?id=48742) and the [Microsoft Online Services Sign-In Assistant](https://www.microsoft.com/en-ca/download/details.aspx?id=41950).

The following example shows how to connect using **SqlPassword** and **ActiveDirectoryPassword**. To connect to a SQL Server instance (which may be an Azure instance), set **Authentication** to **SqlPassword**. To connect to an Azure SQL database using an Azure AD account username and password, set **Authentication** to **ActiveDirectoryPassword** in the connection string. Set the **UID** and **PWD** keywords to the username and password, respectively. 

```php
    <?php
    // First connect to a local SQL Server instance by setting Authentication to SqlPassword
    $serverName = "myserver.mydomain";

    $connectionInfo = array( "UID"=>$myusername, "PWD"=>$mypassword, "Authentication"=>'SqlPassword' );

    $conn = sqlsrv_connect( $serverName, $connectionInfo );
    if( $conn === false )
    {
        echo "Could not connect with Authentication=SqlPassword.\n";
        print_r( sqlsrv_errors() );
    }
    else
    {
        echo "Connected successfully with Authentication=SqlPassword.\n";
        sqlsrv_close( $conn );
    }

    // Now connect to an Azure SQL database by setting Authentication to ActiveDirectoryPassword
    $azureServer = "myazureserver.database.windows.net";
    $azureDatabase = "myazuredatabase";
    $azureUsername = "myuid";
    $azurePassword = "mypassword";
    $connectionInfo = array( "Database"=>$azureDatabase, "UID"=>$azureUsername, "PWD"=>$azurePassword, 
                             "Authentication"=>'ActiveDirectoryPassword' );

    $conn = sqlsrv_connect( $azureServer, $connectionInfo );
    if( $conn === false )
    {
        echo "Could not connect with Authentication=ActiveDirectoryPassword.\n";
        print_r( sqlsrv_errors() );
    }
    else
    {
        echo "Connected successfully with Authentication=ActiveDirectoryPassword.\n";
        sqlsrv_close( $conn );
    }
    
    ?>
```
    
The following example does the same as above with the PDO_SQLSRV driver.

```php    
    <?php
    // First connect to a local SQL Server instance by setting Authentication to SqlPassword
    $serverName = "myserver.mydomain";

    $connectionInfo = "Database = $databaseName; Authentication = SqlPassword;";

    try
    {
        $conn = new PDO( "sqlsrv:server = $serverName ; $connectionInfo", $myusername, $mypassword );
        echo "Connected successfully with Authentication=SqlPassword.\n";
        $conn = null;
    }
    catch( PDOException $e )
    {
        echo "Could not connect with Authentication=SqlPassword.\n";
        print_r( $e->getMessage() );
        echo "\n";
    }

    // Now connect to an Azure SQL database by setting Authentication to ActiveDirectoryPassword
    $azureServer = "myazureserver.database.windows.net";
    $azureDatabase = "myazuredatabase";
    $azureUsername = "myuid";
    $azurePassword = "mypassword";
    $connectionInfo = "Database = $azureDatabase; Authentication = ActiveDirectoryPassword;";

    try
    {
        $conn = new PDO( "sqlsrv:server = $azureServer ; $connectionInfo", $azureUsername, $azurePassword );
        echo "Connected successfully with Authentication=ActiveDirectoryPassword.\n";
        $conn = null;
    }
    catch( PDOException $e )
    {
        echo "Could not connect with Authentication=ActiveDirectoryPassword.\n";
        print_r( $e->getMessage() );
        echo "\n";
    }

    ?>
```

#### Limitations

On Windows, the underlying ODBC driver supports a third value for the **Authentication** keyword, **ActiveDirectoryIntegrated**, but the PHP drivers do not support this value on any platform and hence also do not support Azure AD token-based authentication.

<a name="Emulate" />

## Emulate prepare in PDO_SQLSRV driver

When `PDO::ATTR_EMULATE_PREPARES` is on for a prepared statement, the PDO_SQLSRV driver internally replaces the placeholders in a SQL query prepared by `PDO::prepare()` with parameters that are bounded with `PDOStatement::bindParam()`, and a complete SQL string with no placeholders left is sent to the database.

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


<a name="ICR" />

## Idle Connection Resiliency

Connection resiliency is the idea that a connection that is broken can be reestablished, within certain constraints. If a connection to Microsoft SQL Server fails, connection resiliency allows the client to automatically attempt to reestablish the connection. Connection resiliency is a property of the data source; only SQL Server 2014 and later and Azure SQL Database support connection resiliency.

Connection resiliency is implemented with two new connection keywords that can be added to connection strings: **`ConnectRetryCount`** and **`ConnectRetryInterval`**.

* **`ConnectRetryCount`** refers to the maximum number of times an attempt to reestablish a broken connection is made before giving up. This is an integer between 0 and 255 (inclusive). The default value is 1, i.e., a single attempt is made to reestablish a connection when broken. A value of 0 means that no reconnection will be attempted.
* **`ConnectRetryInterval`** refers to the time between attempts to reestablish a connection. This is an integer that varies from 1 second to 60 seconds (inclusive). The default is 1, but note that the application will attempt to reconnect immediately upon detecting a broken connection, and will then wait **`ConnectRetryInterval`** seconds before trying again. This keyword is ignored if **`ConnectRetryCount`** is equal to 0.

These new keywords are invoked exactly the same way that all other connection string keywords are invoked – by passing them as connection options to `sqlsrv_connect()` or when constructing a new connection in PDO. If **`ConnectRetryCount*ConnectRetryInterval`** is larger than **`LoginTimeout`**, then the client will cease attempting to connect once **`LoginTimeout`** is reached; otherwise, it will continue to try to reconnect until **`ConnectRetryCount`** is reached.

#### Remarks

Connection resiliency applies when the connection is idle. Failures that occur while executing a transaction, for example, will not trigger reconnection attempts – they will fail as would otherwise be expected. The following situations, known as non-recoverable session states, will not trigger reconnection attempts:

* Temporary tables
* Global and local cursors
* Transaction context and session level transaction locks
* Application locks
* EXECUTE AS/REVERT security context
* OLE automation handles
* Prepared XML handles
* Trace flags

#### Example

The following code connects to a database and executes a query. The connection is interrupted by killing the session and a new query is attempted using the broken connection. This example uses the [AdventureWorks](https://msdn.microsoft.com/en-us/library/ms124501(v=sql.100).aspx) sample database.

```php
<?php
// This function breaks the connection by determining its session ID and killing it.
// A separate connection is used to break the main connection because a session 
// cannot kill itself. The sleep() function ensures enough time has passed for KILL 
// to finish ending the session.
function BreakConnection( $conn, $conn_break )
{
    $stmt1 = sqlsrv_query( $conn, "SELECT @@SPID" );
    if ( sqlsrv_fetch( $stmt1 ) )
    {
        $spid=sqlsrv_get_field( $stmt1, 0 );
    }

    $stmt2 = sqlsrv_prepare( $conn_break, "KILL ".$spid );
    sqlsrv_execute( $stmt2 );
    sleep(1);
}

// Connect to the local server using Windows authentication and specify 
// AdventureWorks as the database in use. Specify values for 
// ConnectRetryCount and ConnectRetryInterval as well.
$databaseName = 'AdventureWorks2014';
$serverName = '(local)';
$connectionInfo = array( "Database"=>$databaseName, "ConnectRetryCount"=>10, "ConnectRetryInterval"=>10 );

$conn = sqlsrv_connect( $serverName, $connectionInfo );
if( $conn === false)  
{  
     echo "Could not connect.\n";  
     die( print_r( sqlsrv_errors(), true));  
}

// A separate connection that will be used to break the main connection $conn
$conn_break = sqlsrv_connect( $serverName, array( "Database"=>$databaseName) );

// Create a statement to retrieve the contents of a table
$stmt1 = sqlsrv_query( $conn, "SELECT * FROM HumanResources.Employee", 
                       array(), array( "Scrollable"=>"buffered" ) );
if( $stmt1 === false )
{
     echo "Error in statement 1.\n";
     die( print_r( sqlsrv_errors(), true ));
}
else
{
    echo "Statement 1 successful.\n";
    $rowcount = sqlsrv_num_rows( $stmt1 );
    echo $rowcount." rows in result set.\n";
}

// Now break the connection $conn
BreakConnection( $conn, $conn_break );

// Create another statement. The connection will be reestablished.
$stmt2 = sqlsrv_query( $conn, "SELECT * FROM HumanResources.Department", 
                       array(), array( "Scrollable"=>"buffered" ) );
if( $stmt2 === false )
{
     echo "Error in statement 2.\n";
     die( print_r( sqlsrv_errors(), true ));
}
else
{
    echo "Statement 2 successful.\n";
    $rowcount = sqlsrv_num_rows( $stmt2 );
    echo $rowcount." rows in result set.\n";
}

sqlsrv_close( $conn );
sqlsrv_close( $conn_break );
?>
```
Expected output:
```
Statement 1 successful.
290 rows in result set.
Statement 2 successful.
16 rows in result set.
```
In this example, if we had not specified a buffered cursor, the connection would not have been reestablished because there would have been an active server-side cursor and thus the connection would not have been idle when broken. However, in that case we could have called sqlsrv_free_stmt() before breaking the connection to vacate the cursor, and the connection would have been successfully reestablished.



<a name="sql_variant" />

## Querying sql_variant columns

**sql_variant** enables these database objects to support values of other data types. A column of type sql_variant may contain rows of different data types. For example, a column defined as sql_variant can store int, binary, and char values.

#### SQLSRV example

```php
<?php
$server = "ServerName";
$dbName = "DatabaseName";
$uid = 'yourUserName';
$pwd = 'yourPassword';

$options = array("Database"=>$dbName, "UID"=>$uid, "PWD"=>$pwd);
$conn = sqlsrv_connect($server, $options);
if( $conn === false ) {
	die( print_r( sqlsrv_errors(), true ));
}

$table_name = 'testTable';
$query = "CREATE TABLE $table_name ([c1_int] sql_variant, [c2_varchar] sql_variant)";

$stmt = sqlsrv_query($conn, $query);
if( $stmt === false ) {
	die( print_r( sqlsrv_errors(), true ));
}
sqlsrv_free_stmt($stmt);


$query = "INSERT INTO [$table_name] (c1_int, c2_varchar) VALUES (1, 'test_data')";
$stmt =  sqlsrv_query($conn, $query);
if( $stmt === false ) {
	die( print_r( sqlsrv_errors(), true ));
}
sqlsrv_free_stmt($stmt);

$query = "SELECT * FROM $table_name";
$stmt = sqlsrv_query($conn, $query);

if( sqlsrv_fetch( $stmt ) === false) {
     die( print_r( sqlsrv_errors(), true));
}

$col1 = sqlsrv_get_field( $stmt, 0);
echo "First field:  $col1 \n";

$col2 = sqlsrv_get_field( $stmt, 1);
echo "Second field:  $col2 \n";

sqlsrv_free_stmt($stmt);
sqlsrv_close($conn);

?>
```
Expected output

```
First field:  1
Second field:  test_data
```

#### PDO_SQLSRV example



<a name="pooling" />

## Connection pooling in Linux and Mac

A connection pool is a cache of database connections maintained so that the connections can be reused when future requests to the database are required. Connection pools are used to enhance the performance of executing commands on a database. Opening and maintaining a database connection for each user, especially requests made to a dynamic database-driven website application, is costly and wastes resources. In connection pooling, after a connection is created, it is placed in the pool and it is used over again so that a new connection does not have to be established. If all the connections are being used, a new connection is made and is added to the pool. Connection pooling also cuts down on the amount of time a user must wait to establish a connection to the database.

### Windows
**On Windows**, Connection Pooling is enabled by default in both SQLSRV and PDO_SQLSRV drivers. In addition, `ConnectionPooling` connection option allows users to disable or explicitly enable support for Connection Pooling by setting it to `false` or `true` accordingly.

### Linux and Mac
On **Linux** and **Mac** however, connection pooling is implemented differently because of the bugs in unixODBC. By default connection pooling is disabled. To enable, in odbcinst.ini, add `Pooling=Yes` to the `[ODBC]` section and a positive `CPTimeout` value to `[ODBC Driver 13 for SQL Server]` section. On Linux, minimally it should look like:
```
[ODBC]
Pooling=Yes

[ODBC Driver 13 for SQL Server]
Description=Microsoft ODBC Driver 13 for SQL Server
Driver=/opt/microsoft/msodbcsql/lib64/libmsodbcsql-13.1.so.3.0
UsageCount=1
CPTimeout=120
```
### Remarks
- All connections will be pooled if pooling is enabled in the odbcinst.ini file.This means, `ConnectionPooling` connection option has no effect. To disable pooling, in odbcinst.ini, set `Pooling=No` and reload the drivers.
- unixODBC 2.3.1 (Linux) and unixODBC 2.3.4 (Mac) might not return proper diagnostics information, such as error messages, warnings and informative messages. 
- SQLSRV and PDO_SQLSRV drivers might not be able to properly fetch long data (such as xml, binary) as string because of the bug in unixODBC mentioned above. Long data can be fetched as streams as a workaround. See the example below for SQLSRV.
```
<?php
// Connection options
$connectionInfo = array( "Database"=>"test", "UID"=>"username", "PWD"=>"password" );
	
$conn1 = sqlsrv_connect( "servername", $connectionInfo );

$longSample = str_repeat( "a",8500 );
$xml1 = 
'<ParentXMLTag>
  <ChildTag01>'.$longSample.'</ChildTag01>
</ParentXMLTag>';

//Create table and insert xml string into it
sqlsrv_query( $conn1, "CREATE TABLE xml_table (field xml)");
sqlsrv_query( $conn1, "INSERT into xml_table values ('$xml1')");

//retrieve the inserted xml
$column1 = getColumn( $conn1 );

//return the connection to the pool
sqlsrv_close( $conn1 );

//This connection is from the pool
$conn2 = sqlsrv_connect( "servername", $connectionInfo );
$column2 = getColumn( $conn2 );

sqlsrv_query( $conn2, "DROP TABLE xml_table" );
sqlsrv_close( $conn2 );
function getColumn( $conn )
{
	$tsql = "SELECT * from xml_table";
	$stmt = sqlsrv_query( $conn, $tsql );
	sqlsrv_fetch( $stmt );
	$column = sqlsrv_get_field( $stmt, 0, SQLSRV_PHPTYPE_STREAM( SQLSRV_ENC_CHAR ));
	//$column = sqlsrv_get_field( $stmt, 0, SQLSRV_PHPTYPE_STRING( SQLSRV_ENC_CHAR ));     This might fail on Linux and Mac
	sqlsrv_free_stmt( $stmt );
	return ( $column );
}
?>
```


<a name="TNIR" />

## Transparent NetworkIP Resolution (TNIR)

Transparent Network IP Resolution is a revision of the existing MultiSubnetFailover feature, available in PHP Driver for SQL Server 4.3, that affects the connection sequence of the driver in the case where the first resolved IP of the hostname does not respond and there are multiple IPs associated with the hostname. It interacts with MultiSubnetFailover to provide the following three connection sequences: 

1. TNIR Enabled & MultiSubnetFailover Disabled:  One IP is attempted, followed by all IPs in parallel
2. TNIR Enabled & MultiSubnetFailover Enabled:   All IPs are attempted in parallel
3. TNIR Disabled & MultiSubnetFailover Disabled: All IPs are attempted one after another
4. TNIR Disabled & MultiSubnetFailover Enabled:  All IPs are attempted in parallel

TNIR is enabled by default, and MultisubnetFailover is Disabled by default.

The TNIR connection keyword controls this setting at the connection-string level.

**Example: Turning both TNIR and MultisubnetFailover on**

```php
<?php
$serverName = "yourservername";
$username = "yourusername";
$password = "yourpassword";
$connectionString = "sqlsrv:Server=$serverName; TransparentNetworkIPResolution=Enabled; MultiSubnetFailover=true";
try {
    $conn = new PDO($connectionString, $username, $password, array(PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION));
    /* your code */
    // close the connection
    $conn = NULL;
}
catch(PDOException $e) {
    print_r($e->errorInfo);
}
?>
```

<a name="lastinsertid" />

## lastInsertID

Version 5.0 of the Microsoft PHP Drivers for SQL Server changes the behaviour of `PDO::lastInsertID` to be consistent with the behaviour outlined in the [PDO documentation](http://php.net/manual/en/pdo.lastinsertid.php). `PDO::lastInsertID` returns the ID of the last inserted sequence or row, and accepts an optional string `$name` as its only parameter:
```
public string PDO::lastInsertId ([ string $name = NULL ] )
```
The `$name` argument is the identifier of the sequence object for which the ID is returned. 

Before version 5.0 of the drivers, the behaviour was as follows. The `$name` argument was treated as a table name and not a sequence name. Therefore, passing a sequence object to `lastInsertID` produced no output. Passing a table name produced the last inserted ID for that table.

The behaviour in version 5.0 of the drivers is as follows. If the `$name` argument is the name of a sequence object, the ID of the last inserted sequence element is returned.  If `$name` is not supplied, the ID of the last row inserted into the database is returned. If the name of a table is supplied, `lastInsertID` returns an empty string.  

Note that sequences are supported only on SQL Server 2012 and above.

The following example shows how `lastInsertID` works:

```
<?php
$server = "myserver";
$databaseName = "mydatabase";
$uid = "myusername";
$pwd = "mypasword";

try{
    $database = "tempdb";
    $conn = new PDO("sqlsrv:Server=$server;Database=$databaseName", $uid, $pwd);
    
    // One sequence, two tables
    $tableName1 = 'seqtable1';
    $tableName2 = 'seqtable2';
    $sequenceName = 'sequence1';

    $stmt = $conn->query("IF OBJECT_ID('$sequenceName', 'SO') IS NOT NULL DROP SEQUENCE $sequenceName");
    $sql = "CREATE TABLE $tableName1 (seqnum INTEGER NOT NULL PRIMARY KEY, SomeNumber INT)";
    $stmt = $conn->query($sql);
    $sql = "CREATE TABLE $tableName2 (ID INT IDENTITY(1,2), SomeValue char(10))";
    $stmt = $conn->query($sql);

    $sql = "CREATE SEQUENCE $sequenceName AS INTEGER START WITH 1 INCREMENT BY 1 MINVALUE 1 MAXVALUE 100 CYCLE";
    $stmt = $conn->query($sql);

    $ret = $conn->exec("INSERT INTO $tableName1 VALUES( NEXT VALUE FOR $sequenceName, 20 )");
    $ret = $conn->exec("INSERT INTO $tableName1 VALUES( NEXT VALUE FOR $sequenceName, 40 )");
    $ret = $conn->exec("INSERT INTO $tableName1 VALUES( NEXT VALUE FOR $sequenceName, 60 )");
    $ret = $conn->exec("INSERT INTO $tableName2 VALUES( '20' )");
    
    // return the last sequence number is sequence name is provided
    $lastSeq1 = $conn->lastInsertId($sequenceName);
    
    // defaults to $tableName2 -- because it returns the last inserted id value
    $lastRow = $conn->lastInsertId();
        
    // providing a table name in lastInsertId should return an empty string
    $lastSeq2 = $conn->lastInsertId($tableName2);
    
    echo "Last sequence number = $lastSeq1\n";
    echo "Last inserted ID     = $lastRow\n";
    echo "Last inserted ID when a table name is supplied = $lastSeq2\n";

    // One table, two sequences    
    $tableName = 'seqtable';
    $sequence1 = 'sequence1';
    $sequence2 = 'sequenceNeg1';
    $stmt = $conn->query("IF OBJECT_ID('$sequence1', 'SO') IS NOT NULL DROP SEQUENCE $sequence1");
    $stmt = $conn->query("IF OBJECT_ID('$sequence2', 'SO') IS NOT NULL DROP SEQUENCE $sequence2");
    $sql = "CREATE TABLE $tableName (ID INT IDENTITY(1,1), SeqNumInc INTEGER NOT NULL PRIMARY KEY, SomeNumber INT)";
    $stmt = $conn->query($sql);
    $sql = "CREATE SEQUENCE $sequence1 AS INTEGER START WITH 1 INCREMENT BY 1 MINVALUE 1 MAXVALUE 100";
    $stmt = $conn->query($sql);

    $sql = "CREATE SEQUENCE $sequence2 AS INTEGER START WITH 200 INCREMENT BY -1 MINVALUE 101 MAXVALUE 200";
    $stmt = $conn->query($sql);
    $ret = $conn->exec("INSERT INTO $tableName VALUES( NEXT VALUE FOR $sequence1, 20 )");
    $ret = $conn->exec("INSERT INTO $tableName VALUES( NEXT VALUE FOR $sequence2, 180 )");
    $ret = $conn->exec("INSERT INTO $tableName VALUES( NEXT VALUE FOR $sequence1, 40 )");
    $ret = $conn->exec("INSERT INTO $tableName VALUES( NEXT VALUE FOR $sequence2, 160 )");
    $ret = $conn->exec("INSERT INTO $tableName VALUES( NEXT VALUE FOR $sequence1, 60 )");
    $ret = $conn->exec("INSERT INTO $tableName VALUES( NEXT VALUE FOR $sequence2, 140 )");
    
    // return the last sequence number of 'sequence1'
    $lastSeq1 = $conn->lastInsertId($sequence1);

    // return the last sequence number of 'sequenceNeg1'
    $lastSeq2 = $conn->lastInsertId($sequence2);

    // providing a table name in lastInsertId should return an empty string
    $lastSeq3 = $conn->lastInsertId($tableName);
    
    echo "Last sequence number of sequence1    = $lastSeq1\n";
    echo "Last sequence number of sequenceNeg1 = $lastSeq2\n";
    echo "Last sequence number when a table name is supplied = $lastSeq3\n";

    $stmt = $conn->query("DROP TABLE $tableName1");
    $stmt = $conn->query("DROP TABLE $tableName2");
    $stmt = $conn->query("DROP SEQUENCE $sequenceName");
    $stmt = $conn->query("DROP TABLE $tableName");
    $stmt = $conn->query("DROP SEQUENCE $sequence1");
    $stmt = $conn->query("DROP SEQUENCE $sequence2");
    $stmt = null;
    
    $conn = null;
}
    catch (Exception $e){
    echo "Exception $e\n";
}
   
?>
```
Expected output:
```
Last sequence number = 3
Last inserted ID     = 1
Last inserted ID when a table name is supplied =

Last sequence number of sequence1    = 3
Last sequence number of sequenceNeg1 = 198
Last sequence number when a table name is supplied = 

```

<a name="alwaysencrypted" />

## Using Always Encrypted with the PHP driver

Always Encrypted allows client application to encrypt data and never reveal the encryption keys or data to the SQL Server. For more information see [Always Encrypted](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine).

### Prerequisites
* Configure Always Encrypted in your database. Follow the directions in [Getting Started with Always Encrypted](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine#getting-started-with-always-encrypted) to configure Always Encrypted in your database. 
* A keystore that houses the master and column encryption keys is required. Currently the PHP drivers support the [Windows Certificate Store](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/create-and-store-column-master-keys-always-encrypted) or [Azure Key Vault](https://docs.microsoft.com/en-us/sql/connect/odbc/custom-keystore-providers). Always Encrypted is supported on Windows, Linux, and macOS through Azure Key Vault.
* MSODBC driver 17, available [here](https://www.microsoft.com/en-us/download/details.aspx?id=56567).

### Enabling Always Encrypted in a PHP Application

If you are using Windows Certificate Store, provide the connection keyword `ColumnEncryption`.

SQLSRV:
```
$connectionInfo = array( "Database"=>$databaseName, "UID"=>$uid, "PWD"=>$pwd, "ColumnEncryption"=>'Enabled' );
$conn = sqlsrv_connect( $server, $connectionInfo );
```
PDO_SQLSRV:
```
$connectionInfo = "Database = $databaseName; ColumnEncryption = Enabled; ";
$conn = new PDO( "sqlsrv:server = $server ; $connectionInfo", $uid, $pwd );
```

If you are using Azure Key Vault, see the [[section on Azure Key Vault|Features#akv]] below.

### Data Insertion

To insert data into an encrypted column, a parameterized query must be used. Parameters can be bound using the SQLSRV and the PDO_SQLSRV driver.

SQLSRV
```
$insertSql = "INSERT INTO Table1 (col1, col2) VALUES (?, ?)";
$stmt = sqlsrv_prepare( $conn, $insertSql, array( 123, "string data in column 2" ));
sqlsrv_execute( $stmt );
```
PDO_SQLSRV
```
$insertSql = "INSERT INTO Table1 (col1, col2) VALUES (?, ?)";
$stmt = $conn->prepare( $insertSql );
$intcol = 123;
$varcharcol = "string data in column 2";
$stmt->bindParam( 1, $intcol );
$stmt->bindParam( 2, $varcharcol );
$stmt->execute();
```
See more information about binding parameters in [Always Encrypted: Bind Parameter](https://github.com/Microsoft/msphpsql/wiki/Features#aebindparam).

### Fetching Data

When fetching data using the SQLSRV or the PDO_SQLSRV driver, user does not need to do anything different from the usual column encryption disabled connection.


<a name="aebindparam" />

## Always Encrypted: Bind Parameter

The current AlwaysEncrypted branch of the Microsoft/msphpsql repository contains source code that supports basic CRUD functionalities for [Always Encrypted](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine). One critical difference in performing SQL commands on encrypted columns is that parameterized query **must** be used. Another critical difference is a lot of datatypes conversions that used to be supported are not supported anymore.

### Binding Parameter in SQLSRV Driver

In the SQLSRV driver, parameters can be bound in [`sqlsrv_query`](https://docs.microsoft.com/en-us/sql/connect/php/sqlsrv-query) or [`sqlsrv_prepare`](https://docs.microsoft.com/en-us/sql/connect/php/sqlsrv-prepare). If the user decides to use `sqlsrv_prepare` for binding parameters, the user is not required to provide the `sqlType`. The SQLSRV driver derive the `sqlType` for each parameter behind the scene.

```
$stmt = sqlsrv_prepare( $conn, 'INSERT INTO Table1 (int_column, date_column) VALUES (?, ?)',
                        array( array( 100, SQLSRV_PARAM_IN ), array( '2002-11-28', SQLSRV_PARAM_IN )));
sqlsrv_execute( $stmt );
```

On the other hand, if the user decides to use `sqlsrv_query` for binding parameter, the user **must** provide the [`sqlType`](https://docs.microsoft.com/en-us/sql/connect/php/constants-microsoft-drivers-for-php-for-sql-server#sqlsrv-driver-constants) that is **identical** to the column datatype. This is because there is no way for the SQLSRV driver to derive the `sqlType` for the user on a non-prepared statement. 

```
$stmt = sqlsrv_query( $conn, 'INSERT INTO Table1 (int_column, date_column) VALUES (?, ?)',                           
                      array( array( 100, SQLSRV_PARAM_IN, null, SQLSRV_SQLTYPE_INT), 
                             array( '2002-11-28', SQLSRV_PARAM_IN, null, SQLSRV_SQLTYPE_DATE )));
```

If the user attempt to bind parameter with `sqlsrv_query` without specifying the `sqltype`, the SQLSRV driver will return an error asking the user to provide the `sqlType`.

```
$stmt = sqlsrv_query( $conn, 'INSERT INTO Table1 (int_column, date_column) VALUES (?, ?)',                           
                      array( array( 100, SQLSRV_PARAM_IN ), array( '2002-11-28', SQLSRV_PARAM_IN )));
if( $stmt === false )
{
    echo "Failed to without specifying the sqlType.\n";
    print_r( sqlsrv_errors() );    // Must return sqltype error
}
else
{
    echo "Insertion successful.\n";
}
```

### Binding Parameter in PDO_SQLSRV Driver

In the PDO_SQLSRV driver, parameters can be bound individually using [`PDOStatement::bindParam`](https://docs.microsoft.com/en-us/sql/connect/php/pdostatement-bindparam) or bound altogether using [`PDOStatement::Execute`](https://docs.microsoft.com/en-us/sql/connect/php/pdostatement-execute). Unlike the SQLSRV driver, both options require a prepared statement and the PDO_SQLSRV driver can derive the `sqlType` for the user. Note that the `PDO::PARAM_` type only affects how the input is interpreted on the PHP side, it is not related to the `sqlType`.

```
$stmt = $conn->prepare( 'INSERT INTO Table1 (int_column, date_column) VALUES (?, ?)' );

$row1_int = 100;
$row1_date = '2002-11-28';
$stmt->bindParam( 1, $row1_int );
$stmt->bindParam( 2, $row1_date );
$stmt->execute();

$row2 = array( 200, '2001-05-29' );
$stmt->execute( $row2 );
```

When preparing a statement using `PDO::prepare`, user can set `PDO::SQLSRV_ATTR_DIRECT_QUERY` to true. When this attribute is set to true, the behaviour becomes similar to `sqlsrv_query` (i.e., the statement is not prepare, it is directed executed, and the PDO_SQLSRV driver cannot derive the `sqlType`). Unlike `sqlsrv_query` however, `PDO::prepare` does not have an option to let the user provide a `sqlType`. Thus `PDO::SQLSRV_ATTR_DIRECT_QUERY` is not supported for Column Encryption enabled connection.

Note that binding parameters in a batch of Transact-SQL statements is not supported.

<a name="aelimitation" />

## Always Encrypted: Limitations

The following lists are limitations in SQL Server and the SQLSRV and PDO_SQLSRV drivers regarding Always Encrypted.

### SQLSRV and PDO_SQLSRV
* Scrollable cursor
* non-UTF8 locales in Linux and macOS

### SQLSRV
* `sqlsrv_query` for binding parameters without specifying the sqltype
* binding parameters in a batch of SQL statements with `sqlsrv_prepare`

### PDO_SQLSRV
* `PDO::SQLSRV_ATTR_DIRECT_QUERY` statement attribute specified in a parameterized query
* `PDO::ATTR_EMULATE_PREPARE` statement attribute specified in a parameterized query
* binding parameters in a batch of SQL statements

### Data Types
* money
* smallmoney
* text
* ntext
* xml
* image
* sql_variant

### SQL Commands
* arithmetic operations
* pattern matching operations (e.g., LIKE operator)
* greater/less than
* ORDER BY
* CLUSTERED INDEX on randomized encrypted columns
* SPARSE column set
* parameters in the SELECT list

<a name="driverConnOption" />

## Optional "Driver" connection option

SQLSRV and PDO_SQLSRV rely on Microsoft ODBC Driver for SQL Server to communicate with SQL Server. 

By default, a connection is established using ODBC Driver 13 for SQL Server. If version 13 is not installed on the client machine, SQLSRV drivers attempt to connect to ODBC Driver 11 for SQL Server. If version 11 is not installed, then the last attempt is ODBC Driver 17 for SQL Server, and upon failure the exception "This extension requires the Microsoft ODBC Driver for SQL Server." is thrown.

If you already know which ODBC Driver is installed on your machine, you can set the "Driver" option as below.

SQLSRV: 
```
$connectionOptions = array("Database"=>$database,"UID"=>$userName, "PWD"=>$userPassword, "Driver"=>"ODBC Driver 17 for SQL Server");
$conn = sqlsrv_connect($server, $connectionOptions);
```
PDO_SQLSRV:

```
 $connectionOptions = "Driver = ODBC Driver 17 for SQL Server";
 $conn = new PDO( "sqlsrv:server = $server ; $connectionOptions", $uid, $pwd );
```

Note that valid values are "ODBC Driver 17 for SQL Server", "ODBC Driver 13 for SQL Server", and "ODBC Driver 11 for SQL Server".

<a name="decimalParams" />

## Binding Decimals as Parameters

Both SQLSRV and PDO_SQLSRV support binding decimals as parameters (see the examples in [sqlsrv_query](https://docs.microsoft.com/en-us/sql/connect/php/sqlsrv-query) and [PDOStatement::bindParam](https://docs.microsoft.com/en-us/sql/connect/php/pdostatement-bindparam)).

However, PHP has warned that floating point numbers have [limited precision](http://php.net/manual/en/language.types.float.php). To illustrate, see the following scenario:

```
<?php

$number = 999999999999.99999;
printf("%f", $number);
echo PHP_EOL;

$number = 9223372036854.80000;
printf("%f", $number);
echo PHP_EOL;
?>
```

The output is 

```
1000000000000.000000
9223372036854.800781
```

Therefore, to ensure that the accuracy is preserved when binding decimals as parameters, it is recommended to use strings as inputs. Below are some examples: 

### PDO_SQLSRV
```
$input = 9223372036854.80000;
$stmt = $conn->prepare("INSERT INTO $tbname (col) VALUES (?)");
// by default it is PDO::PARAM_STR, rounding of the input value 
// occurs if PDO::PARAM_INT is specified
$stmt->bindParam(1, $input);    
$stmt->execute();
```

### SQLSRV
```
$input = "9223372036854.80000";
$params = array($input);
$stmt = sqlsrv_prepare($conn, "INSERT INTO $tbname (col) VALUES (?)", $params);
sqlsrv_execute($stmt);
```

The above suggestion applies to [decimal and numeric](https://docs.microsoft.com/en-us/sql/t-sql/data-types/decimal-and-numeric-transact-sql) data types in SQL Server.

<a name="akv" />

## Using Azure Key Vault for Column Encryption

You can use Azure Key Vault (AKV) to store the master and column encryption keys required for Always Encrypted functionality to work. With AKV, Always Encrypted is supported on Windows, Linux, and macOS. To get started with AKV, see the [documentation](https://docs.microsoft.com/en-us/azure/key-vault/key-vault-get-started). To connect to AKV from a PHP script, you can use the credentials for an Azure account consisting of either an Azure Active Directory username and password, or an application client ID and client secret. The encryption keys can be easily created in SQL Server Management Studio or using PowerShell; details [here](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/create-and-store-column-master-keys-always-encrypted?view=sql-server-2017#creating-column-master-keys-in-azure-key-vault). Support for AKV is provided by the underlying ODBC Driver (version 17 is required), as detailed [here](https://docs.microsoft.com/en-us/sql/connect/odbc/using-always-encrypted-with-the-odbc-driver?view=sql-server-2017#working-with-column-master-key-stores).

To use AKV from a PHP script, the following keywords are *all* required:
* **KeyStoreAuthentication**: specifies the kind of credentials used to connect to the vault. This keyword can take one of two possible values: **`KeyVaultPassword`** or **`KeyVaultClientSecret`**. If it is set to **`KeyVaultPassword`**, then you must connect with a username/password combination. If it is set to **`KeyVaultClientSecret`**, then you must connect using an application client ID/client secret combination. These values are case-insensitive.
* **KeyStorePrincipalId**: specifies the name to connect with. If **KeyStoreAuthentication** is set to **`KeyVaultPassword`**, then **KeyStorePrincipalId** must be an Active Directory username. If **KeyStoreAuthentication** is set to **`KeyVaultClientSecret`**, then **KeyStorePrincipalId** must be an application client ID.
* **KeyStoreSecret**: specifies the secret used by the connecting account. If **KeyStoreAuthentication** is set to **`KeyVaultPassword`**, then **KeyStoreSecret** must be the password associated with the username. If **KeyStoreAuthentication** is set to **`KeyVaultClientSecret`**, then **KeyStoreSecret** must be the client secret associated with the application client ID.

In addition, **ColumnEncryption** must be set to **enabled** (this is case-insensitive). These keywords must be added to the connection options as any other keywords. If none of the three AKV-related keywords are present but **ColumnEncryption** is set to **enabled**, then the driver defaults to using the Windows Certificate Store instead (provided you are running on Windows).

SQLSRV:
```
$connectionInfo = array("Database"=>$databaseName, 
                        "UID"=>$uid, 
                        "PWD"=>$pwd, 
                        "ColumnEncryption"=>"enabled", 
                        "KeyStoreAuthentication"=>"KeyVaultPassword", 
                        "KeyStorePrincipalId"=>$AzureADUsername, 
                        "KeyStoreSecret"=>$AzureADPassword );
$conn = sqlsrv_connect($server, $connectionInfo);
```
or
```
$connectionInfo = array("Database"=>$databaseName, 
                        "UID"=>$uid, 
                        "PWD"=>$pwd, 
                        "ColumnEncryption"=>"enabled", 
                        "KeyStoreAuthentication"=>"KeyVaultClientSecret", 
                        "KeyStorePrincipalId"=>$applicationClientID, 
                        "KeyStoreSecret"=>$applicationClientSecret);
$conn = sqlsrv_connect($server, $connectionInfo);
```
PDO_SQLSRV:
```
$connectionInfo = "Database = $databaseName; 
                   ColumnEncryption = enabled; 
                   KeyStoreAuthentication = KeyVaultPassword; 
                   KeyStorePrincipalId = $AzureADUsername; 
                   KeyStoreSecret = $AzureADPassword; ";
$conn = new PDO("sqlsrv:server = $server; $connectionInfo", $uid, $pwd);
```
or
```
$connectionInfo = "Database = $databaseName; 
                   ColumnEncryption = enabled; 
                   KeyStoreAuthentication = KeyVaultClientSecret; 
                   KeyStorePrincipalId = $applicationClientID; 
                   KeyStoreSecret = $applicationClientSecret; ";
$conn = new PDO("sqlsrv:server = $server; $connectionInfo", $uid, $pwd);
```
