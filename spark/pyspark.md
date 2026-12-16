# PySpark Práctico

Curso de Udemy de 3 módulos que me paga la empresa, lo llevo a medias

[Curso en Udemy](https://www.udemy.com/course/pyspark-practico/)

## Módulo 1. Manos a la obra

PySpark es Spark desde Python, por debajo tira de Java así que hay que tenerlo instalado. Para probar vale con `pip install pyspark` o Databricks Free y todo empieza con una `SparkSession`

Los DataFrames son como los de pandas. El CSV se lee con `spark.read.csv` y en producción el esquema se pone a mano con `StructType` y no con `inferSchema`, así no lee el fichero dos veces y los tipos salen siempre igual. Lo que más se usa es `select`, `filter` y `withColumn` (si le pasas una columna que ya existe la machaca)

Spark es perezoso, `select` y `filter` no hacen nada hasta que llega una acción tipo `show`, `count` o `write` y ahí ejecuta todo. Ojo con `count` que lanza el pipeline entero y con `collect` que se trae todo al driver y si es grande lo revienta, para echar un ojo mejor `show` o `take`

Para guardar Parquet, que va por columnas y comprimido con snappy. Con `partitionBy("year", "month")` crea carpetas y al filtrar por fecha solo lee la que toca. Se particiona por columnas con pocos valores tipo año o país, si lo haces por id de usuario te salen millones de carpetas con ficheros enanos

## Módulo 2. DataFrames, SQL y funciones

El RDD es lo viejo, filas sin columnas que Spark no puede optimizar porque no sabe lo que hay dentro, en Python DataFrame siempre

En un join las filas con la misma clave tienen que acabar en la misma máquina y eso es el shuffle, lo más lento de Spark. Si una tabla es pequeña (menos de 10 MB por defecto) con `broadcast()` se manda una copia a cada máquina y la grande no se mueve, con `explain()` ves si ha hecho `BroadcastHashJoin` o `SortMergeJoin`. Si una clave se lleva casi todos los datos (skew) una máquina curra y el resto espera, se arregla con salting que es meterle a la clave un número aleatorio para repartirla

Las window functions son un `groupBy` que no se come filas, todas se quedan y a cada una se le añade lo calculado en su grupo. Lo típico es sacar el último evento de cada usuario

```python
w = Window.partitionBy("user_id").orderBy(F.desc("event_time"))
df.withColumn("rn", F.row_number().over(w)).filter(F.col("rn") == 1)
```

`row_number` numera sin repetir, `rank` repite en empates y deja hueco (1, 1, 3) y `dense_rank` repite sin hueco (1, 1, 2)

Las UDF son funciones de Python tuyas y van lentas porque cada fila va de la JVM a Python y vuelve. Primero mirar si Spark ya tiene la función y si no `pandas_udf`, que pasa las filas en bloques con Arrow, en el ejemplo del curso iba unas 8 veces más rápida

Si te va más SQL registras el DataFrame con `createOrReplaceTempView` y tiras de `spark.sql`, va igual de rápido. La vista muere con la sesión, si la va a usar más gente hay que guardarla como tabla
