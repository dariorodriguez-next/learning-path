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
