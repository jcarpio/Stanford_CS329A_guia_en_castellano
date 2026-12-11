# 06 · Escalado del entrenamiento y aprendizaje por refuerzo

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=yVnmHSAy3ck)

## Resumen original de la lección

La [sexta clase de Stanford CS329A, *Train Time Scaling / Scaling RL*](https://www.youtube.com/watch?v=yVnmHSAy3ck), explica cómo llevar al **entrenamiento** las ideas de las clases anteriores. Durante la inferencia, generar varios intentos puede ayudar a resolver la tarea actual. Durante el entrenamiento, esos intentos y sus puntuaciones pueden servir para **actualizar los pesos del modelo y aumentar sus probabilidades de acertar en tareas futuras**.

| Minuto | Técnica | Qué aporta |
|---|---|---|
| [16:14](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=974s) | **STaR · Aprender de soluciones generadas por el modelo** | El modelo genera explicaciones, se conservan las que llegan a la respuesta correcta y se usan para afinarlo. Si falla, se le puede mostrar la respuesta correcta y pedirle que reconstruya una explicación. El ciclo se repite con el modelo actualizado. Su límite es que **acertar el resultado final solo aporta evidencia indirecta sobre la validez de los pasos**. |
| [40:53](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=2453s) | **DeepSeekMath / GRPO · Aprender comparando intentos** | Para cada problema se generan varias respuestas y se compara la recompensa de cada una con la del grupo. Esa comparación da una señal sobre qué respuestas favorecer durante el entrenamiento y evita mantener un modelo crítico separado, lo que reduce el uso de memoria frente a PPO. |
| [53:06](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=3186s) | **DAPO · Estabilizar el entrenamiento a escala** | Introduce ajustes para mantener la exploración, manejar respuestas demasiado largas y aprovechar mejor los ejemplos. Su *muestreo dinámico* prioriza problemas en los que hay intentos con recompensas distintas. Si todos reciben la misma puntuación, la comparación dentro del grupo aporta poca señal de aprendizaje. |

**La lección que conecta este vídeo con el de verificación robusta es que la calidad de la recompensa condiciona lo que aprende el modelo.** Con una respuesta matemática conocida, comprobar el resultado suele ser fácil. Si además importa que el procedimiento sea válido, necesitas evidencia sobre los pasos. Más cómputo permite generar y comparar más ejemplos, pero una recompensa que solo mide el resultado seguirá favoreciendo cualquier procedimiento que consiga acertarlo.

El tramo de [59:43](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=3583s) muestra cómo se acumulan las mejoras de DAPO al aplicar sus ajustes. Y desde [1:02:02](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=3722s) se compara cuándo tiene sentido empezar con STaR y qué exige pasar a un entrenamiento con aprendizaje por refuerzo.

## Esquema de la lección

Durante la inferencia, los intentos adicionales pueden resolver la pregunta actual. Durante el entrenamiento, los intentos y la verificación modifican los pesos y pueden aumentar el acierto futuro. La clase pasa de **STaR**, que filtra razonamientos para ajuste supervisado, a **GRPO**, que compara recompensas dentro de un grupo, y a **DAPO**, que aborda estabilidad, exploración y respuestas largas.

| Pasaje | Enfoque | Señal que utiliza |
|---|---|---|
| 16:14 | STaR | Soluciones generadas que llegan al resultado esperado. |
| 40:53 | DeepSeekMath y GRPO | Recompensas relativas a otras respuestas de la misma pregunta. |
| 53:06 | DAPO | Señal de grupos informativos más ajustes que controlan la exploración y la longitud. |
| 59:43 | Ablación | Cambio de rendimiento al incorporar los componentes del sistema. |

## STaR: aprender de razonamientos generados

STaR parte de un modelo con cierta capacidad para generar explicaciones. El modelo intenta resolver problemas con respuesta conocida y se conservan razonamientos que coinciden con ella. Si falla, se puede proporcionar la respuesta correcta como pista y solicitar una explicación retrospectiva. Las explicaciones aceptadas se incorporan al ajuste supervisado y el modelo actualizado inicia la siguiente ronda.

**Ejemplo didáctico.** Dada una pregunta de aritmética que el modelo falla, mostrarle el resultado le permite intentar reconstruir la ecuación. Ese dato puede ser útil para el ajuste si la ecuación se valida. Una explicación fabricada para llegar al número esperado enseña un atajo si pasa el filtro.

## DeepSeekMath y GRPO

GRPO genera un grupo de respuestas para un mismo enunciado. Con sus recompensas estima una ventaja relativa y actualiza la política favoreciendo las respuestas con mejor puntuación. Utiliza el grupo como referencia en vez de mantener un crítico de valor separado, lo que reduce memoria respecto al esquema PPO descrito. El modelo entrenado sigue dependiendo de la calidad de la señal y de que las muestras den información diferente.

**Ejemplo didáctico.** Cuatro intentos obtienen recompensas 1, 0, 0 y 1. Los dos aciertos tienen ventaja por encima de la media. Si los cuatro reciben 0 o los cuatro reciben 1, el grupo aporta poca señal comparativa. Una recompensa que mide solo el número final puede favorecer pasos inválidos que acierten por coincidencia.

## DAPO y estabilidad

La clase presenta cuatro cambios principales:

1. Recorte asimétrico para permitir más exploración al actualizar probabilidades.
2. Muestreo dinámico que filtra grupos de aciertos o fallos homogéneos.
3. Pérdida agregada a nivel de token para modificar cómo influyen respuestas de distintas longitudes.
4. Tratamiento explícito de respuestas demasiado largas, con una penalización gradual cerca del límite.

El vídeo muestra una ablación sobre AIME: el punto de partida con GRPO ronda los 30 puntos y la combinación final de cambios llega a 50 en la configuración del experimento. La secuencia incluye filtrado de respuestas largas, recorte asimétrico, penalización gradual, pérdida por token y muestreo dinámico. Es una comparación entre configuraciones del estudio. Una reproducción debe fijar versión del conjunto, presupuesto de generación, política de truncamiento y número de intentos.

**Ejemplo para interpretar una ablación.** Si el acierto aumenta al añadir filtrado, conviene registrar también cuántas muestras se descartaron. Dos configuraciones con el mismo número de actualizaciones pueden haber consumido cantidades distintas de inferencia.

## Vídeo y referencias

- [16:14 · STaR](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=974s), [40:53 · GRPO](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=2453s), [53:06 · DAPO](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=3186s), [59:43 · Ablación](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=3583s).
- Zelikman et al., [STaR](https://arxiv.org/abs/2203.14465).
- Shao et al., [DeepSeekMath](https://arxiv.org/abs/2402.03300) y [repositorio](https://github.com/deepseek-ai/DeepSeek-Math).
- Yu et al., [DAPO](https://arxiv.org/abs/2503.14476) y [página del proyecto](https://dapo-sia.github.io/).
- Schulman et al., [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347).

## Desarrollo adicional

### De los ejemplos difíciles a la racionalización

La primera ronda de STaR obtiene más datos de tareas que el modelo ya sabe resolver. Para incluir ejercicios en los que falla, la racionalización proporciona la respuesta conocida y solicita una derivación. Esta intervención puede ampliar la variedad de datos, pero el prefijo condicionado por la respuesta puede producir explicaciones forzadas. La discusión del vídeo señala que su utilidad cambia entre experimentos y que el modelo necesita capacidad suficiente para construir un argumento útil a partir de la pista.

**Ejemplo.** Un ejercicio tiene respuesta 24 y el primer intento obtiene 18. Mostrar 24 puede ayudar a localizar un factor omitido. Si el modelo introduce una multiplicación sin apoyo en el enunciado, el filtro numérico la aceptaría. Una muestra de verificación del procedimiento revela ese sesgo antes de incorporar las trayectorias.

### GRPO y el origen de la ventaja

El grupo contiene distintas respuestas a la misma pregunta. Comparar su recompensa con la media y normalizar según la dispersión produce una señal relativa. En un grupo ilustrativo con recompensas 1, 0, 0, 1, la media es 0,5 y los dos aciertos tienen desviación positiva. La comparación puede funcionar con recompensas de ejecución o con evaluadores aprendidos. Los segundos se examinan por errores sistemáticos y por sensibilidad a estilos de respuesta.

### Qué limita la estabilidad

Si las respuestas se alargan durante el entrenamiento, aumentan coste y truncamiento. Si se penaliza demasiado el uso de tokens, se pueden desalentar soluciones que necesitan más pasos. DAPO modifica el recorte de probabilidades para mantener exploración, usa grupos con señal diferencial y trata explícitamente las secuencias largas. La ablación de la clase muestra mejoras acumulativas en una configuración de AIME. Para interpretar los resultados conviene registrar distribución de longitudes, tasa de truncamiento, dispersión de recompensas y acierto al mismo presupuesto.

**Ejercicio.** Un cambio mejora precisión con el mismo número de actualizaciones, pero duplica las muestras generadas por lote. Compara ambos métodos por tareas resueltas a igual cómputo de entrenamiento y verifica también cuánto cuesta cada inferencia después del ajuste. Esa comparación responde mejor a la pregunta de escala que el dato de precisión aislado.

## Índice completo del vídeo

- [0:00 · Introducción a la clase](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=0s)
- [0:34 · Razonamiento y escala de cómputo](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=34s)
- [7:40 · Comportamiento de modelos de razonamiento](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=460s)
- [12:43 · Fundamentos de escala](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=763s)
- [16:14 · Entrenamiento iterativo con STaR](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=974s)
- [37:27 · Otros marcos de razonamiento](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=2247s)
- [40:53 · DeepSeekMath y GRPO](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=2453s)
- [46:20 · Ciclos de RL y consistencia](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=2780s)
- [53:06 · DAPO y estabilidad](https://www.youtube.com/watch?v=yVnmHSAy3ck&t=3186s)
