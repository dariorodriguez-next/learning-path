# Airflow 3 DAG Authoring

La certificación de Astronomer para escribir DAGs en Airflow 3, la aprobé el 14 de diciembre con 61 de 75 y tardé 56 minutos en las 75 preguntas

El examen cuesta 150 $ pero con el cupón `iloveairflowsurvey` me salió gratis

Me preparé con la [ruta de Astronomer](https://academy.astronomer.io/path/airflow-dag-authoring) aunque solo me dio tiempo a acabar Dynamic Task Mapping y empezar Dynamic DAGs

## Lo que más cae

- Lo que cambia de Airflow 2 a 3 como `schedule=None` y `catchup=False` por defecto, los Datasets que ahora son Assets, `@dag` sin paréntesis ni `start_date` y lo de los bundles y el versionado
- Lo que devuelve una tarea va al XCom `return_value` y con `multiple_outputs=True` sale uno por clave mas el diccionario entero
- La tarea donde se juntan las ramas de un branch se queda en skipped si no le pones `trigger_rule="none_failed_min_one_success"`
- En el `schedule` de los Assets `&` es AND y `|` es OR y `@asset` crea un DAG de una sola tarea
- En los TaskGroups el id de la tarea lleva delante el del grupo (`grupo.tarea`)
- El templating solo va en los `template_fields` y se evalúa al ejecutar no al parsear
- Idempotencia con `logical_date` y nunca `datetime.now()`

## Dynamic Task Mapping

Es el módulo que sí acabé, `partial()` es para lo fijo y `expand()` para lo que cambia y al ejecutar te crea una tarea por cada elemento. Si le pasas dos listas a `expand()` hace todas las combinaciones y para emparejarlas una a una está `expand_kwargs()`

El `task_id` va en un sitio u otro según cómo esté hecha la tarea

```python
# operador clásico, el task_id va en partial()
BashOperator.partial(task_id="t").expand(bash_command=[...])

# TaskFlow, el task_id va en el decorador
@task(task_id="t")
def t(x): ...

t.expand(x=[...])
```

En la práctica del reduce vi que el `xcom_pull` de una tarea mapeada no te da la lista sino un `_LazyXComAccess` y hay que ponerle `| list` en la plantilla

```python
bash_command="echo '{{ ti.xcom_pull(task_ids='download_file') | list }}'"
```

Y ojo con no liar `max_map_length` que es el máximo de tareas que crea un `expand()` con `max_active_tis_per_dag` que es cuántas corren a la vez
