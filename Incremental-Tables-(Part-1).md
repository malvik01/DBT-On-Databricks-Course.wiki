## Links and Resources
* incremental models: https://docs.getdbt.com/docs/build/incremental-models

## Databricks SQL Code
>**orders_incremental ddl code**
```sql
# ensure you are on the correct catalog and schema
create table dbt_project_catalog.landing.orders_incremental 
as 
select * from dbt_project_catalog.landing.orders where 1=2;
```
>**queries used in lecture**
```sql
select * from dbt_project_catalog.landing.orders_incremental;

select * from dbt_project_catalog.landing.orders;

select * from dbt_project_catalog.bronze.bronze_orders order by id;

select count(*) as total_rows, year(created_at) as order_year from dbt_project_catalog.landing.orders group by year(created_at) order by order_year;

select count(*) as total_rows, year(created_at) as order_year from dbt_project_catalog.landing.orders_incremental group by year(created_at) order by order_year;

select count(*) as total_rows, year(created_at) as order_year from dbt_project_catalog.bronze.bronze_orders group by year(created_at) order by order_year;
```
>**inserting records into orders_incremental**
```sql
insert into dbt_project_catalog.landing.orders_incremental select * from dbt_project_catalog.landing.orders where year(created_at) = 2016;
insert into dbt_project_catalog.landing.orders_incremental select * from dbt_project_catalog.landing.orders where year(created_at) = 2017;
```
>**truncating records in bronze_orders**
```sql
truncate table dbt_project_catalog.bronze.bronze_orders;
```

## Project Code (uncommitted changes)
>**models/sources/landing_sources.yml**
```yml
version: 2

sources:
  - name: landing
    database: "{{ env_var('DBT_CATALOG') }}"
    schema: landing  
    tables:
      - name: orders_incremental
      - name: orders
        columns:
          - name: id
            tests:
              - unique:
                 config:
                  severity: warn
              - not_null:
                 config:
                  severity: warn
          - name: quantity
            tests:
              - assert_non_negative
          - name: unit_price
            tests:
              - assert_non_negative
      - name: products
        columns:
          - name: id
            tests:
              - unique:
                 config:
                  severity: warn
              - not_null:
                 config:
                  severity: warn
      - name: reviews
        columns:
          - name: id
            tests:
              - unique:
                 config:
                  severity: warn
              - not_null:
                 config:
                  severity: warn
      - name: users
        columns:
          - name: id
            tests:
              - unique:
                 config:
                  severity: warn
              - not_null:
                 config:
                  severity: warn
```
>**models/bronze/bronze_orders**
```sql
SELECT
* 
FROM
{{ source('landing','orders_incremental') }}
```

```sql
{{
  config(
         materialized = 'incremental'
         )
}}
SELECT
*
FROM 
{{ source('landing', 'orders') }}

{% if is_incremental() %}
where created_at > (select coalesce(max(created_at),'1900-01-01') from {{ this }})
{% endif %}

```

