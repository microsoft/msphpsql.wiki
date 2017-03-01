
MARS is enabled by default in both SQLSRV and PDO_SQLSRV drivers. 

### Potential drawbacks of MARS

* There can really be some performance drop when MARS is enabled. Existing code optimized to run in the non-MARS world may show a performance dip when run un-modified with MARS. Default result sets make very efficient use of network resources and adding the MARS capability incurs some additional network overhead. See [#189](https://github.com/Microsoft/msphpsql/issues/189).
* Loopback linked servers can't be used in a distributed transaction if MARS is enabled. See [#266](https://github.com/Microsoft/msphpsql/issues/266).
More information: http://msdn.microsoft.com/en-us/library/ms188716(SQL.105).aspx