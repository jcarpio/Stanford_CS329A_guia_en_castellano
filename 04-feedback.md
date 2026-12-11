# 04 · Aprender de herramientas y de la ejecución de código

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=Lxh9RF5S-K0)

## Resumen original de la lección

La [cuarta clase de Stanford CS329A, *Learning from Feedback with Tools/Code*](https://www.youtube.com/watch?v=Lxh9RF5S-K0), explica **cómo un agente usa lo que ocurre después de actuar para decidir qué hacer a continuación**. Aakanksha Chowdhery presenta tres enfoques que se distinguen por el origen de esa información: una herramienta, la ejecución de código o una evaluación guiada por principios.

| Minuto | Técnica | Qué aporta |
|---|---|---|
| [2:05](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=125s) | **ReAct (*Reasoning and Acting*)** | El modelo decide qué información necesita, llama a una herramienta, lee lo que esta devuelve y ajusta su siguiente acción. Por ejemplo, puede buscar un dato, detectar que el resultado es ambiguo y reformular la búsqueda. La observación cambia el plan mientras se ejecuta la tarea. |
| [27:40](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=1660s) | **RLEF (*Reinforcement Learning from Execution Feedback*)** | El modelo escribe código, lo ejecuta contra pruebas visibles y usa los fallos para corregirlo. Un segundo conjunto de pruebas, oculto durante la generación, determina la recompensa con la que se entrena el modelo. En el ejemplo de la clase, un tiempo de ejecución excesivo lleva al agente a optimizar su solución. |
| [46:32](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=2792s) | **Constitutional AI** | Las personas definen principios explícitos que guían la crítica y revisión de respuestas. El trabajo usa esas revisiones para el ajuste supervisado y, en una segunda fase, usa preferencias generadas por IA para entrenar un modelo de preferencias y aplicar aprendizaje por refuerzo. |

**La diferencia práctica es qué mejora y cuándo.** ReAct permite corregir el rumbo en la tarea actual sin actualizar los pesos del modelo. RLEF combina esa corrección inmediata con entrenamiento para que el modelo aproveche mejor futuros fallos de ejecución. Constitutional AI usa la crítica guiada por principios como señal de entrenamiento para modificar el comportamiento en tareas futuras.

## Esquema de la lección

La fuente del feedback cambia lo que se puede aprender. ReAct usa la observación devuelta por una herramienta para decidir la siguiente acción. RLEF usa ejecución de código para reparar intentos y generar recompensas de entrenamiento. Constitutional AI utiliza juicios guiados por principios explícitos para revisar respuestas y ajustar modelos.

| Pasaje | Enfoque | Cuándo actúa el feedback |
|---|---|---|
| 2:05 y 12:24 | ReAct | Entre dos acciones de la misma tarea. |
| 27:40 y 37:50 | RLEF | En la revisión del código y en el entrenamiento. |
| 46:32 y 56:03 | Constitutional AI | En la crítica de respuestas y en el ajuste posterior. |

## ReAct

Intercala pasos de razonamiento, acciones y observaciones. Una acción puede recuperar información, consultar una página o interactuar con un entorno simulado. La observación entra en el contexto siguiente y permite cambiar el plan. El artículo evalúa, entre otras tareas, HotpotQA, FEVER y WebShop. La clase discute cómo el efecto de combinar razonamiento y acciones depende de la tarea, de la información disponible y del uso de las observaciones.

**Ejemplo basado en HotpotQA.** Una primera búsqueda identifica la entidad mencionada en la pregunta. Una segunda busca la propiedad solicitada de esa entidad. El agente puede registrar qué documento respalda cada enlace de la respuesta y reformular la consulta si detecta una homonimia.

## RLEF

El modelo genera código y recibe feedback al ejecutar pruebas públicas. Si falla, puede revisar su propuesta en otro turno hasta un límite. Durante el entrenamiento, pruebas privadas que permanecen ocultas al generador determinan la recompensa de la solución. El método usa PPO y estima el crédito a nivel de turno aunque el código se genere token a token. La distinción entre pruebas públicas y privadas da una señal de generalización frente al ajuste a un conjunto pequeño de ejemplos visibles.

**Ejemplo del vídeo.** Una solución para encontrar subcadenas palíndromas supera ejemplos pequeños pero agota el tiempo en una entrada pública. El agente usa ese fallo para reconsiderar la complejidad. Las pruebas privadas determinan si la corrección generaliza a otros tamaños y casos.

## Constitutional AI

Personas formulan principios explícitos que guían la crítica. En la fase supervisada el modelo escribe, critica y revisa una respuesta, y el ajuste aprovecha esas revisiones. En la fase de preferencia, un evaluador de IA elige entre candidatas siguiendo los principios. Esas comparaciones entrenan un modelo de preferencias que proporciona la señal para el aprendizaje por refuerzo.

**Ejemplo basado en el vídeo.** Tras detectar un estereotipo en una respuesta, la crítica señala la frase problemática y la revisión conserva la información que responde a la pregunta. La calidad depende tanto de identificar bien la infracción como de mantener la utilidad del texto revisado.

## Vídeo y referencias

- [2:05 · ReAct](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=125s), [27:40 · RLEF](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=1660s), [46:32 · Constitutional AI](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=2792s).
- Yao et al., [ReAct](https://arxiv.org/abs/2210.03629) y [repositorio](https://github.com/ysymyth/ReAct).
- Gehring et al., [RLEF: Grounding Code LLMs in Execution Feedback with Reinforcement Learning](https://arxiv.org/abs/2410.02089).
- Bai et al., [Constitutional AI](https://arxiv.org/abs/2212.08073) y [materiales de Anthropic](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback).
- Bancos de evaluación: [HotpotQA](https://hotpotqa.github.io/), [FEVER](https://fever.ai/) y [WebShop](https://github.com/princeton-nlp/WebShop).

## Desarrollo adicional

### Cómo leer una trayectoria ReAct

La primera decisión refleja qué evidencia falta. La acción convierte esa decisión en una consulta a un entorno. La observación debe entrar como dato que el agente puede interpretar. Así, una búsqueda vacía puede provocar una consulta alternativa y un resultado ambiguo puede motivar una lectura más detallada. La clase compara esta combinación con configuraciones que solo razonan o que toman acciones con menor explicitud sobre el contexto; la ventaja depende de la tarea y del tipo de error.

**Ejemplo en verificación factual.** Un agente necesita comprobar dos componentes de una afirmación. Recupera un documento que confirma el primero y usa el nombre exacto de la entidad para encontrar el segundo. Si devuelve solo evidencia para la primera mitad, la tarea sigue incompleta aunque la respuesta sea plausible.

### Qué enseñan las pruebas públicas y privadas

Las pruebas públicas son parte de la interacción con el agente. En RLEF, errores de salida o de tiempo de ejecución pueden orientar la revisión en el turno siguiente. Las pruebas privadas quedan ocultas al generador y se usan para la recompensa durante el ajuste. Los conjuntos deben cubrir comportamientos que un candidato podría eludir si memoriza ejemplos visibles. La discusión de la clase sitúa este enfoque en programación competitiva y distingue tareas de repositorio, donde hay que localizar archivos y reconstruir requisitos antes de escribir cambios.

**Ejercicio.** Si un algoritmo solo falla con entradas grandes, una prueba pública pequeña permite comprobar el formato, una pública grande puede señalar un timeout, y una privada de estructura diferente ayuda a comprobar que la optimización generaliza. Registra si el agente mejora dentro del mismo intento y si el modelo ajustado mejora en preguntas nuevas.

### Qué aprende el crítico constitucional

El crítico recibe una respuesta y un principio. Puede localizar un estereotipo, identificar un tono impropio o señalar qué información se puede conservar al revisar. Una fase supervisada aprovecha las revisiones. Posteriormente, comparaciones generadas con los principios alimentan un modelo de preferencias. La clase discute cómo cambian utilidad y seguridad cuando se insisten en las revisiones y qué dificultades plantea actualizar los principios después del ajuste.

**Ejemplo didáctico.** Dos revisiones eliminan una generalización sobre un grupo. La primera también borra la respuesta factual; la segunda conserva los hechos y quita el estereotipo. Una comparación de preferencias puede enseñar la diferencia entre revisar un pasaje y reducir innecesariamente la utilidad de todo el texto.

## Índice completo del vídeo

- [0:00 · Introducción a la clase](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=0s)
- [2:05 · Marco ReAct](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=125s)
- [12:24 · Discusión de ReAct](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=744s)
- [27:40 · RLEF para generación de código](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=1660s)
- [37:50 · Discusión de RLEF](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=2270s)
- [46:32 · Constitutional AI](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=2792s)
- [56:03 · Discusión sobre los principios](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=3363s)
- [1:03:30 · Preguntas y cierre](https://www.youtube.com/watch?v=Lxh9RF5S-K0&t=3810s)
