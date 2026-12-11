# 03 · Verificación robusta

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=p7TdPUcPoik)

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
