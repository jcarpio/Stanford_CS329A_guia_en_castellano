# 09 · Líneas abiertas de investigación

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=AyO6wyu4DEg)

## Diversidad y ajuste multiagente

El trabajo de Subramaniam et al. parte de un mismo modelo base y especializa distintas instancias con datos derivados de su interacción. Generadores y críticos cumplen funciones diferentes. Los críticos revisan propuestas y los generadores conservan trayectorias que contribuyen a sus propias especializaciones. En el método presentado, el debate y el voto ayudan a construir etiquetas sintéticas. La diversidad puede retrasar la saturación observada cuando se reciclan una y otra vez variantes de las mismas soluciones.

**Ejemplo didáctico.** Si dos generadores resuelven un problema por álgebra y por casos, un crítico puede encontrar un supuesto ausente en la primera solución y un caso omitido en la segunda. Conservar ambas estrategias corregidas puede enriquecer la siguiente ronda.

## Meta-verificación en DeepSeekMath-V2

Una demostración larga puede ser correcta por caminos ausentes de las soluciones de referencia. El verificador formula una crítica localizada y otro nivel examina si esa crítica está justificada. La meta-verificación mejora la señal disponible para entrenar generadores de pruebas. Un fallo compartido entre generador y verificadores sigue pudiendo producir un acuerdo erróneo.

**Ejemplo.** Una crítica afirma que el paso tercero divide por una cantidad que puede ser cero. La meta-verificación debe comprobar si ya se había descartado el cero y si la objeción afecta realmente a la prueba.

## Absolute Zero y elección del currículo

El proponente genera tareas verificables por ejecución, el resolutor intenta completarlas y el sistema usa el resultado para entrenar ambos papeles. La clase describe problemas en los que se predice la salida, se deduce una entrada o se sintetiza un programa. La dificultad debería adaptarse: tareas demasiado fáciles aportan poca novedad y las imposibles ofrecen poca señal de éxito. La ejecución permite etiquetar numerosos casos, dentro del dominio y las reglas del entorno.

## Señales costosas y eficiencia

Cuando un resultado depende de una simulación larga, un evaluador aprendido puede aproximarla y orientar la búsqueda. Si el modelo encuentra candidatos que puntúan bien en la aproximación pero fallan en la evaluación real, el proxy deja de ser fiable. Una comprobación periódica contra el simulador permite medir ese desajuste.

El estudio de inteligencia por vatio presentado atribuye una mejora de eficiencia de 5,3× en dos años a modelos y hardware, y reporta que modelos locales de hasta 20B cubrían el 88,7 % de las consultas evaluadas bajo su criterio. El diseño híbrido puede derivar casos a la nube cuando la calidad local prevista sea insuficiente. La discusión final incluye aprendizaje continuo, memoria de experiencias y optimización de la infraestructura para cargas variables de inferencia.

**Ejemplo didáctico.** En una evaluación de inferencia híbrida, una clasificación corta se prueba en local y los casos ambiguos se derivan a un modelo mayor. Se registra energía por consulta completada con éxito, latencia y tasa de escalado, además del porcentaje de respuestas que se intentaron procesar localmente.

## Vídeo y referencias

- [7:00 · Ajuste multiagente](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=420s), [14:47 · Meta-verificación](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=887s), [22:47 · Absolute Zero](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=1367s), [40:15 · Inteligencia por vatio](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=2415s).
- Subramaniam et al., [Multiagent Finetuning](https://arxiv.org/abs/2501.05707) y [página con materiales y código](https://llm-multiagent-ft.github.io/).
- DeepSeek, [DeepSeekMath‑V2](https://arxiv.org/abs/2511.22570) y [repositorio](https://github.com/deepseek-ai/DeepSeek-Math-V2).
- Zhao et al., [Absolute Zero](https://arxiv.org/abs/2505.03335) y [repositorio](https://github.com/LeapLabTHU/Absolute-Zero-Reasoner).
- [Intelligence per Watt: Measuring Intelligence Efficiency of Local AI](https://arxiv.org/abs/2511.07885). El estudio define la métrica como rendimiento en la tarea dividido por potencia del sistema.
