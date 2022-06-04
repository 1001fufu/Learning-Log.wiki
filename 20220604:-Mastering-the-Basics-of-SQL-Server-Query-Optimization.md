Url: https://www.udemy.com/course/mastering-the-basics-of-sql-server-query-optimization/learn/lecture/4360922#reviews

Parse -> bind -> optimization -> execution
![image](https://user-images.githubusercontent.com/19759637/171997219-c1b088eb-448c-427d-a2af-e0a03e89f7ee.png)

Scan & Seek:
Anatomy of execution plan:
Nested loop (inner join) -> seek
Hash map (inner join) -> scan

a table without cluster index: heap vs a table with cluster index
* select * from table (no primary key -> no cluster index) -> table scan
* select * from table (primary key ->    cluster index) -> cluster index scan
* select * from table where primary_key = $$  -> cluster index seek
* select * from table where other non-cluster index fields = $$  -> non-cluster index seek
* select other_fields from table where other_fields = $$ -> index seek + key lookup (inefficient)

hash join & hash aggregate
Now, the query optimizer might choose a Hashmat aggregate for big tables where the data is not sorted.

DISTINCT:
A query using the distinct keyword can be implemented by a 
* stream aggregate 
* or hash AGGREGATE
* or distinct sort operator

Now, the distinct sort operators used to both remove the duplicates and sought its input.

If an index to provide sort of data is available, the optimizer can use that stream aggregate operator.
If no index is available, SQL Server can introduce a distinct sort operator or a hash aggregate operator.
