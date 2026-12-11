# 02 · Escalado del cómputo durante la inferencia

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=-Ggc37xLj_Y)

## Resumen original de la lección

La [segunda clase de Stanford CS329A](https://www.youtube.com/watch?v=-Ggc37xLj_Y) profundiza en la pregunta que dejó abierta la primera: **si podemos dedicar más cómputo a una respuesta, ¿conviene generar más soluciones, revisar la que ya tenemos o invertir ese esfuerzo en verificarla?** La respuesta depende de la dificultad de la tarea y de lo bien que podamos reconocer un acierto. Todo esto ocurre durante la inferencia, con los pesos del modelo fijos.

| Minuto | Idea | Qué muestra la clase |
|---|---|---|
| [1:11](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=71s) | **Muestreo repetido** | *Large Language Monkeys* mide cuántos problemas tienen al menos una solución correcta después de varios intentos. En algunos experimentos de matemáticas y código, modelos más pequeños con muchos intentos alcanzaron mayor cobertura que modelos más potentes con un solo intento. Las curvas permiten estimar cuántos intentos requiere un objetivo de cobertura en tareas similares. |
| [15:38](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=938s) | **Brecha entre generación y verificación** | Una respuesta correcta puede aparecer solo una o dos veces entre miles de intentos. La votación por mayoría favorece la respuesta más frecuente y puede perder justo ese acierto. Los evaluadores aprendidos también dejan parte de la cobertura sin aprovechar. |
| [26:55](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=1615s) | **Explorar en paralelo o revisar en secuencia** | Puedes generar soluciones independientes, revisar un borrador en varias rondas o combinar ambas estrategias. Un evaluador puede puntuar la respuesta final o cada paso intermedio. Puntuar los pasos permite decidir qué vías merece la pena seguir explorando. |
| [37:00](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=2220s) | **Asignar cómputo según la dificultad** | En los experimentos presentados, la revisión secuencial fue competitiva en problemas fáciles. En los difíciles, la mejor combinación de revisión y exploración varió. Para los casos más exigentes, los modelos más capaces conservaron una ventaja con los presupuestos estudiados. |
| [45:47](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=2747s) | **Archon** | Busca automáticamente cómo combinar modelos y operaciones como generar, fusionar y evaluar respuestas para maximizar la calidad con un presupuesto de inferencia dado. |

**El resultado más importante es la diferencia entre cobertura y acierto final.** Si generas 100 soluciones y una es correcta, ese problema cuenta como cubierto. El usuario solo recibe el acierto si el sistema consigue elegir esa solución. Por eso, antes de aumentar el número de intentos, interesa medir cuánto mejora **la respuesta que realmente se entrega**.

## Esquema de la lección

La clase pregunta cómo gastar un presupuesto adicional: generar soluciones independientes, revisar el borrador o verificar con más cuidado. *Large Language Monkeys* mide cobertura. El trabajo de escalado óptimo compara estrategias según la dificultad. Archon automatiza la búsqueda de una configuración de inferencia. **El criterio operativo es cuánto mejora la respuesta que recibe el usuario.**

| Pasaje | Aportación |
|---|---|
| 1:16 y 4:49 | Aumentar intentos revela aciertos poco frecuentes y permite ajustar curvas de cobertura. |
| 7:33–15:38 | La distribución de dificultades determina la forma de la curva. Las pruebas y verificadores automáticos ofrecen una señal útil donde existen. |
| 15:38 | La cobertura con selección ideal puede seguir creciendo cuando el voto mayoritario ya se ha estancado. |
| 26:55–39:17 | Revisión secuencial, muestreo paralelo y evaluadores de proceso permiten asignar el cómputo de distintas maneras. |
| 45:38 | Archon busca combinaciones de modelos y operaciones dentro de un presupuesto. |

## Muestreo y cobertura

En *Large Language Monkeys* se genera un conjunto de respuestas independientes para cada problema. La cobertura, también llamada pass@k en este contexto, mide si hay al menos un acierto entre k intentos. El sistema desplegado necesita además un selector. Si el acierto es infrecuente, la mayoría puede elegir sistemáticamente el mismo error. Los experimentos muestran curvas previsibles de cobertura frente a muestras en varios modelos y conjuntos, dentro de los regímenes estudiados.

**Ejemplo didáctico.** Si un generador tiene probabilidad p = 0,10 de acertar un problema y los intentos son independientes, la probabilidad de encontrar algún acierto con diez intentos es 1 − 0,9¹⁰ ≈ 65,1 %. Para convertir esa cobertura en precisión final hace falta reconocer el acierto. En código, unas pruebas unitarias ayudan a descartar candidatas, pero su capacidad depende de los casos cubiertos.

## Revisión, búsqueda y presupuesto

El muestreo paralelo permite probar estrategias independientes y aprovechar concurrencia. La revisión secuencial usa un borrador como punto de partida y puede reparar fallos concretos. Los métodos basados en árbol exploran algunos pasos intermedios según sus puntuaciones. Un evaluador de resultado puntúa la respuesta completa y un evaluador de proceso puede guiar la elección de prefijos prometedores.

En el estudio de Snell y colaboradores, el mejor uso del presupuesto depende de la dificultad relativa al modelo. La revisión secuencial fue competitiva en problemas fáciles. Los casos difíciles mostraron más variación y los modelos más capaces conservaron ventajas en los más exigentes bajo los presupuestos estudiados. El coste de inferencia se paga al resolver cada consulta. El coste de entrenar se puede distribuir entre muchas consultas.

**Ejemplo de asignación.** En un problema matemático con un error aritmético identificable se puede revisar un solo borrador. Si la primera formulación no progresa, se pueden probar por separado una solución algebraica y una enumeración. La comparación debe registrar exactitud final, coste de verificación y latencia, además de cobertura.

## Archon

Trata el flujo de inferencia como un diseño que se puede buscar. Recibe modelos y operaciones disponibles, tareas objetivo y presupuesto. Explora configuraciones que combinan generación, fusión, puntuación, verificación y selección. Una configuración optimizada en un dominio debe volver a evaluarse antes de asumir que funciona en otro.

## Vídeo y referencias

- [1:11 · Muestreo repetido](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=71s), [15:38 · Brecha de verificación](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=938s), [26:55 · Revisión y búsqueda](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=1615s), [45:47 · Archon](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=2747s).
- Brown et al., [Large Language Monkeys](https://arxiv.org/abs/2407.21787) y [sitio del trabajo](https://scalingintelligence.stanford.edu/).
- Snell et al., [Scaling LLM Test-Time Compute Optimally Can Be More Effective Than Scaling Model Parameters](https://arxiv.org/abs/2408.03314).
- Saad-Falcon et al., [Archon](https://arxiv.org/abs/2409.15254) y [repositorio](https://github.com/ScalingIntelligence/Archon).
- Schaeffer et al., [How Do Large Language Monkeys Get Their Power (Laws)?](https://arxiv.org/abs/2502.17578).

## Desarrollo adicional

### Dificultad, diversidad y saturación

Para una tarea con probabilidad individual p, la expresión 1 − (1 − p)ᵏ sirve de modelo simple bajo independencia. Sobre un conjunto con dificultades heterogéneas se promedian curvas distintas. Los problemas con p alto se resuelven pronto y los que tienen p muy bajo explican la cola. Aumentar la diversidad del muestreo puede aportar nuevas vías. Si el mismo error aparece en casi todos los intentos, la mejora se reduce.

**Caso de contraste publicado en la clase.** El voto mayoritario funciona mejor en ejercicios en los que muchos intentos convergen al acierto. En ejemplos difíciles de MATH, la respuesta correcta puede aparecer solo unas veces entre miles y perder frente a un error repetido. Una regla determinista puede detectar aciertos en ciertos dominios, pero un juez aprendido introduce sus propios errores y requiere evaluación fuera de los datos utilizados para ajustarlo.

### Qué medir al comparar estrategias

| Configuración | Cómputo principal | Qué puede fallar |
|---|---|---|
| Diez intentos independientes | Diez respuestas y su clasificación | Candidatos repetidos o un evaluador que prefiere errores comunes |
| Cinco revisiones de un borrador | Cinco pasos dependientes | Anclaje al planteamiento inicial |
| Explorar prefijos y continuar los mejores | Generación parcial y verificación intermedia | Poda temprana de un camino raro que sí funciona |
| Enrutamiento por dificultad | Estimación de dificultad y presupuesto adaptativo | Clasificar como fácil un caso que requería más exploración |

Un ORM es suficiente para una comparación final entre soluciones completas. Un PRM puede orientar un haz de búsqueda que conserva solo algunos prefijos. En esa arquitectura es útil evaluar el efecto de la poda: registrar cuántos prefijos correctos quedaron descartados y cuánto cómputo se ahorró.

### Ejercicio de cobertura y selección

En 100 problemas, cuatro intentos producen algún acierto en 68. Un selector entrega 59 correctos. Con ocho intentos, la cobertura sube a 76 y el selector acierta 60. La segunda configuración gana ocho puntos de cobertura y uno de precisión final. Con esos datos, una comparación sensata es conservar cuatro intentos, mejorar el selector y volver a medir con el mismo conjunto. El ejemplo ilustra por qué una curva de cobertura alta puede justificar trabajo de verificación antes de gastar más en generación.

## Índice completo del vídeo

- [0:00 · Introducción a la inferencia](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=0s)
- [1:16 · Muestreo masivo en Large Language Monkeys](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=76s)
- [4:49 · Leyes de escala en inferencia](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=289s)
- [7:33 · Fundamentos de las curvas de cobertura](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=453s)
- [11:30 · Verificación automática](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=690s)
- [12:48 · Dominios y señales de verificación](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=768s)
- [15:38 · Brecha entre generación y verificación](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=938s)
- [19:28 · Preguntas y discusión](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=1168s)
- [26:55 · Estrategias avanzadas de inferencia](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=1615s)
- [34:45 · Cómputo óptimo según la tarea](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=2085s)
- [39:17 · Inferencia frente a preentrenamiento](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=2357s)
- [45:38 · Búsqueda de arquitectura con Archon](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=2738s)
