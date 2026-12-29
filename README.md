<p align="center">
  <img src="assets/cover.png" alt="Cover: a cutaway shared house standing on a stack of database discs" width="100%" />
</p>

# Co-living Database

A PostgreSQL database that stores the information needed to run a co-living business: homes, tenants, contracts, managers, events, guests and reviews. It was developed as a team project for the Foundations of Databases course at the University of Padova.

## What is co-living?

In a co-living home, people share the same living space, often with others who have similar values or interests. A company takes care of the contracts, furniture, utilities and Wi-Fi, so tenants can simply move in.

Running such a company is similar to running a hotel. The management team needs one place to follow homes, people and services, and this database provides it.

## Design

| Step | Document |
| --- | --- |
| Requirement analysis | [`requirement_analysis.pdf`](docs/requirement_analysis.pdf) |
| Conceptual and logical design | [`conceptual_logical_design.pdf`](docs/conceptual_logical_design.pdf) |
| Physical schema | [`physical_schema_dev.pdf`](docs/physical_schema_dev.pdf) |

### Entity-relationship schema

<p align="center">
  <img src="imgs/er.png" alt="Entity-relationship schema of the database" width="800" />
</p>

### Relational schema

<p align="center">
  <img src="imgs/relational.png" alt="Relational schema of the database" width="800" />
</p>

## Getting started

You need PostgreSQL and a user named `postgres`.

> [!WARNING]
> The first script deletes any existing database named `cldb` before it creates a new one.

```bash
git clone https://github.com/nicolezattarin/co-living-DB.git
cd co-living-DB
psql -U postgres -d postgres -f src/db_creation.sql
psql -U postgres -d cldb -f src/populate.sql
psql -U postgres -d cldb -f src/queries.sql
```

| File | Content |
| --- | --- |
| [`db_creation.sql`](src/db_creation.sql) | Creates the database and its tables |
| [`populate.sql`](src/populate.sql) | Adds example data |
| [`queries.sql`](src/queries.sql) | Example queries |
| [`coLivingTenants.java`](src/coLivingTenants.java) | Reads the database from Java, through JDBC |

## Example queries

**1. Who lives in a given home?** Name, surname and national ID of the tenants.

```sql
SELECT t.tenant_name, t.surname, t.national_id
FROM co_living.tenant AS t
INNER JOIN co_living.contract AS c ON t.tenant_id = c.tenant_id
WHERE c.co_living_address = 'Via Gaetano Trezza,18,Verona,37129,Verona,Italy';
```

<p>
  <img src="imgs/query1.png" alt="Output of the first query" width="400" />
</p>

**2. Which managers have the most satisfied tenants?** Managers of the tenants who gave a grade higher than 8, with the grade and the review.

```sql
SELECT m.manager_name, m.manager_surname, r.grade, r.review
FROM co_living.manager AS m
INNER JOIN co_living.contract AS c ON c.manager_id = m.manager_id
INNER JOIN co_living.rate AS r ON r.tenant_id = c.tenant_id
WHERE r.grade > 8;
```

<p>
  <img src="imgs/query2.png" alt="Output of the second query" width="450" />
</p>

**3. Who invited a guest to the cooking class?**

```sql
SELECT t.tenant_name
FROM co_living.tenant AS t
INNER JOIN co_living.guest AS g ON g.tenant_id = t.tenant_id
INNER JOIN co_living.guest_participation AS p ON p.guest_id = g.guest_id
WHERE p.event_name = 'Cooking class';
```

<p>
  <img src="imgs/query3.png" alt="Output of the third query" width="100" />
</p>

## Contributors

<p>
  <img src="imgs/people.png" alt="Names of the ten contributors" width="400" />
</p>

## License

Released under the [MIT License](LICENSE).
