## Links and Resources
* node selection syntax: https://docs.getdbt.com/reference/node-selection/syntax


## Project Code (committed changes)
>**models/bronze/bronze_users.sql**
```sql
{{
    config(
        tags='contains_pii'
    )
}}

SELECT
*
FROM
{{ source('landing', 'users') }}

```