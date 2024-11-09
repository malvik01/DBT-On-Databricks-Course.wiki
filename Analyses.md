## Links and Resources
* analyses: https://docs.getdbt.com/docs/build/analyses

## Project Code (uncommitted changes)
>**analyses/demo_analyses.sql**
```sql
SELECT * FROM {{ ref('bronze_orders') }}
```
