<p align="center">
  <img src="assets/cover.png" alt="Matrix of the database tables with a mark where one table references another" width="100%" />
</p>

# co-living-DB
This repository contains the implementation of a database for a co-living business. The database is implemented in PostgreSQL and it is used to store all the information needed to manage a co-living business.

The development of this database is part of the course of Foundations of Databases at the University of Padova, contributors are listed at the end of this document.

## Overview
A co-living is a residential community living model that accommodates people living in the same dwelling unit, facilitated by a professional host. Co-living contributes to a lifestyle concentrated around an international community that provides shared housing for people with similar values or intentions.
While people can create co-living situations on their own, businesses that facilitate the relationship provide some benefits. The main one is that they remove the burdens of doing it on your own, such as negotiating your own contract, furnishing the place and setting up utilities, Wi-Fi and other services. Co-living businesses take care of all of these factors and make it easy to move right in.
Running a co-living business is similar to a hotel business in some ways, such as providing great service. In order to do that, the management team needs to have access to an easy-to-use tool to supervise their co-living business.

We develop a database capable of storing all the information needed to manage a co-living and to experience a great co-living experience.
A full documentation of the conceptual and logical design of the database can be found in the [docs](docs) folder, as well as the physical implementation of the database in the [src](src) folder.
 
## ER Schema
The image below shows the ER schema of the database.
<p align="center">
    <img src="imgs/er.png" width="800" />
</p>

## Relational Schema
The image below shows the relational schema of the database.
<p align="center">
    <img src="imgs/relational.png" width="800" />
</p>

A full documentation of the conceptual and logical design of the database can be found in the [docs](docs) folder.


## Physical Implementation and main queries
The SQL implementation of the database can be found in the [src](src) folder, together with a simple example of how to populate the database with some data.

Some examples of queries are the following:

1. Retrieve a list of the tenants staying in the co-living in ’Via Gaetano Trezza,18,Verona,37129,Verona,Italy’, together with their name, surname, national ID
```sql
SELECT t.tenant_name , t.surname , t.national_id
FROM co_living.tenant as t
INNER JOIN co_living.contract as c ON t.tenant_id = c.tenant_ID
WHERE c.co_living_address = 'Via Gaetano Trezza,18,Verona,37129,Verona,Italy';
```

Output:
<p align="left">
    <img src="imgs/query1.png" width="400" />
</p>

2. List the managers of the tenants who have rated a co-living higher than 8, alongside with the grade and the review;
```sql
Select manager_name , manager_surname , grade , review From co_living.Manager AS M
Inner Join (
(Select * From co_living.rate Where grade>8) AS R
Inner Join co_living.Contract AS C ON R.tenant_id=C.tenant_id) As L On M.manager_id=L.manager_id;
```

Output:
<p align="left">
    <img src="imgs/query2.png" width="450" />
</p>

3. Select which tenant invited a guest in the ’Cooking class’ event.
```sql
SELECT Q.tenant_name
FROM
(SELECT * FROM co_living.tenant AS T
INNER JOIN (Select * FROM co_living.guest AS G
INNER JOIN (select * from co_living.guest_participation where event_name = 'Cooking class' ) AS P
ON G.guest_id = P.guest_id) AS S
ON T.tenant_id = S.tenant_id) AS Q;
```

Output:
<p align="left">
    <img src="imgs/query3.png" width="100" />
</p>

**Contributors**:

This project is the result of a team work of the following people:

<p align="center">
    <img src="imgs/people.png" width="400" />
</p>
