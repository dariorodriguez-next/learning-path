# PySpark Práctico

Curso de Udemy de 3 módulos que me paga la empresa, lo llevo a medias

[Curso en Udemy](https://www.udemy.com/course/pyspark-practico/)

## Módulo 1. Manos a la obra

PySpark es Spark desde Python, por debajo tira de Java así que hay que tenerlo instalado. Para probar vale con `pip install pyspark` o Databricks Free y todo empieza con una `SparkSession`

Los DataFrames son como los de pandas. El CSV se lee con `spark.read.csv` y en producción el esquema se pone a mano con `StructType` y no con `inferSchema`, así no lee el fichero dos veces y los tipos salen siempre igual. Lo que más se usa es `select`, `filter` y `withColumn` (si le pasas una columna que ya existe la machaca)

Spark es perezoso, `select` y `filter` no hacen nada hasta que llega una acción tipo `show`, `count` o `write` y ahí ejecuta todo. Ojo con `count` que lanza el pipeline entero y con `collect` que se trae todo al driver y si es grande lo revienta, para echar un ojo mejor `show` o `take`

Para guardar Parquet, que va por columnas y comprimido con snappy. Con `partitionBy("year", "month")` crea carpetas y al filtrar por fecha solo lee la que toca. Se particiona por columnas con pocos valores tipo año o país, si lo haces por id de usuario te salen millones de carpetas con ficheros enanos
