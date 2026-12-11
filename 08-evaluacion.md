# 08 · Evaluación de agentes y tareas de largo horizonte

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=8JAqLnTaZu4)

## Resumen original de la lección

La [octava clase de Stanford CS329A, *Agentic Evaluations and Long Horizon Tasks*](https://www.youtube.com/watch?v=8JAqLnTaZu4), aborda **cómo saber si podemos delegar una tarea completa a un agente**. Aakanksha Chowdhery presenta tres evaluaciones que miden aspectos distintos: la fiabilidad al completar tareas largas, la calidad de un entregable profesional y la evidencia que respalda una síntesis científica.

| Minuto | Evaluación | Qué mide |
|---|---|---|
| [4:32](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=272s) | **METR · Horizonte de tareas** | Estima qué duración de trabajo **humano** corresponde a las tareas que un modelo completa con una probabilidad de éxito dada. En los datos de la clase, Claude 3.7 Sonnet alcanzaba unos **59 minutos al 50 % de éxito y 15 minutos al 80 %**. El horizonte al 50 % se había duplicado aproximadamente cada siete meses en la serie estudiada. |
| [27:21](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=1641s) | **GDPval · Calidad del trabajo profesional** | Compara entregables de IA con los de profesionales en tareas de 44 ocupaciones y nueve sectores. El criterio es si el trabajo entregado alcanza un nivel comparable al humano. La prueba parte de un encargo y unos materiales definidos, así que cubre solo parte del trabajo de aclarar peticiones y reunir contexto en una situación real. |
| [51:54](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=3114s) | **DeepScholar-Bench · Síntesis científica** | Evalúa si el agente encuentra los artículos relevantes, recupera sus aportaciones y cita fuentes que realmente respaldan cada afirmación. Incluso cuando se proporcionaron los artículos adecuados, los sistemas analizados recuperaron alrededor de la mitad de los hechos clave. |

**El dato que más cambia la interpretación es el salto del 50 % al 80 % de fiabilidad.** Los 59 minutos de METR describen cuánto tardaría una persona en las tareas de ese nivel, y el modelo solo las completa aproximadamente la mitad de las veces. Para decidir qué puedes delegar, importa el umbral de éxito que necesitas y cómo falla el agente. La clase destaca fallos concretos como elegir mal una herramienta, dar por terminada una tarea antes de tiempo o repetir una acción sin avanzar. [Discusión sobre fiabilidad y fallos, 20:21](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=1221s)

## Esquema de la lección

La clase pregunta cuándo se puede delegar un trabajo de principio a fin. **METR** mide la duración humana de las tareas que un agente completa a una fiabilidad dada. **GDPval** compara la calidad de entregables profesionales. **DeepScholar-Bench** comprueba recuperación, síntesis y citas en revisiones académicas. Los tres evalúan propiedades distintas y pueden complementarse.

| Pasaje | Evaluación | Clave de lectura |
|---|---|---|
| 4:32–22:35 | METR | Horizonte al 50 % y al 80 %, medido en tiempo humano de referencia. |
| 27:21–47:53 | GDPval | Comparación con entregables de profesionales bajo encargos y materiales concretos. |
| 51:54 | DeepScholar-Bench | Encontrar trabajos clave, cubrir sus hechos y respaldar las afirmaciones. |

## METR: tiempo humano y fiabilidad

Se agrupan tareas y se estima cuánto tardaría en completarlas una persona con el perfil apropiado. Se modela la probabilidad de éxito del agente en función de esa duración. El horizonte al 50 % o al 80 % expresa dónde la curva cruza el umbral correspondiente. En los datos históricos de la clase, Claude 3.7 Sonnet se situaba alrededor de 59 minutos humanos al 50 % y 15 minutos al 80 %. El horizonte al 50 % doblaba aproximadamente cada siete meses en la serie estudiada. La extrapolación depende de la selección de tareas, la medición del tiempo humano y el entorno de ejecución.

**Ejemplo didáctico.** Una tarea requiere 30 minutos de una persona y siete minutos de reloj del agente. Su duración para ajustar la curva es de 30 minutos humanos. La latencia del agente puede medirse aparte. Si el mismo agente funciona bien solo en algunos intentos, esa variabilidad es parte del resultado.

## GDPval: calidad profesional

La evaluación incluye 44 ocupaciones en nueve sectores. El modelo recibe un encargo y materiales de referencia y produce un entregable. Expertos comparan su trabajo con el de profesionales. La clase destaca el valor de evaluar archivos y tareas realistas. La hipótesis de que el agente ya dispone de contexto encapsula parte del problema y deja por medir la recopilación de requisitos, las iteraciones con el cliente o los efectos de ejecutar el trabajo en la organización.

**Ejemplo didáctico.** Un informe o una hoja de cálculo se evalúan por completitud, exactitud y utilidad para quien los recibe. El éxito requiere que los datos y las conclusiones sean verificables, además de producir un archivo legible.

## DeepScholar-Bench: síntesis y citas

Evalúa generación de «trabajo relacionado» con material científico reciente. Mide recuperación de referencias pertinentes, cobertura de los conocimientos clave y si las citas sustentan lo que se afirma. El uso de trabajos recientes ayuda a que el banco siga siendo informativo conforme cambian los modelos. El vídeo describe carencias incluso cuando se proporcionan los artículos de referencia: acceder a los documentos deja pendiente la extracción de hechos y la síntesis.

**Ejemplo.** Citar un artículo apropiado para un párrafo no basta para una afirmación cuantitativa. La evaluación debe comprobar si aporta esa cifra, con qué procedimiento y para qué conjunto. Una métrica de cobertura adicional pregunta qué antecedentes esenciales quedaron fuera.

## Diagnóstico de fallos

Conviene registrar abandono prematuro, bucles, selección de herramientas, errores de planificación y entregas incompletas. Casos que pasan una comprobación pero incumplen otra ayudan a elegir la corrección. La duración, la calidad profesional y la fidelidad a las fuentes capturan dimensiones diferentes del sistema.

## Vídeo y referencias

- [4:32 · METR](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=272s), [20:21 · Fiabilidad](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=1221s), [27:21 · GDPval](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=1641s), [51:54 · DeepScholar-Bench](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=3114s).
- METR, [Measuring AI Ability to Complete Long Tasks](https://arxiv.org/abs/2503.14499) y [publicación de METR](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/).
- OpenAI, [GDPval](https://openai.com/index/gdpval/) y [conjunto publicado](https://huggingface.co/datasets/openai/gdpval).
- [DeepScholar-Bench](https://arxiv.org/abs/2508.20033), [repositorio](https://github.com/guestrin-lab/deepscholar) y [clasificación](https://guestrin-lab.github.io/deepscholar-leaderboard/).
- [SWE-bench](https://github.com/SWE-bench/SWE-bench) y [RE-Bench](https://github.com/METR/RE-Bench).

## Desarrollo adicional

### Qué significa un horizonte

El horizonte resume una curva que relaciona duración humana y probabilidad de éxito. Un agente puede acertar algunas tareas más largas y fallar otras más cortas. El umbral es una estimación a partir del conjunto evaluado. El vídeo cita aproximadamente 59 minutos humanos al 50 % y 15 al 80 % para Claude 3.7 Sonnet en esa serie. La comparación no predice cuánto durará el agente de reloj ni su fiabilidad en un dominio ajeno al banco.

**Ejercicio.** Si un asistente resuelve 16 de 20 tareas cortas y 10 de 20 largas, una cifra global del 65 % oculta la diferencia. Para decidir qué trabajos delegar, conserva la duración y la clase de tarea, e informa de fallos que impiden completar el encargo. Los umbrales de delegación se pueden fijar según cuánto cuesta reparar un error.

### Calidad de entregables y contexto profesional

GDPval amplía el foco a actividades económicas, con 44 ocupaciones en nueve sectores. Las tareas suministran encargos y materiales y se califican frente a trabajo profesional. La descripción de Stanford cita tasas de victoria de 12,4 % de GPT‑4o y 47,6 % de Claude Opus 4.1 en el corte presentado. Conviene conservar la definición de victoria: esa cifra no equivale por sí sola a una tasa general de automatización o a una mejora de productividad en una organización.

**Ejemplo.** En una hoja de cálculo profesional se pueden revisar las fórmulas, el uso correcto de los datos, el formato y la completitud del entregable. También conviene ensayar qué sucede con requisitos ambiguos o archivos faltantes, porque el benchmark puede proporcionar ese contexto ya reunido.

### Una cita correcta exige dos controles

Para DeepScholar-Bench, un asistente puede recuperar artículos pertinentes y aun así dejar fuera un trabajo fundacional o atribuirle una afirmación que no figura en él. La cobertura de referencias pregunta qué trabajos debían aparecer. La verificación de citas comprueba qué sustenta cada fuente. El vídeo insiste en que incluso suministrando los artículos de referencia persisten omisiones de hechos importantes.

### Diagnosticar fallos de trayectoria

Un agente que repite la misma consulta sin evidencia nueva necesita un criterio de progreso. Uno que termina antes de revisar todos los documentos necesita una condición de finalización. Uno que invoca la herramienta equivocada requiere mejorar la selección. Los tres pueden tener la misma tasa de fallo pero exigen cambios diferentes. Registrar la causa de cada caso permite comparar reparaciones en evaluaciones de seguimiento.

## Índice completo del vídeo

- [0:00 · Introducción a la evaluación de agentes](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=0s)
- [1:38 · Medición del progreso](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=98s)
- [4:32 · Horizonte temporal de METR](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=272s)
- [7:59 · Análisis de tendencias](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=479s)
- [13:46 · Factores de mejora](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=826s)
- [20:21 · Fiabilidad y fallos](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=1221s)
- [22:35 · Validación y límites](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=1355s)
- [27:21 · GDPval y valor económico](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=1641s)
- [33:46 · Resultados de GDPval](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=2026s)
- [37:27 · Trabajo profesional y contexto](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=2247s)
- [47:53 · Comparación de evaluaciones](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=2873s)
- [51:54 · DeepScholar-Bench y síntesis](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=3114s)
- [58:38 · Resumen y perspectivas](https://www.youtube.com/watch?v=8JAqLnTaZu4&t=3518s)
