# Materialization Fundamentals

Curso gratis de dbt Learn, es corto, un solo módulo de unos 35 minutos con una práctica y un quiz. Va de qué crea dbt en la base de datos con cada modelo. La práctica en local como en los otros

[Curso en dbt Learn](https://learn.getdbt.com/courses/materializations-fundamentals)

## Tables, views y ephemeral

El modelo siempre es un `select`, lo que cambia con la materialización es cómo lo mete dbt en la base de datos

Table

- se crea una tabla y los datos se guardan
- tarda más en construirse porque cada run lo recalcula todo
- consultarla va rápido
- para marts o cosas que se consultan mucho

View

- se guarda la consulta, no los datos
- se construye al momento pero cada vez que la consultas se ejecuta entera
- siempre tiene los datos al día
- es la que pone dbt si no dices nada, va bien para staging

Ephemeral

- no crea nada en la base de datos
- dbt mete su código como CTE en los modelos que le hacen `ref`
- no se puede consultar sola y hace más pesados los modelos que la usan

Hay otras dos, incremental y materialized view, que solo añaden lo nuevo en vez de rehacerlo todo. Son para tablas muy grandes y el incremental tiene su propio curso

## Cómo se configura

Para una carpeta entera en `dbt_project.yml`

```yaml
models:
  jaffle_shop:
    marts:
      +materialized: table
```

Para un modelo solo, arriba del `.sql`

```sql
{{ config(materialized='view') }}
```

Si están los dos manda el del modelo. La práctica era justo eso, poner `marts` como tabla y luego pasar `dim_customers` a vista
