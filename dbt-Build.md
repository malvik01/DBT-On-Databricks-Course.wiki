## Links and Resources
* dbt build command: https://docs.getdbt.com/reference/commands/build

## Project Code (uncommitted changes)
>**tests/assert_source_quantity_unit_price_non_negative.sql**
```sql
{{config(severity = 'error')}}

SELECT
*
FROM
{{ source('landing','orders') }}
WHERE unit_price <= 0 and quantity <= 0
```