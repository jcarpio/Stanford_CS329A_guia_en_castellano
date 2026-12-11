# 03 · Verificación robusta

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=p7TdPUcPoik)

## Resumen original de la lección

La [tercera clase de Stanford CS329A, *Robust Verification*](https://www.youtube.com/watch?v=p7TdPUcPoik), retoma el problema del vídeo anterior: **si el modelo ya generó una buena solución entre muchas candidatas, ¿cómo conseguimos que el agente la reconozca y la entregue?** La clase recorre cuatro trabajos, desde entrenar un verificador para problemas matemáticos hasta combinar varios evaluadores imperfectos.

| Minuto | Trabajo | Idea principal |
|---|---|---|
| [1:12](https://www.youtube.com/watch?v=p7TdPUcPoik&t=72s) | **Training Verifiers to Solve Math Word Problems** | El modelo genera varias soluciones y un verificador entrenado con ejemplos correctos e incorrectos las puntúa. La puntuación sirve para elegir qué solución entregar. Es el enfoque de **verificación del resultado** (*Outcome Reward Model*, ORM). |
| [21:25](https://www.youtube.com/watch?v=p7TdPUcPoik&t=1285s) | **Let’s Verify Step by Step** | Un **verificador del proceso** (*Process Reward Model*, PRM) puntúa cada paso. Esto permite detectar dónde se tuerce una solución, incluso si termina por casualidad con el resultado esperado. En los experimentos presentados, la supervisión paso a paso mejoró la selección de soluciones matemáticas, a cambio de recopilar anotaciones humanas más detalladas. |
| [37:53](https://www.youtube.com/watch?v=p7TdPUcPoik&t=2273s) | **Math-Shepherd** | Automatiza esas anotaciones. Desde un paso intermedio, genera varias continuaciones y comprueba cuántas llegan a la respuesta conocida. La señal tiene dos límites: una vía válida puede requerir muchos intentos para completarse y una continuación puede acertar pese a un error en un paso anterior. |
| [51:47](https://www.youtube.com/watch?v=p7TdPUcPoik&t=3107s) | **Weaver** | Combina verificadores especializados y LLM que actúan como jueces. Normaliza sus puntuaciones, filtra los evaluadores de baja calidad y pondera los restantes. En los experimentos mostrados, esa combinación mejoró la selección frente al promedio simple en varias tareas difíciles. Su supuesto central es que los verificadores aportan señales complementarias. |

**La distinción que me llevaría de esta clase es qué evidencia aporta cada verificador.** Comprobar el resultado sirve para saber si se alcanzó el objetivo. Comprobar el proceso permite localizar el fallo y decidir desde dónde reintentar. Combinar verificadores aporta valor cuando cada uno puede detectar errores que los demás pasan por alto.

## Esquema de la lección

La verificación robusta intenta reconocer una solución correcta entre muchas candidatas. La clase pasa por cuatro diseños. El primero aprende a elegir una solución según su resultado. El segundo supervisa cada paso de razonamiento. El tercero automatiza esa supervisión mediante continuaciones. El cuarto agrega evaluadores imperfectos con señales complementarias.

| Pasaje | Trabajo | Pregunta |
|---|---|---|
| 1:12 | Training Verifiers | ¿Qué solución completa es correcta? |
| 21:25 | Let’s Verify Step by Step | ¿En qué paso aparece el fallo? |
| 37:53 | Math-Shepherd | ¿Con qué frecuencia se puede terminar correctamente desde este prefijo? |
| 51:55 | Weaver | ¿Qué evidencia conjunta aportan diferentes evaluadores? |

## El resultado y el procedimiento

*Training Verifiers to Solve Math Word Problems* usa soluciones generadas para entrenar un verificador a reconocer respuestas finales correctas. En inferencia se generan varias candidatas y se elige con la puntuación del verificador. GSM8K proporciona problemas de matemáticas expresados en lenguaje natural. El método aprovecha candidatos correctos poco frecuentes que el voto mayoritario podría descartar.

*Let’s Verify Step by Step* compara supervisión de resultado (ORM) y de proceso (PRM). Un ORM puntúa una solución completa. Un PRM aprende a evaluar pasos, con ejemplos humanos en PRM800K. La selección activa de ejemplos dirige el etiquetado a soluciones informativas. La anotación es costosa y depende de cómo se separan los pasos y qué se considera un avance correcto.

**Ejemplo basado en la fracción del vídeo.** Si un desarrollo da correctamente x = 14 y el último paso lo sustituye por 7, puntuar cada paso permite señalar el punto exacto del error. También puede ocurrir que errores intermedios se compensen y el resultado coincida con la respuesta conocida. Esa coincidencia no valida la derivación.

## Math-Shepherd

Para etiquetar un prefijo se generan continuaciones. Una etiqueta binaria indica si alguna alcanza la respuesta conocida y una etiqueta gradual indica la fracción que lo consigue. Un prefijo que conduce a una solución poco habitual puede parecer inviable si se muestrean pocas continuaciones. A la inversa, recuperar un buen resultado tras un paso erróneo puede premiar un prefijo débil. El PRM entrenado así puede seleccionar soluciones durante la inferencia y proporcionar recompensa para ajustar el generador.

**Ejemplo didáctico.** Si dos de tres continuaciones son correctas, la etiqueta binaria vale uno y la gradual vale 2/3. Si ninguna acierta, conviene considerar la dificultad, el número de intentos y la capacidad del generador antes de interpretar el cero.

## Weaver

Combina jueces LLM y modelos de recompensa. Normaliza las puntuaciones, filtra verificadores poco fiables y estima pesos. Un promedio puede mejorar el resultado cuando los errores son diferentes. La ganancia disminuye cuando los verificadores comparten sesgos. La clase compara ajustes supervisados y agregación con supervisión débil, incluido un experimento con pocas etiquetas. El oráculo pass@k se usa como referencia de cobertura alcanzable con selección perfecta.

**Ejemplo.** Un juez puede comprobar coherencia de los pasos y otro inspeccionar el resultado numérico. Si ambos aprenden el mismo atajo, su acuerdo aporta menos evidencia que dos señales con fallos diferentes.

## Vídeo y referencias

- [1:12 · Verificador de resultado](https://www.youtube.com/watch?v=p7TdPUcPoik&t=72s), [21:25 · PRM](https://www.youtube.com/watch?v=p7TdPUcPoik&t=1285s), [37:53 · Math-Shepherd](https://www.youtube.com/watch?v=p7TdPUcPoik&t=2273s), [51:47 · Weaver](https://www.youtube.com/watch?v=p7TdPUcPoik&t=3107s).
- Cobbe et al., [Training Verifiers](https://arxiv.org/abs/2110.14168) y [GSM8K](https://github.com/openai/grade-school-math).
- Lightman et al., [Let’s Verify Step by Step](https://arxiv.org/abs/2305.20050) y [PRM800K](https://github.com/openai/prm800k).
- Wang et al., [Math-Shepherd](https://arxiv.org/abs/2312.08935).
- [Weaver, actas de NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2025/hash/715f48023c26ad210321a4c0da67f27c-Abstract-Conference.html).

## Desarrollo adicional

### Construcción de datos de verificación

Para entrenar un selector de resultado se necesitan soluciones plausibles, aciertos y errores. Si todos los errores son evidentemente inválidos, un verificador puede aprender a reconocer formas superficiales. La prueba importante es si distingue alternativas cercanas: por ejemplo, dos respuestas que usan la misma aritmética pero interpretan de manera distinta una condición. Se puede medir la precisión del verificador sobre un par y su beneficio real al elegir entre muchas generaciones.

En supervisión de proceso, las etiquetas humanas permiten localizar el primer paso incorrecto. También existe ambigüedad: un salto puede ser válido pero estar insuficientemente justificado, y un paso correcto puede seguir a un supuesto ya falso. La política de etiquetado y la unidad evaluada —una línea, un paso o un fragmento— afectan lo que aprenderá el verificador. El conjunto PRM800K permite inspeccionar esa granularidad en los materiales del trabajo.

### Continuaciones y crédito de un paso

Un prefijo puede dar lugar a tres finales: uno correcto y dos incorrectos. Con la etiqueta binaria del ejemplo de Math-Shepherd recibe 1; con una etiqueta gradual, 1/3. Si la frecuencia fuera baja y se toman muy pocas muestras, se puede asignar cero a un prefijo válido. La medida estima la capacidad del generador para completar el problema desde ese estado. Corregir el paso inicial y aumentar el número de continuaciones intervienen sobre problemas diferentes.

### Conjuntos de jueces

Weaver pasa de puntuaciones incompatibles a señales normalizadas. A continuación elimina jueces débiles según las etiquetas disponibles y combina las puntuaciones. La conferencia muestra que añadir jueces por simple promedio no produce una mejora monótona. Con etiquetas se pueden aprender pesos sencillos; cuando escasean, los acuerdos y desacuerdos ayudan bajo supuestos sobre la dependencia de los errores.

**Ejercicio didáctico.** Dos jueces entrenados en fuentes muy parecidas dan 0,95 a una candidata. Un comprobador exacto devuelve que el resultado numérico es falso. Tres votos cuentan tres señales, pero los dos primeros pueden compartir la misma causa de error. Una evaluación útil estima el incremento de acierto que aporta el comprobador en los desacuerdos, además de la tasa global de acuerdo.

### De la selección a la corrección

Si un PRM detecta el primer error, el flujo puede preservar el prefijo válido y regenerar desde ese punto. Para saber si merece la pena, compara un reintento completo con uno localizado usando el mismo presupuesto. Registra precisión final, pasos reescritos y cuántas alertas del PRM resultaron falsas.

## Índice completo del vídeo

- [0:00 · Introducción a la verificación](https://www.youtube.com/watch?v=p7TdPUcPoik&t=0s)
- [1:12 · Entrenamiento de verificadores matemáticos](https://www.youtube.com/watch?v=p7TdPUcPoik&t=72s)
- [21:25 · Supervisión paso a paso](https://www.youtube.com/watch?v=p7TdPUcPoik&t=1285s)
- [37:53 · Anotación automática para un PRM](https://www.youtube.com/watch?v=p7TdPUcPoik&t=2273s)
- [51:55 · Combinación de verificadores imperfectos](https://www.youtube.com/watch?v=p7TdPUcPoik&t=3115s)
