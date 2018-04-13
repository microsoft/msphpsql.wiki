## Contents
* <a href="#troubleshoot-connection-issues">How to troubleshoot connection issues</a>
* <a href="#msodbcsql-versions">What is the default version for Microsoft ODBC Driver for SQL Server</a>
* <a href="#ICR">Idle Connection Resiliency</a>
* <a href="#sql_variant">Querying sql_variant columns</a>
* <a href="#pooling">Connection pooling in Linux and Mac</a>
* <a href="#lastinsertid">lastInsertID</a>
* <a href="#alwaysencrypted">Using Always Encrypted with the PHP driver 5.1.0-preview for SQL Server</a>
* <a href="#aebindparam">Always Encrypted: Bind Parameter</a>
* <a href="#aelimitation">Always Encrypted: Limitations</a>
* <a href="#driverConnOption">Optional "Driver" Connection option</a>
* <a href="#decimalParams">Binding Decimals as Parameters</a>

## 

<a name="troubleshoot-connection-issues" />

## How to troubleshoot connection issues

Most connection issues are due to the Microsoft ODBC for SQL Server Driver not being installed properly. You can verify your installation using the unixODBC tools to make sure you can connect to the Microsoft SQL server with the ODBC driver independent of the PHP driver.

Use the odbcinst tool to check the path of ODBC configuration files:
```
[~]$ odbcinst -j
unixODBC 2.3.1
DRIVERS............: /etc/odbcinst.ini
SYSTEM DATA SOURCES: /etc/odbc.ini
FILE DATA SOURCES..: /etc/ODBCDataSources
USER DATA SOURCES..: /home/user/.odbc.ini
SQLULEN Size.......: 8
SQLLEN Size........: 8
SQLSETPOSIROW Size.: 8
```
Verify ODBC Driver entry in odbcinst.ini:
```
[ODBC Driver 13 for SQL Server]
Description=Microsoft ODBC Driver 13 for SQL Server
Driver=/opt/microsoft/msodbcsql/lib64/libmsodbcsql-13.1.so.9.2
UsageCount=1

[~]$ ls -l /opt/microsoft/msodbcsql/lib64/libmsodbcsql-13.1.so.9.2
-rwxr-xr-x. 1 root root 16463370 Jan  3 09:38 /opt/microsoft/msodbcsql/lib64/libmsodbcsql-13.1.so.9.2
```
Define a test DSN in odbc.ini:
```
[MSSQLTest]
Driver = ODBC Driver 13 for SQL Server
Server = tcp:sqlserver.mydomain.com
```
Verify connection using isql:
```
[~]$ isql -v MSSQLTest uid password
+---------------------------------------+
| Connected!                            |
|                                       |
| sql-statement                         |
| help [tablename]                      |
| quit                                  |
|                                       |
+---------------------------------------+
SQL> 
```

<a name="msodbcsql-versions" />

## What is the default version for Microsoft ODBC Driver for SQL Server

Current default version for Microsoft ODBC for SQL Server Driver is 13.1. i.e. if you install msodbcsql without providing a version number then the default version 13.1 will be installed. If you want to install the latest version 17 then you must specify msodbcsql17.


<a name="ICR" />

## Idle Connection Resiliency

Connection resiliency.


<a name="sql_variant" />

## Querying sql_variant columns

**sql_variant** 


<a name="pooling" />

## Connection pooling in Linux and Mac

A connection pool 

<a name="TNIR" />

## Transparent NetworkIP Resolution (TNIR)

Transparent Network IP Resolution 
<a name="lastinsertid" />

## lastInsertID

Version 5.0 of the Microsoft PHP Drivers for SQL Server changes the behaviour of `PDO::lastInsertID` to be consistent with the behaviour outlined in the [PDO documentation](http://php.net/manual/en/pdo.lastinsertid.php). `PDO::lastInsertID` returns the ID of the last inserted sequence or row, and accepts an optional string `$name` as its only parameter:


<a name="alwaysencrypted" />

## Using Always Encrypted with the PHP driver 5.1.0-preview for SQL Server

Always Encrypted 
<a name="driverConnOption" />

## Optional "Driver" connection option

SQLSRV and PDO_SQLSRV rely on Microsoft ODBC Driver for SQL Server to communicate with SQL Server. 


<a name="decimalParams" />

## Binding Decimals as Parameters

Both SQLSRV and PDO_SQLSRV support binding decimals as parameters (see the examples in [sqlsrv_query](https://docs.microsoft.com/en-us/sql/connect/php/sqlsrv-query) and [PDOStatement::bindParam](https://docs.microsoft.com/en-us/sql/connect/php/pdostatement-bindparam)).

