# Analyses and Seeds

Curso gratis de dbt Learn de unos 45 minutos, 15 de vídeo y el resto práctica. Es un solo módulo con un quiz al final. Las prácticas las hago en local como en el de Jinja

[Curso en dbt Learn](https://learn.getdbt.com/courses/analyses-and-seeds)

## Analyses

Son ficheros `.sql` en la carpeta `analyses/` que pueden usar Jinja y `ref` como un modelo pero `dbt run` no los ejecuta ni crea nada en la base de datos. Con `dbt compile` se pasan a SQL normal y se quedan en `target/compiled/`, de ahí los copias y los lanzas tú. Sirven para consultas sueltas, auditorías o queries de prueba que quieres tener guardadas en el proyecto

La práctica es sumar lo que se ha cobrado con `ref` en vez del nombre de la tabla

```sql
with payments as (
    select * from {{ ref('stg_payments') }}
)

select sum(amount) as total_revenue
from payments
where status = 'success'
```

## Seeds

Son CSV en la carpeta `seeds/` (antes de dbt 1.0 se llamaba `data/`). Con `dbt seed` cada CSV se sube como una tabla y luego se usa con `ref('employees')` igual que un modelo, y también se le pueden poner tests y documentación en un yml

Son para datos pequeños que casi no cambian, como códigos de países o una lista de emails de empleados. Si los datos cambian mucho o son grandes no van en un seed, eso es cosa de una herramienta de carga

La práctica es `seeds/employees.csv`

```csv
employee_id,email,customer_id
3425,mike@jaffleshop.com,1
2354,sarah@jaffleshop.com,6
```
