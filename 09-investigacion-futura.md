# 09 · Líneas abiertas de investigación

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=AyO6wyu4DEg)

## Resumen original de la lección

La [novena y última clase de Stanford CS329A, *Future Research Areas*](https://www.youtube.com/watch?v=AyO6wyu4DEg), plantea qué falta para que los agentes sigan mejorando a partir de su propia experiencia. Aakanksha Chowdhery y Azalia Mirhoseini identifican tres obstáculos: **generar estrategias diversas, verificar resultados difíciles y elegir tareas que enseñen algo nuevo**. También examinan cuánto cómputo y energía exige ese proceso.

| Minuto | Tema | Qué aporta |
|---|---|---|
| [7:00](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=420s) | **Ajuste con varios agentes** | Agentes especializados en generar soluciones y criticarlas producen trayectorias de razonamiento para el entrenamiento. La idea es obtener estrategias realmente distintas, porque repetir un enfoque con otras palabras aporta poca información nueva. |
| [14:47](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=887s) | **DeepSeekMath‑V2 · Verificar al verificador** | Para evaluar una demostración sin una solución de referencia, el verificador argumenta por qué la considera válida o dónde encuentra un fallo. Un segundo nivel evalúa esa crítica. Así, también se puede examinar la evidencia que sustenta el veredicto. |
| [22:47](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=1367s) | **Absolute Zero · Generar el propio currículo** | El modelo alterna entre proponer ejercicios de programación y resolverlos. La ejecución del código proporciona la señal de verificación. A medida que el modelo mejora, el proponente puede plantear problemas más difíciles que sigan aportando aprendizaje. |
| [40:15](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=2415s) | **Inteligencia por vatio** | En el estudio presentado, modelos ejecutables en local de hasta 20.000 millones de parámetros pudieron atender el **88,7 % de las consultas evaluadas**, según el criterio del estudio. La mejora estimada de eficiencia fue de **5,3× en dos años**, combinando avances de modelos y hardware. |

El tramo de [34:55](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=2095s) recoge la pregunta más difícil del curso: **¿cómo aprende el agente cuando comprobar el resultado tarda días o cuesta demasiado?** En diseño de chips o simulación científica, un modelo de recompensa puede aproximar una evaluación costosa. Eso permite probar más alternativas, pero abre la posibilidad de que el agente aprenda a mejorar la puntuación estimada mientras el resultado real apenas mejora.

## Esquema de la lección

La última clase identifica tres cuellos de botella para mejorar mediante experiencia: diversidad de razonamientos, verificación de resultados difíciles y selección de tareas que sigan enseñando. **El ajuste multiagente** diversifica generadores y críticos. **DeepSeekMath‑V2** añade meta-verificación para demostraciones. **Absolute Zero** aprende a proponer y resolver ejercicios verificables. El cierre examina cómo sostener estos sistemas con inferencia eficiente y cómo conservar lo aprendido entre sesiones.

| Pasaje | Línea de investigación | Pregunta abierta |
|---|---|---|
| 7:00 | Ajuste multiagente | ¿Cómo mantener diversidad después de varias rondas de ajuste? |
| 14:47 | DeepSeekMath‑V2 | ¿Cómo justificar el veredicto de un verificador? |
| 22:47 | Absolute Zero | ¿Cómo elegir tareas adecuadas para la capacidad actual del modelo? |
| 34:55 | Verificación costosa | ¿Cómo comprobar qué aprende un agente cuando la evaluación real tarda demasiado? |
| 40:15–51:58 | Inteligencia por vatio y cierre | ¿Qué ejecutar localmente y qué requiere más recursos? |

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

## Desarrollo adicional

### La diversidad que importa

Si todas las instancias se actualizan con las mismas soluciones seleccionadas, pueden converger a los mismos métodos. El ajuste multiagente preserva especialización mediante datos ligados al papel y a las respuestas de cada modelo. La calidad del bucle sigue dependiendo de la señal usada para decidir qué trayectorias conservar. El debate o el voto ofrecen una aproximación y pueden compartir errores.

**Ejemplo.** Dos soluciones llegan al mismo teorema por contradicción y por construcción directa. Un verificador que solo compara la respuesta final asignaría el mismo valor a ambas. Un crítico que inspecciona el supuesto clave de cada vía puede aportar información sobre qué procedimiento reutilizar en problemas nuevos.

### Meta-verificar una objeción

Cuando se revisa una demostración, un veredicto negativo es más útil si identifica una inferencia inválida y demuestra por qué falla. La meta-verificación comprueba la crítica. Esto hace posible evaluar el veredicto con mayor granularidad, aunque una cadena de evaluadores aún puede heredar errores compartidos. Para una prueba de calidad interesa incluir argumentos válidos poco habituales y contraejemplos que parezcan convincentes hasta revisar sus premisas.

### Un currículo adaptable

En Absolute Zero un proponente intenta generar ejercicios verificables en una zona de dificultad que proporcione aprendizaje al resolutor. Predecir la salida de un programa, recuperar una entrada o sintetizar un programa forman tipos de tarea distintos. La ejecución valida el desempeño según el problema construido. Para comprobar transferencia hay que evaluar problemas que no procedan del mismo generador ni de las mismas plantillas.

**Ejercicio.** Si todas las tareas propuestas se resuelven al primer intento, aumenta complejidad o variedad. Si casi ninguna produce un acierto verificable, reduce dificultad o incorpora casos intermedios. Evalúa el resolutor periódicamente en un banco independiente para distinguir progreso en el currículo de progreso en el dominio.

### Verificación cara, energía y aprendizaje continuo

La clase discute simulaciones y otros procesos lentos. Un modelo de recompensa rápido puede guiar la búsqueda y reservar la evaluación real para una muestra representativa. Si los mejores candidatos según el proxy fallan cuando se ejecuta la evaluación de referencia, el bucle de mejora ha explotado el proxy. En sistemas híbridos ocurre un problema de asignación similar: un modelo local cubre tareas sencillas y los casos difíciles se derivan cuando el beneficio compensa la energía, el tiempo y otros costes. La cifra de cobertura del 88,7 % y la mejora de 5,3× pertenecen al estudio presentado, con su mezcla de consultas, hardware y criterios.

El cierre distingue entre recuperar experiencias en contexto, almacenarlas como memoria a largo plazo y actualizar pesos. Las tres vías pueden aprovechar la interacción previa, pero difieren en coste, persistencia y riesgo de conservar un aprendizaje incorrecto.

## Índice completo del vídeo

- [0:00 · Repaso del curso](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=0s)
- [2:36 · Flujos de agentes](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=156s)
- [4:18 · Líneas abiertas](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=258s)
- [7:00 · Ajuste con varios agentes](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=420s)
- [14:47 · DeepSeekMath-V2 y verificación](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=887s)
- [22:47 · Absolute Zero](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=1367s)
- [30:51 · Selección de tareas](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=1851s)
- [40:15 · Inteligencia por vatio](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=2415s)
- [51:58 · Investigación futura y cierre](https://www.youtube.com/watch?v=AyO6wyu4DEg&t=3118s)
