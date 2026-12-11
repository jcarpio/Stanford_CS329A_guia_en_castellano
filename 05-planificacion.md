# 05 · Planificación y razonamiento en varios pasos

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=Ml_fp9XkB8Y)

## Resumen original de la lección

La [quinta clase de Stanford CS329A, *Planning and Multi-Step Reasoning*](https://www.youtube.com/watch?v=Ml_fp9XkB8Y), parte del ciclo de la clase anterior —actuar, observar y ajustar— y añade una pregunta: **¿cómo decide un agente qué caminos explorar, qué tareas ejecutar en paralelo y cuándo tiene información suficiente para terminar?** Azalia Mirhoseini presenta tres trabajos que abordan partes distintas de ese problema.

| Minuto | Técnica | Qué aporta |
|---|---|---|
| [0:00](https://www.youtube.com/watch?v=Ml_fp9XkB8Y) | **LATS · Explorar varios planes** | Usa búsqueda de árbol de Monte Carlo para explorar secuencias alternativas de acciones. El agente incorpora las observaciones del entorno, puntúa los caminos prometedores y aprovecha la información de intentos fallidos. La clase señala dos límites: el coste de explorar y la dificultad de volver atrás cuando una acción es irreversible. |
| [23:32](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=1412s) | **SPRINT · Ejecutar en paralelo** | Entrena un modelo para alternar rondas de planificación y ejecución. El planificador identifica subtareas independientes, varios ejecutores las resuelven a la vez y el planificador usa sus resultados para decidir la siguiente ronda. El objetivo es reducir el tiempo de respuesta aprovechando las partes del razonamiento que pueden avanzar simultáneamente. |
| [50:29](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=3029s) | **SWiRL · Aprender a actuar en varios pasos** | Genera trayectorias sintéticas con acciones y observaciones de herramientas y las reutiliza para entrenar al modelo mediante aprendizaje por refuerzo. El objetivo es enseñarle cuándo consultar una herramienta, cómo recuperarse de un error y cuándo terminar, sin tener que ejecutar las herramientas en directo durante el ajuste. |

El resultado más llamativo está en [1:09:51](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=4191s). Al aumentar los ejemplos sintéticos de **búsqueda y respuesta a preguntas**, SWiRL también mejoró en los problemas **matemáticos** evaluados. Es una señal de que parte de lo aprendido sobre cómo encadenar pasos y usar herramientas puede transferirse a otras tareas.

## Esquema de la lección

El agente debe decidir qué caminos explorar, qué subtareas ejecutar juntas y cuándo terminar. **LATS** usa un árbol de búsqueda para elegir acciones a partir de observaciones. **SPRINT** entrena a un modelo para intercalar planificación y ejecución paralela. **SWiRL** reutiliza trayectorias sintéticas para aprender un comportamiento de varios pasos. El vídeo destaca un resultado de transferencia: aumentar los ejemplos de búsqueda y respuesta a preguntas mejoró el rendimiento en los problemas matemáticos evaluados.

| Pasaje | Trabajo | Qué cambia |
|---|---|---|
| 0:00–20:35 | LATS | La política de exploración y la capacidad de reconsiderar una rama. |
| 23:32 | SPRINT | La estructura temporal de ejecución del razonamiento. |
| 50:29 | SWiRL | Los pesos del modelo mediante aprendizaje sobre secuencias de acciones. |
| 1:09:51 | Transferencia | El modelo entrenado en HotpotQA también mejora en pruebas de matemáticas. |

## LATS: buscar secuencias de acciones

Language Agent Tree Search extiende el ciclo de razonamiento y acción con búsqueda de árbol de Monte Carlo. Un nodo representa un estado o trayectoria parcial. El método selecciona una rama equilibrando exploración y aprovechamiento, genera acciones candidatas, observa el entorno y usa estas señales para valorar los nodos. Las recompensas obtenidas actualizan la valoración de los predecesores. La reflexión sobre intentos fallidos aporta contexto a expansiones posteriores.

**Ejemplo basado en los entornos estudiados.** En una compra simulada, una rama explora un producto cuyo precio cumple las condiciones y otra busca un producto de la talla correcta. Las observaciones permiten valorar qué rama necesita una consulta adicional. Una compra real exige tratar la confirmación como una acción con efectos. La búsqueda funciona mejor cuando se puede ensayar en un simulador o en etapas reversibles.

## SPRINT: el camino crítico del razonamiento

Se reorganizan trayectorias secuenciales en rondas de planificación y ejecución. Para preparar datos de ajuste se separan componentes y se estructuran sus dependencias. En ejecución, un planificador reparte subtareas independientes, recupera sus resultados y formula la siguiente ronda. El artículo reporta hasta alrededor de un 39 % menos de tokens secuenciales para problemas de matemáticas con más de 8.000 tokens de salida, en su configuración. Tokens secuenciales, coste total y tiempo real son métricas distintas: el paralelismo requiere capacidad y añade coordinación.

**Ejemplo didáctico.** Comprobar un caso límite y derivar una cota general son trabajos independientes si ambos tienen el mismo enunciado. La prueba final sí depende de sus resultados. El plan puede ejecutar las comprobaciones en paralelo y dedicar una segunda ronda a integrarlas.

## SWiRL: convertir experiencias en datos de entrenamiento

Se generan trayectorias de varios pasos con razonamiento, acciones, observaciones y respuestas finales. Se descomponen en subtrayectorias ligadas a cada acción, se filtran y se usan en aprendizaje por refuerzo. Las observaciones se obtienen durante la generación de los datos. El ajuste posterior reutiliza ese material y evita depender de herramientas vivas en cada actualización. La clase destaca que una fase de entrenamiento sobre HotpotQA con búsqueda produjo mejoras en tareas matemáticas de evaluación. En el artículo, la mejora en GSM8K zero-shot del ejemplo transferido fue relativa, del 16,9 %.

**Ejemplo didáctico.** Si una primera búsqueda no encuentra una entidad, una trayectoria útil registra esa observación y cambia la consulta. Otra termina cuando la evidencia ya es suficiente. Ambas enseñan decisiones de control además del resultado final.

## Vídeo y referencias

- [0:00 · LATS](https://www.youtube.com/watch?v=Ml_fp9XkB8Y), [20:35 · Discusión de límites](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=1235s), [23:32 · SPRINT](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=1412s), [50:29 · SWiRL](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=3029s).
- Zhou et al., [LATS](https://arxiv.org/abs/2310.04406) y [repositorio](https://github.com/lapisrocks/LanguageAgentTreeSearch).
- Biju et al., [SPRINT](https://arxiv.org/abs/2506.05745) y [repositorio](https://github.com/ShayanTalaei/SPRINT).
- Goldie et al., [SWiRL](https://arxiv.org/abs/2504.04736) y [actas de COLM](https://proceedings.colm.cc/paper_files/paper/2025/hash/9b01333262789ea3a65a5fab4c22feae-Abstract-Conference.html).

## Desarrollo adicional

### La búsqueda como secuencia de decisiones

En una búsqueda de árbol cada nodo registra un prefijo y sus observaciones. La política de selección equilibra probar ramas poco visitadas y continuar por las que tienen mejores resultados. La expansión propone acciones alternativas; la evaluación estima sus posibilidades y los resultados actualizan los nodos anteriores. El agente usa la reflexión sobre un fracaso para evitar repetirlo. La comparación con una sola trayectoria ReAct permite preguntar cuánto aporta la búsqueda y cuánto cuesta.

**Ejemplo.** Un comprador simulado debe cumplir talla, precio máximo y color. Una rama comprueba el precio de un artículo; otra verifica la talla de otro. Un producto atractivo que incumple una condición puede recibir una valoración baja y dejar espacio a una rama aún poco visitada. En un entorno real conviene distinguir exploración de una acción que cambia el estado de forma irreversible.

### Planificar con dependencias

Una trayectoria larga incluye operaciones que dependen entre sí, verificaciones y alternativas independientes. SPRINT estructura los datos como rondas y enseña al planificador a lanzar trabajos simultáneos. En una comparación de velocidad hay que distinguir tokens totales, camino crítico, cola de ejecución y tiempo de síntesis. Si dos tareas paralelas tardan 6 y 9 segundos y reunir sus salidas cuesta 3, el tiempo ideal tras lanzar ambas es 12 segundos, frente a 18 si se hacen en serie. Es un ejemplo de latencia, no una cifra del artículo.

### Entrenar con trayectorias registradas

SWiRL construye ejemplos donde una acción se interpreta en presencia de su contexto anterior. Una trayectoria puede buscar, observar una respuesta incompleta, reformular y terminar. Reutilizar subtrayectorias permite dar tratamiento explícito a esos puntos de decisión sin ejecutar la herramienta en cada actualización de entrenamiento. La generalización depende de que las herramientas nuevas compartan regularidades con las del entrenamiento y se debe comprobar en tareas distintas.

**Ejercicio didáctico.** Anota una trayectoria de búsqueda con tres posibles decisiones en cada paso: consultar, reformular o responder. Identifica qué observación justifica cada decisión. Después cambia el tipo de fuente y comprueba si el criterio sigue funcionando. Una política que termina después de un número fijo de llamadas puede aprobar casos rutinarios y fallar cuando una observación llega antes o después.

## Índice completo del vídeo

- [0:00 · Introducción a LATS](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=0s)
- [2:19 · Método y diseño de LATS](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=139s)
- [7:17 · Implementación y evaluación de LATS](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=437s)
- [20:35 · Debate sobre los límites de LATS](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=1235s)
- [23:32 · Planificación paralela con SPRINT](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=1412s)
- [50:29 · Razonamiento de varios pasos con SWiRL](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=3029s)
