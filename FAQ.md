## Contents
* <a href="#AzureAD">Azure Active Directory</a>
* <a href="#Emulate">Emulate prepare in PDO_SQLSRV driver</a>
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

<a name="AzureAD" />

## Azure Active Directory

blah blah blah


<a name="Emulate" />

## Emulate prepare in PDO_SQLSRV driver

When asdf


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

