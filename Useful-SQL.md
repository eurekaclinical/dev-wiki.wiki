# Track rollback progress:

## Oracle
As a DBA user, execute:
```
SELECT USED_UBLK FROM V$TRANSACTION;
```

# Diff two tables with identical columns

## Oracle
```
with
	query_1 as (select ...),
	query_2 as (select ...)
 
	(
	select * from query_1
		minus
	select * from query_2
 	) union all (
	select * from query_2
		minus
	select * from query_1
	);
```