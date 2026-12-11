# 06 · Escalado del entrenamiento y aprendizaje por refuerzo

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=yVnmHSAy3ck)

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
