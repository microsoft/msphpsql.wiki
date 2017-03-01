
***
MARS is a feature that works with SQL Server to allow the execution of multiple batches on a single connection. When MARS is enabled for use with SQL Server, each command object used adds a session to the connection. MARS is enabled by default in both SQLSRV and PDO_SQLSRV drivers. In addition, `MultipleActiveResultSets` keyword in the connection string allows users to disable or explicitly enable support for MARS by setting it to `0` or `1` accordingly. 
***


### Potential drawbacks of MARS

* There can be some performance drop when MARS is enabled. Existing code optimized to run in the non-MARS world may show a performance dip when run un-modified with MARS. Default result sets make very efficient use of network resources and adding the MARS capability incurs some additional network overhead. See [#189](https://github.com/Microsoft/msphpsql/issues/189).
* Loopback linked servers can't be used in a distributed transaction if MARS is enabled. See [#266](https://github.com/Microsoft/msphpsql/issues/266).
More information: http://msdn.microsoft.com/en-us/library/ms188716(SQL.105).aspx