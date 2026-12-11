# 04 · Aprender de herramientas y de la ejecución de código

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=Lxh9RF5S-K0)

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
