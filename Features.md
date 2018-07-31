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

Please check the online docs for [Azure AD](https://docs.microsoft.com/en-us/sql/connect/php/azure-active-directory?view=sql-server-2017).

<a name="Emulate" />

## Emulate prepare in PDO_SQLSRV driver

When `PDO::ATTR_EMULATE_PREPARES` is on for a prepared statement, the PDO_SQLSRV driver internally replaces the placeholders in a SQL query prepared by `PDO::prepare()` with parameters that are bounded with `PDOStatement::bindParam()`, and a complete SQL string with no placeholders left is sent to the database.

Please check the online docs for details and an example of how to use [Emulate Prepare](https://docs.microsoft.com/en-us/sql/connect/php/pdo-prepare?view=sql-server-2017)

<a name="ICR" />

## Idle Connection Resiliency

Connection resiliency is the idea that a connection that is broken can be reestablished, within certain constraints. If a connection to Microsoft SQL Server fails, connection resiliency allows the client to automatically attempt to reestablish the connection. Connection resiliency is a property of the data source; only SQL Server 2014 and later and Azure SQL Database support connection resiliency.

Please check the online docs for [Connection resiliency](https://docs.microsoft.com/en-us/sql/connect/php/connection-resiliency?view=sql-server-2017).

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
- All connections will be pooled if pooling is enabled in the odbcinst.ini file. This means, `ConnectionPooling` connection option has no effect. To disable pooling, in odbcinst.ini, set `Pooling=No` and reload the drivers.
- unixODBC 2.3.1 (Linux) and unixODBC 2.3.4 (Mac) might not return proper diagnostic information, such as error messages, warnings and informative messages. 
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

Transparent Network IP Resolution is a revision of the existing MultiSubnetFailover feature that affects the connection sequence of the driver in the case where the first resolved IP of the hostname does not respond and there are multiple IPs associated with the hostname. It interacts with MultiSubnetFailover to provide different connection sequences.

For details, please check online docs about [Transparent Network IP Resolution (TNIR)](https://docs.microsoft.com/en-us/sql/connect/php/php-driver-for-sql-server-support-for-high-availability-disaster-recovery?view=sql-server-2017#transparent-network-ip-resolution-tnir)

<a name="lastinsertid" />

## lastInsertID

Version 5.0 of the Microsoft PHP Drivers for SQL Server changes the behaviour of `PDO::lastInsertID` to be consistent with the behaviour outlined in the [PDO documentation](http://php.net/manual/en/pdo.lastinsertid.php). `PDO::lastInsertID` returns the ID of the last inserted sequence or row, and accepts an optional string `$name` as its only parameter:
```
public string PDO::lastInsertId ([ string $name = NULL ] )
```
The `$name` argument is the identifier of the sequence object for which the ID is returned. 

Before version 5.0 of the drivers, the behaviour was as follows. The `$name` argument was treated as a table name and not a sequence name. Therefore, passing a sequence object to `lastInsertID` produced no output. Passing a table name produced the last inserted ID for that table.

For more information and an example, please check [PDO::lastInsertId](https://docs.microsoft.com/en-us/sql/connect/php/pdo-lastinsertid?view=sql-server-2017)

<a name="alwaysencrypted" />

## Using Always Encrypted with the PHP driver

Always Encrypted allows client application to encrypt data and never reveal the encryption keys or data to the SQL Server. For more information see [Always Encrypted](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine).

### Prerequisites
* Configure Always Encrypted in your database. Follow the directions in [Getting Started with Always Encrypted](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine#getting-started-with-always-encrypted) to configure Always Encrypted in your database. 
* A keystore that houses the master and column encryption keys is required. Currently the PHP drivers support the [Windows Certificate Store](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/create-and-store-column-master-keys-always-encrypted) or [Azure Key Vault](https://docs.microsoft.com/en-us/sql/connect/odbc/custom-keystore-providers). Always Encrypted is supported on Windows, Linux, and macOS through Azure Key Vault.
* MSODBC driver 17, available [here](https://www.microsoft.com/en-us/download/details.aspx?id=56567).

For details, please check the online docs [Using Always Encrypted with the PHP Drivers for SQL Server](https://docs.microsoft.com/en-us/sql/connect/php/using-always-encrypted-php-drivers?view=sql-server-2017).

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
if( $stmt === false ) {
    echo "Failed to without specifying the sqlType.\n";
    print_r( sqlsrv_errors() );    // Must return sqltype error
} else {
    echo "Insertion successful.\n";
}
```

<a name="aebindparam" />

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

For the lists of limitations in SQL Server and the SQLSRV and PDO_SQLSRV drivers regarding Always Encrypted, please check online docs [here](https://docs.microsoft.com/en-us/sql/connect/php/using-always-encrypted-php-drivers?view=sql-server-2017#limitations-of-the-php-drivers-when-using-always-encrypted).

<a name="driverConnOption" />

## Optional "Driver" connection option

SQLSRV and PDO_SQLSRV rely on Microsoft ODBC Driver for SQL Server to communicate with SQL Server. If you want to specify which ODBC Driver to use, you can set the "Driver" option with these possible values are:

ODBC Driver 17 for SQL Server
ODBC Driver 13 for SQL Server
ODBC Driver 11 for SQL Server (Windows only).

By default, when the Driver keyword is not specified, the Microsoft Drivers for PHP for SQL Server attempt to find the supported Microsoft ODBC driver(s) in the system, starting with the latest version of ODBC and so on. If none found, the exception "This extension requires the Microsoft ODBC Driver for SQL Server." is thrown.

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

To use AKV from a PHP script, please check the online docs [Using Azure Key Vault](https://docs.microsoft.com/en-us/sql/connect/php/using-always-encrypted-php-drivers?view=sql-server-2017#using-azure-key-vault). 