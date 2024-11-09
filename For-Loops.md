## Links and Resources
* jinja for loop variables: https://jinja.palletsprojects.com/en/stable/templates/#for

## Project Code (uncommitted changes)
>**analyses/jinja_demos.sql**
```sql
{% set names = ['id', 'quantity', 'unit_price' %}

{% for name in names %}
  {{ name }}
{% endfor %}
```
```sql
{%- set names = ['id', 'quantity', 'unit_price' -%}

SELECT 
{%- for name in names %}
  {{ name }}
  {%- if not loop.last -%}
   ,
  {%- endif -%}
{%- endfor %}
FROM table
```