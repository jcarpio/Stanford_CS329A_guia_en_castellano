# 08 · Evaluación de agentes y tareas de largo horizonte

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=8JAqLnTaZu4)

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
