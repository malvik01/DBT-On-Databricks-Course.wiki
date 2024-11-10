## Links and Resources
* incremental models: https://docs.getdbt.com/docs/build/incremental-models

## Databricks SQL Code
>**updating a quantity in bronze_orders**
```sql
update dbt_project_yml.landing.orders_incremental set quantity = 1000, created_at = current_timestamp() where id = 2000;
```
>**deleting a row in bronze_orders**
```sql
delete from dbt_project_yml.bronze.bronze_orders where id = 2000 and quantity = 1000;
```
>**queries used in lecture**
```sql
select * from dbt_project_yml.landing.orders_incremental where id = 2000;
select * from dbt_project_yml.bronze.bronze_orders where id = 2000;
```

## Project Code (uncommitted changes)
>**models/bronze/bronze_orders.sql**
```sql
{{
  config(
         materialized = 'incremental',
         unique_key = 'id'
         )
}}
SELECT
*
FROM 
{{ source('landing', 'orders_incremental') }}

{% if is_incremental() %}
where created_at > (select coalesce(max(created_at),'1900-01-01') from {{ this }})
{% endif %}

```
## Project Code (committed changes)
>**models/bronze/bronze_orders.sql**
```sql
{{
  config(
         materialized = 'incremental',
         unique_key = 'id'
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