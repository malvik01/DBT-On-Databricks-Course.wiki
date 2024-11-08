## Links and Resources
* dbt compile command: https://docs.getdbt.com/reference/commands/compile
* dbt run command: https://docs.getdbt.com/reference/commands/run
* dbt materializations: https://docs.getdbt.com/docs/build/materializations
* configuring models: https://docs.getdbt.com/docs/configuring-models


## Project Code

>**models/sources/landing_sources.yml**
```yml
version: 2

sources:
  - name: landing
    database: dbt_project_catalog  
    schema: landing  
    tables:
      - name: orders
      - name: products
      - name: reviews
      - name: users
```

>**models/bronze/bronze_orders.sql**
```sql
SELECT
*
FROM 
{{ source('landing', 'orders') }}
```

>**models/bronze/bronze_products.sql**
```sql
SELECT
*
FROM 
{{ source('landing', 'products') }}
```

>**models/bronze/bronze_reviews.sql**
```sql
SELECT
*
FROM 
{{ source('landing', 'reviews') }}
```

>**models/bronze/bronze_users.sql**
```sql
SELECT
*
FROM 
{{ source('landing', 'users') }}
```

>**models/silver/silver_orders.sql**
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
{{ ref('bronze_products') }}
```


>**models/silver/silver_users.sql**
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

>**models/gold/gold_avg_rating__daily.sql**
```sql
SELECT
    date(date_format(r.created_at, 'yyyy-MM-dd')) as review_date,
    r.product_id,
    p.product_name,
    avg(r.rating) as avg_rating
FROM {{ ref('bronze_reviews') }} r 
LEFT JOIN {{ ref('silver_products') }} p 
ON r.product_id = p.id
group by all
```

>**models/gold/gold_sales__daily.sql**
```sql
SELECT
    o.order_date,
    p.product_name,
    p.category,
    p.vendor,
    u.city,
    u.state,
    u.sales_channel,
    sum(o.order_amount) as total_revenue
FROM
{{ ref('silver_orders') }} o 
LEFT JOIN {{ ref('silver_products') }} p 
ON o.product_id = p.id
LEFT JOIN {{ ref('silver_users') }} u 
ON o.user_id = u.id
group by all
```