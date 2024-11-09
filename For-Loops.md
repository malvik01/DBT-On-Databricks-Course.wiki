## Project Code (uncommitted changes)
>**analyses/jinja_demos.sql**
```sql
{% set temperature = 5 %}

{% if temperature > 20 %}
It is hot
{% else %}
It is not hot
{% endif %}
```
```sql
{% set temperature = 30 %}

{% if temperature > 20 %}
{{ 'It is hot' }}
{% else %}
{{ 'It is not hot' }}
{% endif %}
```
```sql
{%- set temperature = 30 -%}

{%- if temperature > -10 -%}
{{ 'It is hot' }}
{%- elif temperature < 0 -%}
{{ 'It is freezing' }}
{%- else -%}
{{ 'It is not hot' }}
{%- endif -%}
```
