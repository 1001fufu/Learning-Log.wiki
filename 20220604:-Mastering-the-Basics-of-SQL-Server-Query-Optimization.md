Url: https://www.udemy.com/course/mastering-the-basics-of-sql-server-query-optimization/learn/lecture/4360922#reviews

Parse -> bind -> optimization -> execution
![image](https://user-images.githubusercontent.com/19759637/171997219-c1b088eb-448c-427d-a2af-e0a03e89f7ee.png)

# Scan & Seek:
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

# DISTINCT:
A query using the distinct keyword can be implemented by a 
* stream aggregate 
* or hash AGGREGATE
* or distinct sort operator

Now, the distinct sort operators used to both remove the duplicates and sought its input.

If an index to provide sort of data is available, the optimizer can use that stream aggregate operator.
If no index is available, SQL Server can introduce a distinct sort operator or a hash aggregate operator.

# Join
SQL Server uses three operators to implement logical joins 
* the nested loop, 
* the merge, 
* the hash.

## Join (Nested loop):
The input shown at the top and a nested loop joint plan is known as the **outer input**, and the one at the bottom is the **inner input**.

The algorithm for a nested loop joint is very simple, 
* the operator used to access the outer input is executed only once 
* and the operator used to access the inner input as executed once for every single record that qualifies for that outer input.
![image](https://user-images.githubusercontent.com/19759637/171999219-425565c4-3ab5-4302-b234-fec0cac4d37d.png)

## Join (Merge Join):
One difference (Nested Loop vs Merge Join) is that in merge join, operators are executed only one time.
Another difference in the merge joined requires inequality operator and its input.
Now this is important and its _input be sorted_ on the _join predicate_.
max(cost) = sum of inputs
![image](https://user-images.githubusercontent.com/19759637/171999450-2e7bd3bf-460b-4c1f-a460-f1c063243efc.png)




