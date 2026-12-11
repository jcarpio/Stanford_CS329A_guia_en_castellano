# 01 · Panorama de los agentes que mejoran con la experiencia

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=6YnLB0XbTnI)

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
