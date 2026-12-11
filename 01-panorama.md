# 01 · Panorama de los agentes que mejoran con la experiencia

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=6YnLB0XbTnI)

## Resumen original de la lección

La primera clase de **Stanford CS329A, *Self-Improving AI Agents***, explica cómo pasar de un LLM que responde una pregunta a un sistema que **planifica, usa herramientas, comprueba el resultado y vuelve a intentarlo si hace falta**. La idea más interesante es que puedes mejorar el resultado de una tarea con el mismo modelo si le das más oportunidades de explorar soluciones y tienes una forma fiable de comprobarlas.

### Las ideas más relevantes

| Minuto | Idea | Qué explica la clase |
|---|---|---|
| [1:58](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=118s) | **Escalar el entrenamiento** | Aumentar los datos, los parámetros y el cómputo permitió reducir la pérdida de predicción. Los modelos más grandes también mostraron mejores resultados al resolver tareas a partir de unos pocos ejemplos y, en los experimentos presentados, aprovecharon mejor las instrucciones de razonamiento paso a paso. |
| [21:10](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=1270s) | **Escalar la inferencia** | Con los pesos del modelo fijos, generas varias soluciones y aplicas un verificador. En *Large Language Monkeys*, modelos más pequeños con múltiples intentos llegaron a encontrar una solución correcta para más problemas que GPT‑4o con un único intento en los ejemplos mostrados. |
| [28:53](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=1733s) | **Convertir los aciertos en datos de entrenamiento** | Las soluciones que superan una verificación pueden alimentar un ajuste posterior del modelo. Así, el cómputo invertido hoy en explorar muchas respuestas puede servir para que una versión futura acierte con menos intentos. |
| [45:44](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=2744s) | **Diseñar flujos de agentes** | La clase presenta cuatro patrones: encadenar pasos, elegir una ruta según la tarea, ejecutar subtareas en paralelo y usar un orquestador que planifica y delega. Claude Code y Deep Research ilustran cómo combinar estos patrones con herramientas y comprobaciones. |
| [52:57](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=3177s) | **Completar una tarea de principio a fin** | En programación, el agente debe aclarar la intención, localizar los archivos relevantes, hacer los cambios y ejecutar pruebas. En investigación, el flujo puede buscar fuentes, decidir cuáles son pertinentes y sintetizar sus aportaciones. |

### El matiz más importante del experimento

En *Large Language Monkeys*, la **cobertura** mide cuántos problemas tienen **al menos una respuesta correcta** entre todos los intentos. En algunos casos del vídeo, solo tres o cuatro de 10.000 propuestas eran correctas. Encontrarlas en producción exige un verificador capaz de reconocerlas. En código puedes ejecutar pruebas unitarias. En una síntesis de investigación, un LLM que actúa como juez puede ayudar, pero comprobar si una afirmación está respaldada puede requerir volver a la fuente. Stanford dedica una clase completa a la verificación robusta.

## Esquema de la lección

Stanford empieza con el paso del LLM que responde a un sistema que **planifica, usa herramientas, comprueba el resultado y reintenta**. El vídeo parte de las leyes de escala y del aprendizaje con pocos ejemplos. Después conecta el ajuste para seguir instrucciones con el cómputo en inferencia y la arquitectura de los agentes. Un mismo modelo puede resolver más problemas si explora varias soluciones y dispone de una forma de reconocer los aciertos.

| Pasaje | Idea | Lectura del resultado |
|---|---|---|
| 1:58 | Escala en preentrenamiento | Datos, parámetros y cómputo se relacionan con la pérdida de predicción. |
| 4:10–10:58 | Aprendizaje en contexto y razonamiento | Los ejemplos orientan la tarea y ciertos modelos aprovechan los pasos intermedios. |
| 10:58–19:32 | Ajuste y preferencias | El entrenamiento cambia el comportamiento del modelo al seguir instrucciones. |
| 19:32–28:13 | Cómputo de inferencia | El modelo puede generar más candidatas con los pesos fijos. |
| 28:13–40:49 | Modelos de razonamiento | Los aciertos comprobados se convierten en ejemplos para mejorar versiones futuras. |
| 40:49–58:07 | Flujos y aplicaciones | El sistema combina llamadas, herramientas, decisiones y verificación. |

## Del preentrenamiento al asistente

La clase comienza con tres ejes de escala: datos, parámetros y cómputo. Las leyes empíricas relacionan estos recursos con la pérdida en datos de evaluación. Una pérdida menor mide una mejor predicción en ese conjunto. Para saber si mejora una habilidad concreta hay que medirla en su propia tarea. GPT-3 ilustra el aprendizaje en contexto: una instrucción puede bastar en zero-shot y varios ejemplos pueden orientar la solución en few-shot, con los pesos fijos.

La clase describe cómo el razonamiento en pasos se hizo más útil en los modelos grandes de los primeros estudios. Una explicación escrita puede facilitar la descomposición, aunque la capacidad de formular un argumento convincente y la validez de sus pasos requieren evaluaciones diferentes. Tras el preentrenamiento, el ajuste supervisado enseña a seguir instrucciones con demostraciones. RLHF incorpora preferencias humanas mediante una señal de recompensa. Estos pasos contribuyen a explicar el salto desde la continuación de texto al diálogo orientado a tareas.

**Ejemplo de la sección.** Para resolver un problema verbal, un modelo puede recibir una instrucción directa o varios ejemplos resueltos. Se mide el acierto en el mismo conjunto sin modificar los pesos. Para evaluar el efecto del ajuste supervisado se comparan dos versiones del modelo con esos mismos problemas.

## Distintas formas de mejorar

