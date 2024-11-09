## Links and Resources
* dbt jinja macros: https://docs.getdbt.com/docs/build/jinja-macros#macros

## Project Code (committed changes)
>**macros/multiply_columns_and_round.sql**
```sql
{% macro multiply_columns_and_round(column1, column2, decimal_places=2) -%}
  round( {{ column1 }} * {{ column2 }}, {{ decimal_places }} )
{% endmacro %}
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
    multiply_columns_and_round('quantity', 'unit_price') as order_amount
FROM
{{ ref('bronze_orders') }}
```

## Project Code (uncommitted changes)
>**macros/current_timestamp.sql**
```sql
{% macro current_timestamp() -%}
  {{ modules.datetime.datetime.now() }}
{% endmacro %}
```
>**analyses/macro_demo.sql**
```sql
{{ current_timestamp() }}
```