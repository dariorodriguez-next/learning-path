# AI Orchestration: Fundamentals

Curso gratis de Astronomer Academy de 5 módulos y casi 3 horas. Hice el examen el 16 de diciembre y lo aprobé con 63 de 75, tardé unos 46 minutos. El examen también cuesta 150 $ y con el mismo cupón, `iloveairflowsurvey`, me salió gratis

Estuvo entretenido pero no fue tan fácil como el de DAG Authoring, hacía falta prepararlo más

[Ruta del curso](https://academy.astronomer.io/path/ai-orchestration-fundamentals)

## Módulo 1. Introduction for Data Engineers

La idea del vídeo es que Airflow manda y la IA solo hace tareas pequeñas dentro del DAG con sus retries, logs y validación como cualquier otra tarea, nada de tratar al modelo como una caja mágica

Explican 5 formas de usar IA de menos a más autonomía que son prompt, chatbot, asistente, workflow y agente. Insisten mucho en que meter un LLM en un DAG no lo convierte en agente y que en producción casi todo son workflows con pasos fijos y la IA en uno de ellos

Lo que más me sirvió es lo de cuándo usar IA y cuándo no. La IA se usa para lo que cuesta hacer con reglas como texto desordenado, clasificar en etiquetas o resumir y para cálculos, joins, filtros o validaciones se usa código con reglas duras porque la IA es probabilística y con el mismo prompt te puede dar resultados distintos. Por eso lo que devuelve tambien se valida con código y no con otro prompt

El ejemplo que ponen es el email de un cliente donde la IA clasifica qué quiere, el código comprueba que la etiqueta es válida y según la confianza va a una cola o a revisión manual pero nunca se cancela nada solo

De Airflow destacan las Connections para que el modelo no vea las credenciales, XComs pequeños entre tareas (`label`, `confidence`), retries con cuidado porque cada intento cuesta dinero y los operadores HITL para que una persona apruebe antes de seguir

## Módulo 2. Thinking with Dags

Este módulo es todo diseño, sin montar nada, y va con el mismo ejemplo de los emails de clientes que piden la baja. Te enseñan a pasar la frase que te da el jefe a un DAG en 4 pasos, sacar los verbos de la frase como tareas candidatas, decidir cuáles son con IA y cuáles con código, dibujar el DAG y definir qué datos se pasan entre tareas

Lo que no sabía es que no todos los verbos son tareas. En la frase pone que no se hagan cambios automáticos en la cuenta (avoid automatic account changes) y eso no es una tarea sino una regla para todo el DAG, y al clasificar salen tareas nuevas que no estaban en la frase como normalizar los emails y validar lo que devuelve la IA

Lo del contrato de XCom me pareció muy útil. La tarea de IA devuelve siempre los mismos campos (`email_id`, `intent` de una lista cerrada, fecha ISO o `null`, `confidence` de 0 a 1, `needs_review` y un `rationale` corto para que lo lea una persona) y otra tarea con código normal lo comprueba todo. También hay que decidir antes qué pasa si no se cumple, o parar el DAG o mandarlo a una tarea de fallback. Y nada de meter el cuerpo del email o un PDF en el XCom, se pasa la ruta de S3 porque los XComs van a la base de datos de metadatos

Del branching lo que me quedo es que el modelo nunca elige la siguiente tarea porque puede inventarse una que no existe o escribirla mal. El modelo da una etiqueta y un diccionario en tu código la traduce a task ID con `.get(..., "send_to_manual_review")` para que lo raro acabe en revisión manual. Existe `@task.llm_branch` del provider Common AI que limita al modelo a las tareas del DAG, pero prefiero la versión con diccionario porque controlas más

Los retries fue lo más nuevo para mí. Reintentar una tarea de IA te cobra otra vez y te puede dar otra respuesta distinta, así que solo se reintenta lo temporal (timeouts, errores del proveedor) y una vez si devuelve JSON mal formado, pero si la confianza es baja no se reintenta porque la primera respuesta pudo ser la buena. El ejemplo lleva `retries=1`, backoff exponencial, `execution_timeout` de 3 minutos y un pool compartido para todas las tareas de IA para que no se acumulen los reintentos. También explican la clave de idempotencia (id, versión del prompt, modelo y hash de la entrada) para reutilizar el resultado en vez de pagar otra llamada, y `durable=True` en los agentes para que si falla en el paso 5 siga desde ahí

Me ha gustado más que el primero porque ya baja a código de Airflow de verdad. Al final se repite todo el rato la misma idea del módulo 1, la IA interpreta y el código valida, enruta y actúa, pero aquí se ve cómo se hace en un DAG. El quiz era fácil si has visto los vídeos

## Módulo 3. Using LLM in Practice

Aquí ya se monta la tarea de IA con `@task.llm`. La función solo devuelve el prompt y el decorador hace la llamada, las credenciales van en una Connection y al modelo se le pasa el email limpio con lo justo. Si basta con una llamada no hace falta un agente

Para elegir modelo ni el más grande ni el más barato. Apuntas cuántos emails, cuántos tokens y cuántos retries y calculas el peor caso, no la media, porque los hilos largos son los que rompen. Para clasificar sobra con uno rápido tipo Haiku

El system prompt es lo fijo (etiquetas y reglas) y va en su fichero con una versión que subes a mano, y el prompt es el email de cada día

Lo que más me sirvió es el tipado. Sin `output_type` lo que devuelve parece JSON pero es un string, y con un modelo de Pydantic (`Literal` para las etiquetas, confidence entre 0 y 1) si no encaja la tarea falla al momento. Ojo que eso valida la forma y no que acierte, así que la confianza se sigue mirando antes de actuar

Y los ajustes, temperatura a 0 para que el mismo email dé siempre lo mismo y un timeout por llamada más pequeño que el de la tarea. Hay dos retries, `output_retries` si la respuesta no valida y los de Airflow si se cae la llamada. Si nunca valida no subes retries, arreglas el prompt

## Módulo 4. From LLM to Running Agents

Aquí ya pasamos de `@task.llm` a `@task.agent`. Solo hace falta un agente si el modelo tiene que decidir qué buscar y el trabajo es un bucle (mirar, pensar, actuar y volver a mirar), si puedes sacar los datos antes sigues con una llamada normal que es más barato. El bucle entero va dentro de una tarea de Airflow y con `durable=True` si falla en el paso 7 no repite y paga los 6 de antes

Lo importante son los toolsets, la lista cerrada de lo que puede hacer el agente. `SQLToolset` le deja solo ciertas tablas y un máximo de filas, `HookToolset` convierte en tools los métodos de un hook que tú elijas (ojo que si metes un delete lo puede usar) y `MCPToolset` se conecta a un servidor MCP, pero ahí las tools las pone el servidor así que tiene que ser de confianza

Y las skills, que son un markdown con reglas de cómo hacer las cosas (por ejemplo cómo escribir un informe). No dan acceso a nada, así que van siempre junto a uno de los otros toolsets

## Módulo 5. Evaluation

El último va de revisar lo que hace la IA antes de que cuente, y hay dos jueces. Uno es otra IA, que es rápida y barata y vale para mucho volumen con poco riesgo, y el otro es una persona, para lo caro o lo que no se puede deshacer (un reembolso, un email ya enviado). Lo normal es usar los dos, la IA lo filtra todo y lo dudoso se lo sube a una persona

El juez IA es otro `@task.llm` con `output_type` (aprobado y motivo) para que una tarea normal haga el if sin parsear nada. Hay que pasarle siempre el original porque si solo ve el resumen aprueba lo que suena bien aunque sea mentira. Y mejor que sea otro modelo distinto del que escribió, porque si es el mismo se aprueba sus propios fallos

Para el juez humano Airflow tiene operadores que paran el DAG y ponen botones en la web. `ApprovalOperator` es sí o no, `HITLOperator` elegir entre opciones, `HITLBranchOperator` que cada opción vaya por un camino y `HITLEntryOperator` un formulario donde escribes qué está mal y eso se le pasa a la IA para que lo rehaga

Lo que más me quedo es ponerle siempre `response_timeout` y `defaults` con la opción segura, porque si no el DAG espera para siempre o falla de madrugada. Y no meter una persona en todo, solo donde equivocarse sale caro
