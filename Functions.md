## Links and Resources
* dbt jinja functions: https://docs.getdbt.com/reference/dbt-jinja-functions

## Project Code (uncommitted changes)
>**analyses/jinja_demos.sql**
```sql
{{ ref('bronze_orders') }}
```
```sql
{% set now = modules.datetime.datetime.now() %}

{{ now }}
```
```sql
{% set date_today = modules.datetime.datetime.today() %}

{{ date_today }}
```
```sql
{{ adapter.get_columns_in_relation(ref('bronze_orders')) }}
```
```sql
{% set columns = adapter.get_columns_in_relation(ref('bronze_orders')) %}

{% for col in columns %}
  {{ col.name }}
{% endfor %}

```