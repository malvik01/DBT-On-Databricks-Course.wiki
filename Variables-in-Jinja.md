## Links and Resources
* jinja template designer documentation: https://jinja.palletsprojects.com/en/stable/templates/#template-designer-documentation
* basic jinja syntax: https://documentation.bloomreach.com/engagement/docs/jinja-syntax

## Project Code (uncommitted changes)
>**analyses/jinja_demos.sql**
```sql
{% set var1 = 'Hello World' -%}

{{ var1 }}

{%- set var2 -%}
  Hello World 2
{% endset %}

{{ var2 }}
```

