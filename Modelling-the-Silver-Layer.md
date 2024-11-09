## Links and Resources
* ref function: https://docs.getdbt.com/reference/dbt-jinja-functions/ref
* date_format function: https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/date_format


## Project Code (committed changes)
>**models/silver_orders.sql**
```sql
SELECT
    id,
    date(date_format(created_at, 'yyyy-MM-dd')) as order_date,
    user_id,
    product_id,
    quantity,
    unit_price,
    quantity * unit_price as order_amount
FROM
{{ ref('bronze_orders') }}
```

>**models/silver_products.sql**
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
{{ ref('bronze_products') }}
```


>**models/silver_users.sql**
```sql
SELECT
    id,
    created_at,
    city,
    state,
    year(birth_date) as birth_year,
    source as sales_channel
FROM
{{ ref('bronze_users') }}
```