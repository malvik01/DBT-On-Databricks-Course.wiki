## Links and Resources
* singular tests: https://docs.getdbt.com/docs/build/data-tests#singular-data-tests


## Project Code (committed changes)
>**tests/assert_source_quantity_unit_price_non_negative.sql**
```sql
{{config(severity = 'warn')}}

SELECT
*
FROM
{{ source('landing','orders') }}
WHERE unit_price < 0 and quantity < 0
```