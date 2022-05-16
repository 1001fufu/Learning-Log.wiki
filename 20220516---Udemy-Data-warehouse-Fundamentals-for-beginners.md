**Study Link**: https://www.udemy.com/course/data-warehouse-fundamentals-for-beginners/learn/lecture/17728292#overview
2 important aspects: data warehouse architecture + design engineering.

***
### Different data warehouse design
***
![image](https://user-images.githubusercontent.com/19759637/168517486-a19396b9-9c74-487a-ad64-08a6a7bbd3ae.png)
**Operational Data Store (ODS)**: focus on current data, often real-time data source.

***
### How data bring value to organization
***
![image](https://user-images.githubusercontent.com/19759637/168535358-70dd81df-e090-4b71-a13e-6e7c7c9ff3a2.png)

![image](https://user-images.githubusercontent.com/19759637/168535975-1aad2021-e4e0-4421-bede-0d97f814fc4b.png)

![image](https://user-images.githubusercontent.com/19759637/168536232-fbf0b8c2-bf16-4bdb-bebb-0a224e6eeab2.png)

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
![image](https://user-images.githubusercontent.com/19759637/168562439-891d85d8-7c50-4053-9c7c-fcbed3d91cdb.png)

***

Star Schema vs Snowflake Schema

***
![image](https://user-images.githubusercontent.com/19759637/168577276-ffff06f4-b175-483b-bc9e-ab76ed0b689c.png)

![image](https://user-images.githubusercontent.com/19759637/168577537-433f51bb-f4a2-4743-b468-5c10a27e91b4.png)

![image](https://user-images.githubusercontent.com/19759637/168578160-113f1740-ef29-431c-8984-cbe229a77c5e.png)
![image](https://user-images.githubusercontent.com/19759637/168578324-787f2ee4-81d3-4919-b41e-b5dbcd38cd8f.png)

Natural key travels from source system to data warehouse.
Surrogate key: generate by database itself or key management system, no business meaning.
![image](https://user-images.githubusercontent.com/19759637/168579917-7611ff14-8bf4-47b4-a235-55fd6e84de88.png)
Best practice: use Surrogate key.
