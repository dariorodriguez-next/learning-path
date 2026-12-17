# Jinja, Macros, and Packages

Curso gratis de dbt Learn, unas 2 horas entre vídeos y práctica. Va después de dbt Fundamentals y las prácticas se hacen sobre el mismo proyecto. Son 4 módulos, Jinja, macros, packages y Jinja y macros más avanzados

El curso lo hace todo en dbt Studio, el IDE web de dbt, pero yo las prácticas las hago en local con la CLI contra BigQuery que es como lo usamos en la empresa

[Curso en dbt Learn](https://learn.getdbt.com/courses/jinja-macros-and-packages)

## Módulo 1. Getting started with Jinja

Jinja es un lenguaje de plantillas de Python y dbt lo renderiza antes de ejecutar, así que lo que llega a la base de datos es SQL normal. El `{{ ref('...') }}` de siempre ya es Jinja y con `dbt compile` se ve el SQL que sale

Hay tres delimitadores, `{% %}` para hacer cosas (`set`, `if`, `for`), `{{ }}` para imprimir un valor en el SQL y `{# #}` para comentarios que no salen en el SQL compilado, los `--` de SQL sí salen

Con `set` se crean variables, listas (`lista[0]`) y diccionarios (`dic.name` o `dic['name']`). El `if` y el `for` se cierran con `{% endif %}` y `{% endfor %}`

Lo principal del módulo es pivotar los pagos con un `for` en vez de escribir un `sum(case when ...)` por cada método de pago

```sql
{%- set payment_methods = ['bank_transfer', 'credit_card', 'coupon', 'gift_card'] -%}

select
    order_id,
    {% for payment_method in payment_methods -%}
    sum(case when payment_method = '{{ payment_method }}' then amount else 0 end) as {{ payment_method }}_amount
    {%- if not loop.last -%},{% endif %}
    {% endfor %}
from {{ ref('stg_payments') }}
group by 1
```

Así si sale un método nuevo solo hay que añadirlo a la lista. `'{{ payment_method }}'` va con comillas porque en SQL es un texto y en el alias va sin ellas porque es el nombre de la columna. `loop.last` es true en la última vuelta y sirve para no dejar una coma antes del `from`. El guion en `{%-` o `-%}` quita los espacios y saltos de línea de ese lado y solo sirve para que el SQL compilado quede limpio

## Módulo 2. Working with Macros

Una macro es una función en Jinja, va en un `.sql` dentro de `macros/` y se llama desde cualquier modelo con `{{ }}`. Si la misma lógica está en varios modelos se escribe una vez en la macro y si cambia solo se toca ahí

```sql
{% macro cents_to_dollars(column_name, decimal_places=2) -%}
    round(1.0 * {{ column_name }} / 100, {{ decimal_places }})
{%- endmacro %}
```

En el modelo se pone `{{ cents_to_dollars('amount', 4) }} as amount` y compila a `round(1.0 * amount / 100, 4)`. Lo que se le pasa es el nombre de la columna como texto por eso va con comillas, y si no le pasas `decimal_places` coge el 2 por defecto

La otra macro del módulo sirve para que en desarrollo solo se lean los últimos días y no la tabla entera. `target.name` dice contra qué entorno estás ejecutando, en local es el `target` del `profiles.yml`

```sql
{% macro limit_data_in_dev(column_name, dev_days_of_data=3) -%}
{% if target.name == 'dev' -%}
where {{ column_name }} >= timestamp_sub(current_timestamp(), interval {{ dev_days_of_data }} day)
{%- endif %}
{%- endmacro %}
```

En el curso usan `dateadd` que es de Snowflake, en BigQuery es `timestamp_sub`. En prod el `if` no se cumple y el `where` desaparece del SQL

No hay que meter macros en todo, un modelo puede pasar de 200 líneas a 50 pero luego el que lo lee tiene que ir abriendo macros para entender qué hace. Compensan cuando la lógica se repite de verdad

En el repaso escrito del curso llaman a la macro con `'payment_amount'` y falta una coma detrás de `as amount`, el código bueno es el del Exemplar

## Módulo 3. Packages

Un package es un proyecto de dbt de otro (de la comunidad o de alguien de la empresa) que metes en el tuyo para usar sus macros y modelos. Están en [hub.getdbt.com](https://hub.getdbt.com) aunque también se pueden coger de GitHub o de una carpeta local. Se ponen en `packages.yml` en la raíz del proyecto y se instalan con `dbt deps`, que los baja a `dbt_packages/` (esa carpeta no se sube a git)

```yaml
packages:
  - package: dbt-labs/dbt_utils
    version: [">=1.0.0", "<2.0.0"]
```

En el curso ponen la versión 0.7.1 que es muy antigua, hay que mirar en el hub cuál va con tu versión de dbt

Las macros de un package se llaman con el nombre del package delante, `dbt_utils.date_spine(...)`. La práctica es un modelo con todos los días de 2020

```sql
{{ config(materialized='table') }}

{{ dbt_utils.date_spine(
    datepart="day",
    start_date="cast('2020-01-01' as date)",
    end_date="cast('2021-01-01' as date)"
) }}
```

El `end_date` no se incluye así que salen del 1 de enero al 31 de diciembre. Con `config` se cambia la materialización solo de ese modelo, por defecto sería una vista. Los modelos que trae un package pasan a ser parte de tu proyecto, se construyen con `dbt run` y salen en el DAG y en la documentación

## Módulo 4. Advanced Jinja and Macros

Las macros también pueden lanzar consultas a la base de datos con `run_query` y usar lo que devuelven. El resultado viene en una tabla de agate que se maneja parecido a pandas, por ejemplo `run_query(sql).columns[0].values()`. Con `log('texto', info=True)` se saca un mensaje por la consola y con `{% do ... %}` se ejecuta algo sin imprimir nada en el SQL

Las macros que no van dentro de un modelo se lanzan con `dbt run-operation nombre_macro --args '{dias: 7}'`. Así son `grant_select`, que da permisos de lectura sobre tu schema, y `clean_stale_models`, que busca en el information schema lo que lleva más de 7 días sin tocarse y lo borra. Esta tiene un `dry_run=True` por defecto que solo enseña los `drop` sin ejecutarlos. Las del curso están hechas para Snowflake, en BigQuery los permisos y el information schema van distintos

`execute` es false mientras dbt lee el proyecto y true cuando ya ejecuta, así que lo que usa `run_query` se mete en un `{% if execute %}` para que no pete al parsear

Con `dbt_utils.get_relations_by_prefix` sacas las tablas que empiezan por un prefijo y con un `for` las juntas con `union all`

```sql
{%- set tables = dbt_utils.get_relations_by_prefix(database=database, schema=schema, prefix=prefix) -%}
{%- for table in tables %}
{%- if not loop.first %} union all {% endif %}
select * from {{ table.database }}.{{ table.schema }}.{{ table.name }}
{%- endfor %}
```

`loop.first` es como `loop.last` pero con la primera vuelta, aquí para no poner `union all` delante de la primera tabla

`generate_schema_name` es la macro que usa dbt para decidir en qué schema crea cada modelo. Por defecto si pones `schema='marketing'` en el config lo crea en `tuschema_marketing`. Si haces tu propia macro con ese nombre en `macros/` sustituye a la de dbt, lo normal es que en prod use `marketing` tal cual y en dev siga con tu schema delante para no pisarle nada a nadie

```sql
{% macro generate_schema_name(custom_schema_name, node) -%}
    {%- if custom_schema_name is none -%} {{ target.schema }}
    {%- elif target.name == 'prod' -%} {{ custom_schema_name | trim }}
    {%- else -%} {{ target.schema }}_{{ custom_schema_name | trim }}
    {%- endif -%}
{%- endmacro %}
```
