Url: https://www.udemy.com/course/mastering-the-basics-of-sql-server-query-optimization/learn/lecture/4360922#reviews

Parse -> bind -> optimization -> execution
![image](https://user-images.githubusercontent.com/19759637/171997219-c1b088eb-448c-427d-a2af-e0a03e89f7ee.png)

Scan & Seek:
Anatomy of execution plan:
Nested loop (inner join) -> seek
Hash map (inner join) -> scan

a table without cluster index: heap vs a table with cluster index
select * from table (no primary key -> no cluster index) -> table scan
select * from table (primary key ->    cluster index) -> cluster index scan
select * from table where key = $$  -> cluster index seek

