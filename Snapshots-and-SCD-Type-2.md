## Links and Resources
* snapshots: https://docs.getdbt.com/docs/build/snapshots
* dbt snapshot command: https://docs.getdbt.com/reference/commands/snapshot
* dbt build command: https://docs.getdbt.com/reference/commands/build

## Databricks SQL Code
>**updating value in landing products**
```sql
update dbt_project_catalog.landing.products
set price = 100, created_at = current_timestamp()
where id = 200;
```
>**general queries**
```sql
select * from dbt_project_catalog.landing.products where id = 200;
select * from dbt_project_catalog.bronze.products_snapshot where id = 200;
```

## Project Code (committed changes)
>**snapshots/product_snapshot.sql**
```sql
{% snapshot products_snapshot %}

    {{
        config(
          target_schema='bronze',
          strategy='timestamp',
          unique_key='id',
          updated_at='created_at',
        )
    }}

    select * from {{ source('landing', 'products') }}

{% endsnapshot %}
```
>**models/silver/silver_products.sql**
```sql
SELECT
    id,
    created_at,
    title as product_name,
    category,
    ean,
    vendor,
    price
FROM
{{ ref('products_snapshot') }}
where dbt_valid_to is null
```

