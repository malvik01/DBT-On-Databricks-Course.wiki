## Links and Resources
* dbt source function: https://docs.getdbt.com/reference/dbt-jinja-functions/source
* adding sources to your DAG: https://docs.getdbt.com/docs/build/sources


## Project Code (committed changes)
>**models/landing_sources.yml**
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

>**models/bronze_orders.sql**
```sql
SELECT
*
FROM 
{{ source('landing', 'orders') }}
```

>**models/bronze_products.sql**
```sql
SELECT
*
FROM 
{{ source('landing', 'products') }}
```

>**models/bronze_reviews.sql**
```sql
SELECT
*
FROM 
{{ source('landing', 'reviews') }}
```

>**models/bronze_users.sql**
```sql
SELECT
*
FROM 
{{ source('landing', 'users') }}
```