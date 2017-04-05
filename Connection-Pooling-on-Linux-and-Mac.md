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
