**Study Link**: https://www.udemy.com/course/data-warehouse-fundamentals-for-beginners/learn/lecture/17728292#overview
2 important aspects: data warehouse architecture + design engineering.

***
### Different data warehouse design
***
Data warehouse: centralized, component-based
centralized: EDW (relations & non relational), Data Lake (non relational, big data)
component-based: architect (DW+DM, DM-> DM Bus), non architect (federated DMs)
![image](https://user-images.githubusercontent.com/19759637/168517486-a19396b9-9c74-487a-ad64-08a6a7bbd3ae.png)
**Operational Data Store (ODS)**: focus on current data, often real-time data source.

***
### How data bring value to organization
***
BI + Data Warehouse/Data Lake/ODS

***
### Different situations for different design at staging layer
***
Staging layer could be persistent or non-persistent.

Staging layer should focus on ** E(Extraction)**, and **not T(Transformation)**.
![image](https://user-images.githubusercontent.com/19759637/168536452-f005f0f2-26bb-4bd9-9384-d4798c7c4bd5.png)

Staging layer could be persistent or non-persistent.

![image](https://user-images.githubusercontent.com/19759637/168537908-27336464-a080-4e2a-8e5b-028730e21113.png)
![image](https://user-images.githubusercontent.com/19759637/168538088-8a876832-d669-4ad2-a6d0-edbe95d48416.png)

***

# Design Engineer

***

***

Star Schema vs Snowflake Schema

***
![image](https://user-images.githubusercontent.com/19759637/168577276-ffff06f4-b175-483b-bc9e-ab76ed0b689c.png)

![image](https://user-images.githubusercontent.com/19759637/168577537-433f51bb-f4a2-4743-b468-5c10a27e91b4.png)


Natural key travels from source system to data warehouse.
Surrogate key: generate by database itself or key management system, no business meaning.
![image](https://user-images.githubusercontent.com/19759637/168579917-7611ff14-8bf4-47b4-a235-55fd6e84de88.png)
Best practice: use Surrogate key.

# DIMENSION TABLE
SNOW FLAKE VS STAR Schema
SNOW flake has more tables, primary keys/foreign keys

# FACT TABLE
1. Transaction Fact tables: facts/measurements from transaction
2. Periodic Snapshot Fact tables: track a given measurement at regular intervals
3. Accumulating Snapshot Fact tables: track the progress of business process through formally defined stages.
4. Factless Fact tables:
   -> record occurrence of a transaction that has no measurements
   -> record coverage or eligibility relationships

# Rules governing fact tables
1. facts are available same grain (level of details)
2. facts occur simultaneously

# Primary key
Dimension table: primary key -> surrogate key, foreign key is other dim table's primary key
Fact table: primary key -> combination of all foreign keys relating back to dim tables, even if fact table has natural key.

# Accumulating Snapshot Fact tables
![image](https://user-images.githubusercontent.com/19759637/169658304-0c6389b0-9784-40e7-897f-1d59918d586e.png)

# Factless Fact Table
1. first type: PK/FK only (sounds like association table)
![image](https://user-images.githubusercontent.com/19759637/169660939-86f52221-3c98-48cc-8579-95decd83e826.png)

# Compare fact tables in star vs snowflake schema
Do not do centipede fat tables.
![image](https://user-images.githubusercontent.com/19759637/169661363-615a38f4-1995-48c2-9d1a-cacfddb52d77.png)

Do this
![image](https://user-images.githubusercontent.com/19759637/169661406-5664dd13-955c-4447-974a-d826e21c23a8.png)

# SCD - Slowly changing dimension
![image](https://user-images.githubusercontent.com/19759637/169693913-c9b71cb7-9336-42ca-bf90-7486ac9ca8ef.png)
![image](https://user-images.githubusercontent.com/19759637/169693969-08b75690-6559-4590-94fb-27549971a552.png)
* Type 1: new table
* Type 2: new row (surrogate key, 1: current_flag, 2: effective & expiry date)
* Type 3: new column (current division, previous division, every row change at the same time, like reorganization)

![image](https://user-images.githubusercontent.com/19759637/169698203-87b1c8a9-6afe-47bd-999f-331c8342851a.png)

