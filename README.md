# Stanford CS329A · Agentes de IA que mejoran con la experiencia

Guía de estudio en castellano de los nueve vídeos publicados por Stanford Online. Cada capítulo reúne los métodos, su motivación, ejemplos vinculados a los casos de las clases, limitaciones y lecturas. Los ejemplos marcados como didácticos ilustran el método con datos simplificados. Los enlaces con minutos abren el tramo correspondiente del vídeo.

[Programa oficial y lecturas](https://cs329a.stanford.edu/)

Cada lección abre con el resumen original de la conversación sobre el contenido del vídeo, un desarrollo ampliado, ejemplos didácticos y un índice completo de capítulos del vídeo con enlaces temporales.

## Índice

| Capítulo | Contenido |
|---|---|
| [01 · Panorama del curso](01-panorama.md) | Escala, adaptación de modelos y patrones de agentes |
| [02 · Cómputo de inferencia](02-computo-inferencia.md) | Muestreo, revisiones, presupuesto y Archon |
| [03 · Verificación robusta](03-verificacion.md) | Supervisión del resultado y del proceso, Math-Shepherd y Weaver |
| [04 · Herramientas, código y feedback](04-feedback.md) | ReAct, RLEF y Constitutional AI |
| [05 · Planificación y razonamiento](05-planificacion.md) | LATS, SPRINT y SWiRL |
| [06 · Escalado del entrenamiento](06-entrenamiento-rl.md) | STaR, GRPO y DAPO |
| [07 · Investigación profunda](07-busqueda-profunda.md) | AlphaCode, Search‑o1 y calibración |
| [08 · Evaluación de agentes](08-evaluacion.md) | METR, GDPval y DeepScholar-Bench |
| [09 · Investigación futura](09-investigacion-futura.md) | Diversidad, meta-verificación, currículo e inteligencia por vatio |
| [10 · Anexo comparativo: Prolog y LLMs](10-prolog-y-llms.md) | Estudios relacionados, cifras publicadas, dos gráficos y protocolo de comparación |

## Cómo se conectan las lecciones

1. Generar distintas soluciones aumenta la probabilidad de encontrar un acierto. La verificación determina cuánto de esa cobertura se convierte en aciertos entregados.
2. Las herramientas dan al agente observaciones sobre el mundo o la ejecución de su código. La planificación decide cuándo explorar, reintentar, paralelizar o terminar.
3. Las experiencias verificadas pueden convertirse en datos y recompensas para el entrenamiento. Su calidad depende de la diversidad de tareas y de la fidelidad del verificador.
4. La evaluación de un agente requiere medir el trabajo completo, su fiabilidad, el respaldo de sus afirmaciones y los recursos usados.

## Términos para la lectura

| Término | Sentido en la guía |
|---|---|
| Inferencia | Uso de un modelo entrenado con sus pesos fijos |
| SFT | Ajuste supervisado con respuestas o trayectorias objetivo |
| RL | Aprendizaje por refuerzo a partir de recompensas |
| ORM / PRM | Modelo que puntúa el resultado completo / pasos del proceso |
| pass@k | Fracción de tareas con al menos un acierto entre k intentos, o su estimación bajo el protocolo correspondiente |
| Precisión final | Fracción de tareas contestadas correctamente por el sistema completo, según el denominador de cada estudio |
| Trayectoria | Secuencia de pasos, acciones y observaciones de una ejecución |
| Horizonte | Duración de referencia humana de las tareas para un umbral de éxito, en el estudio METR |
| Punto porcentual | Diferencia absoluta entre porcentajes |

Descomprime el ZIP y abre este archivo. Mantén la carpeta `figuras` junto a los Markdown para que se vean los gráficos. El anexo usa cifras publicadas y distingue la comparación empírica del diseño de una posible evaluación adicional.
