## Databricks SQL Code
>**creating the landing schema tables in dbt_project_catalog_prod**
```sql
create schema dbt_project_catalog_prod.landing;

create table dbt_project_catalog_prod.landing.orders as select * from dbt_project_catalog.landing.orders;
create table dbt_project_catalog_prod.landing.products as select * from dbt_project_catalog.landing.products;
create table dbt_project_catalog_prod.landing.reviews as select * from dbt_project_catalog.landing.reviews;
create table dbt_project_catalog_prod.landing.users as select * from dbt_project_catalog.landing.users;
```