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
