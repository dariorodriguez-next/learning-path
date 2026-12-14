# AI Orchestration: Fundamentals

Curso gratis de Astronomer Academy de 5 módulos y casi 3 horas, ya me apunté al examen que tengo hasta el 13 de enero y de momento llevo el módulo 1

[Ruta del curso](https://academy.astronomer.io/path/ai-orchestration-fundamentals)

## Módulo 1. Introduction for Data Engineers

La idea del vídeo es que Airflow manda y la IA solo hace tareas pequeñas dentro del DAG con sus retries, logs y validación como cualquier otra tarea, nada de tratar al modelo como una caja mágica

Explican 5 formas de usar IA de menos a más autonomía que son prompt, chatbot, asistente, workflow y agente. Insisten mucho en que meter un LLM en un DAG no lo convierte en agente y que en producción casi todo son workflows con pasos fijos y la IA en uno de ellos

Lo que más me sirvió es lo de cuándo usar IA y cuándo no. La IA se usa para lo que cuesta hacer con reglas como texto desordenado, clasificar en etiquetas o resumir y para cálculos, joins, filtros o validaciones se usa código con reglas duras porque la IA es probabilística y con el mismo prompt te puede dar resultados distintos. Por eso lo que devuelve tambien se valida con código y no con otro prompt

El ejemplo que ponen es el email de un cliente donde la IA clasifica qué quiere, el código comprueba que la etiqueta es válida y según la confianza va a una cola o a revisión manual pero nunca se cancela nada solo

De Airflow destacan las Connections para que el modelo no vea las credenciales, XComs pequeños entre tareas (`label`, `confidence`), retries con cuidado porque cada intento cuesta dinero y los operadores HITL para que una persona apruebe antes de seguir