El cómputo de inferencia puede producir varias candidatas con un modelo fijo. Un verificador selecciona una de ellas. También se pueden conservar trayectorias verificadas para un ajuste posterior. En el primer caso cambia la solución que recibe el usuario. En el segundo cambian los pesos y, potencialmente, el comportamiento en tareas nuevas.

La arquitectura del agente añade llamadas a herramientas, resultados observables y, en ocasiones, estado entre pasos. La clase presenta cuatro patrones:

| Patrón | Función | Ejemplo didáctico basado en la clase |
|---|---|---|
| Encadenamiento | Una salida alimenta la etapa siguiente | Extraer hechos, organizarlos y redactar un informe |
| Enrutamiento | Elegir un procedimiento según la tarea | Enviar una consulta de código a un flujo que puede ejecutar pruebas |
| Paralelización | Resolver trabajos independientes y reunir sus salidas | Buscar por varios subtemas de una revisión |
| Orquestación | Un modelo descompone y delega dinámicamente | Un asistente de programación identifica módulos, reparte análisis y revisa pruebas |

Los ejemplos de Claude Code e investigación profunda muestran tareas con principio y fin: aclarar la intención, consultar archivos o fuentes, ejecutar pasos y verificar resultados. En programación hay señales como compilación y pruebas. En una revisión científica hay que evaluar además cobertura y respaldo de las afirmaciones.

## Ruta por el vídeo

- [1:58 · Leyes de escala](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=118s)
- [7:40 aprox. · Razonamiento y comportamiento emergente](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=460s)
- [21:10 · Muestreo y verificación](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=1270s)
- [45:44 · Patrones de flujo](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=2744s)
- [55:59 · Investigación y asistentes científicos](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=3359s)

## Referencias

- Kaplan et al., [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361).
- Brown et al., [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165).
- Wei et al., [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903).
- Ouyang et al., [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155).
- Brown et al., [Large Language Monkeys](https://arxiv.org/abs/2407.21787).
- Anthropic, [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) y [Claude Code en GitHub](https://github.com/anthropics/claude-code).
- Lu et al., [The AI Scientist](https://arxiv.org/abs/2408.06292) y [código](https://github.com/SakanaAI/AI-Scientist).

## Desarrollo adicional

### Tres presupuestos y tres preguntas distintas

El preentrenamiento invierte recursos para adquirir capacidades reutilizables. El ajuste posterior aprovecha una base y le enseña a responder de formas específicas. La inferencia gasta recursos por consulta para explotar esas capacidades. El curso examina cómo se combinan. Por ejemplo, si un modelo consigue escribir una solución válida una vez cada veinte intentos, aumentar el muestreo puede resolver la consulta de hoy. Si se conservan varias soluciones comprobadas y se entrena una versión posterior, se puede investigar si esta versión acierta con menos intentos en problemas separadamente reservados.

**Ejemplo de few-shot.** Una consigna de clasificación puede incluir «La aplicación pierde cambios → fallo funcional» y «El botón tiene una etiqueta confusa → usabilidad». La respuesta a una tercera entrada depende del contexto que se le muestra. En SFT, esas parejas sirven como datos de ajuste y su efecto puede aparecer en consultas futuras con instrucciones más breves.

### De una respuesta a un flujo observable

Un sistema de investigación puede recibir una pregunta, plantear subpreguntas, lanzar búsquedas independientes, descartar fuentes tangenciales y redactar una síntesis. La última etapa verifica que cada afirmación tenga una cita pertinente. Si la verificación falla, puede pedir otra consulta para la afirmación concreta. En programación, el equivalente comienza por identificar archivos relevantes, aplica un cambio y ejecuta pruebas. Ambas trayectorias admiten dependencias, ramas y un criterio de fin.

| Componente | Dato que produce | Pregunta de evaluación |
|---|---|---|
| Planificación | Subtareas y dependencias | ¿Falta una condición del objetivo? |
| Herramienta | Observación de búsqueda, ejecución o recuperación | ¿Devuelve información suficiente? |
| Verificación | Resultado de una comprobación | ¿La prueba cubre el requisito? |
| Orquestación | Próxima acción, reintento o fin | ¿La decisión aprovecha lo observado? |

### Lectura de las curvas

Las curvas de entrenamiento describen pérdida y las de evaluación suelen mostrar tasas de resolución. Cuando el número de intentos cambia, conviene identificar el denominador y la regla de selección. **Ejercicio.** Un sistema entrega diez respuestas y acierta seis. Entre las alternativas internas hay una respuesta correcta para ocho preguntas. La precisión entregada es 60 % y la cobertura es 80 %. Reentrenar el generador y mejorar el selector son intervenciones distintas. Las clases 2 y 3 se ocupan de medir esa diferencia.

## Índice completo del vídeo

- [0:00 · Introducción y organización](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=0s)
- [1:58 · Tendencias de escala](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=118s)
- [4:10 · Capacidades de modelos grandes](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=250s)
- [6:48 · Razonamiento y comportamiento emergente](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=408s)
- [10:58 · Ajuste y alineamiento](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=658s)
- [14:26 · Componentes del entrenamiento](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=866s)
- [19:32 · Escala durante la inferencia](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=1172s)
- [28:13 · Modelos de razonamiento](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=1693s)
- [34:58 · Rendimiento de los modelos de razonamiento](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=2098s)
- [40:49 · Agentes y flujos de trabajo](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=2449s)
- [50:21 · Aplicaciones de agentes](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=3021s)
- [58:07 · Preguntas y cierre](https://www.youtube.com/watch?v=6YnLB0XbTnI&t=3487s)
