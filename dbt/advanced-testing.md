# Advanced Testing

Curso gratis de dbt Learn, son 5 módulos sobre tests en dbt. En Fundamentals solo vi `unique` y `not_null` y aquí va bastante más allá. Las prácticas en local como siempre

[Curso en dbt Learn](https://learn.getdbt.com/courses/advanced-testing)

## Módulo 1. Introduction to Advanced Testing

Un test en dbt al final es un `select` que saca las filas malas. Si sale alguna falla, si no sale nada pasa. Se lanzan con `dbt test` o `dbt build`

Cosas que se pueden probar

- una tabla sola, que no haya nulos o duplicados en la clave
- una tabla contra otra, que los ids existan donde tienen que existir
- reglas de negocio con tests singulares
- que las fuentes estén al día con el freshness

Lo suyo es que el equipo decida qué se prueba siempre, por ejemplo `unique` y `not_null` en la clave de cada modelo. Para revisarlo usan el paquete `dbt_meta_testing` pero con Fusion no va

## Módulo 2. Test Deployment

`dbt build` hace el run y el test juntos siguiendo el DAG. Si un test falla no construye lo que va detrás, por eso es mejor que lanzar `dbt run` y luego `dbt test`

Para no probarlo todo se usa `--select` y `--exclude`

```bash
dbt test --select orders
dbt test --select source:*
```

Con `--store-failures` las filas que fallan se guardan en una tabla y luego las miras con un `select`. El nombre de la tabla sale en el log

## Módulo 3. Custom Tests

Test singular, un `.sql` en `tests/` para un modelo concreto. Tiene que devolver las filas que están mal

```sql
select order_id, sum(amount) as total_amount
from {{ ref('orders') }}
group by 1
having not (sum(amount) >= 0)
```

Si lo quieres reutilizar lo haces genérico. Va en `tests/generic/` y se escribe como una macro pero con `{% test %}`. Siempre le llegan `model` y `column_name`, el resto de argumentos los pones tú

```sql
{% test average_dollars_spent_greater_than_one(model, column_name, group_by_column) %}
select {{ group_by_column }}, avg({{ column_name }}) as average_amount
from {{ model }}
group by 1
having avg({{ column_name }}) < 1
{% endtest %}
```

```yaml
- name: amount
  data_tests:
    - average_dollars_spent_greater_than_one:
        arguments:
          group_by_column: customer_id
```

Si llamas a uno tuyo `unique` o `not_null` dbt usa el tuyo en vez del de serie. Y para desactivar un test `{{ config(enabled=false) }}` arriba del todo

## Módulo 4. Tests in Packages

Se instalan con `packages.yml` y `dbt deps` y en el yml se ponen con el nombre del paquete delante

`dbt_utils` tiene `expression_is_true` (por ejemplo `amount >= 0`), `unique_combination_of_columns`, `not_null_where` y `cardinality_equality`

`dbt_expectations` viene de great_expectations y tiene un montón. Con `expect_column_mean_to_be_between` te ahorras el test genérico del módulo 3

```yaml
- name: amount
  data_tests:
    - dbt_expectations.expect_column_values_to_be_between:
        min_value: 0
        row_condition: "order_id is not null"
```

`audit_helper` es para otra cosa, para cuando cambias un modelo y quieres ver que sigue dando lo mismo. Con `compare_relations` en un analysis comparas la versión vieja con la nueva

## Módulo 5. Test Configurations

Los tests también llevan config

- `severity: warn` para que avise y no rompa
- `warn_if` y `error_if` para poner umbrales, tipo `">10"`
- `where` para probar solo algunas filas
- `limit` para no sacar todas las filas malas
- `store_failures` y `schema` para guardar los fallos y decir dónde

```yaml
- name: id
  data_tests:
    - unique:
        config:
          error_if: ">100"
          warn_if: ">10"
```

Se puede poner en el yml del test, arriba de un test singular o en `dbt_project.yml` para todo el proyecto
