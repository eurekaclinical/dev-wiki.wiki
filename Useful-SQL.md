#How to track rollback progress:

##Oracle
As a DBA user, execute:
```
SELECT USED_UBLK FROM V$TRANSACTION;
```