# 10 · Prolog y LLMs sin Prolog: qué sabemos sobre su precisión

[Índice](README.md)

Este anexo amplía el curso con literatura sobre razonamiento neurosimbólico. **La evidencia directa compara un LLM ajustado para generar y ejecutar Prolog con otro ajuste del mismo modelo base para generar razonamiento textual.** El experimento evalúa problemas aritméticos. Un agente de propósito general con búsqueda, calculadora, Python o varios verificadores es otro sistema y requeriría su propia comparación.

## Qué hace cada sistema

| Sistema | Flujo | Fuentes típicas de error |
|---|---|---|
| LLM con razonamiento textual (CoT) | Interpretar el enunciado, generar la solución en texto y extraer el resultado | Confundir relaciones del enunciado, perder condiciones, calcular mal o extraer otra cifra |
| LLM + Prolog | Traducir a hechos, reglas o restricciones, ejecutar una consulta y devolver su resultado | Formalización incompleta, argumentos invertidos, error de sintaxis, ausencia de solución o búsqueda que excede el presupuesto |
| LLM + Prolog con PROPER | El flujo anterior, con datos de ajuste ampliados mediante permutaciones de programas que los autores construyen para este dominio | Los errores anteriores y sensibilidad a los datos y la política de aumento |
| Agente sin Prolog con herramientas | Consultar fuentes y usar una calculadora, Python u otro motor, según la tarea | Selección de la herramienta, traducción de datos, interpretación de resultados y cobertura de comprobaciones |

La ejecución hace comprobable la respuesta **respecto al programa generado**. El texto original determina si el programa representa el problema correcto. Una forma de medir ambas capas consiste en evaluar por separado la ejecutabilidad, la fidelidad de la formalización y el acierto final. En deducción también importa si los hechos se tratan como exhaustivos y qué significa una consulta sin demostración. Si falta información, la respuesta puede ser «desconocido».

## Evidencia directa: Yang, Chen y Tam (NAACL 2024)

*Arithmetic Reasoning with LLM: Prolog Generation & Permutation* compara tres modelos base de 7B. Las variantes usan ajuste supervisado con LoRA y objetivos de salida distintos. Se mide la coincidencia del resultado con la referencia en GSM8K y GSM-HARD. GSM-HARD sustituye números del conjunto de prueba por números grandes para estresar el cálculo. Los autores indican que consideran respuestas enteras en su evaluación. En el camino Prolog usan búsqueda en haz de tamaño cuatro y ejecución con PySwip. Los porcentajes siguientes se han transcrito de la tabla 1. Los gráficos se han redibujado a partir de esos datos. [Artículo](https://aclanthology.org/2024.naacl-short.61/) · [Tabla 1 en el PDF, página 3](https://aclanthology.org/2024.naacl-short.61.pdf#page=3).

### GSM8K

![Barras de precisión en GSM8K para tres modelos y tres métodos](figuras/gsm8k.png)

| Modelo base | CoT sin Prolog | Prolog | Prolog + PROPER | Prolog − CoT |
|---|---:|---:|---:|---:|
| Llama‑2 7B | 33,8 % | 41,5 % | 51,0 % | +7,7 pp |
| CodeLlama 7B | 37,5 % | 55,0 % | 59,0 % | +17,5 pp |
| Mistral 7B | 58,9 % | 66,3 % | 70,2 % | +7,4 pp |

### GSM-HARD

![Barras de precisión en GSM-HARD para tres modelos y tres métodos](figuras/gsm-hard.png)

| Modelo base | CoT sin Prolog | Prolog | Prolog + PROPER | Prolog − CoT |
|---|---:|---:|---:|---:|
| Llama‑2 7B | 12,0 % | 32,4 % | 37,4 % | +20,4 pp |
| CodeLlama 7B | 13,9 % | 41,6 % | 45,9 % | +27,7 pp |
| Mistral 7B | 30,8 % | 50,6 % | 54,4 % | +19,8 pp |

La mejora media simple de Prolog sobre CoT es **10,9 puntos porcentuales en GSM8K** y **22,6 en GSM-HARD**. Los valores publicados corresponden a configuraciones concretas y mezclan cambios de representación, datos de ajuste y cálculo externo. La columna PROPER añade otra intervención, el aumento de datos. Algunas cifras de PROPER son los máximos de variantes o ensayos reportados por el trabajo y deben leerse junto con las medias de su tabla 2. La tabla 1 no proporciona las predicciones emparejadas que harían falta para calcular aquí un intervalo de confianza para las diferencias. Los dos bancos comparten la estructura de los problemas, por lo que constituyen dos condiciones relacionadas.

## Ejemplos razonados

### Cálculo de una cantidad

«Hay cuatro cajas de siete unidades y se retiran cinco unidades del total». El LLM debe traducir la relación correctamente y el intérprete realiza el cálculo:

```prolog
:- use_module(library(clpfd)).
saldo(Cajas, PorCaja, Retiradas, Total) :-
    Total #= Cajas * PorCaja - Retiradas.
% Consulta: ?- saldo(4, 7, 5, T).
% Resultado esperado: T = 23.
```

Si el enunciado dijera que se retiran cinco **de cada caja**, el programa debería usar `Total #= Cajas * (PorCaja - Retiradas)`. Reutilizar la primera formalización produciría un número exacto para el problema equivocado. Esta diferencia motiva una comprobación entre el enunciado y cada restricción.

### Deducción con evidencia incompleta

Con los hechos «Ana supervisa a Bea» y «Bea supervisa a Carla», una regla recursiva de supervisión indirecta permite derivar que Ana supervisa indirectamente a Carla. Si se pregunta por otra persona ausente de los hechos, la interpretación depende del dominio. En una lista deliberadamente completa, el fallo de la consulta puede servir como respuesta negativa. En un dominio abierto, la falta de una prueba de supervisión puede requerir «desconocido», especialmente si tampoco existe una prueba de la negación.

## Trabajos relacionados y qué demuestran

- **LINC** traduce lenguaje natural a lógica de primer orden y delega en **Prover9**. Sirve de comparación metodológica para separar formalización e inferencia. Sus resultados no se han mezclado con los de Prolog. [Artículo](https://aclanthology.org/2023.emnlp-main.313/) · [GitHub](https://github.com/benlipkin/linc).
- **Logic‑LM** formaliza problemas, invoca solucionadores simbólicos y usa el error de ejecución para revisar la representación. Ilustra la idea de feedback de la clase 4. [Artículo](https://arxiv.org/abs/2305.12295) · [GitHub](https://github.com/teacherpeterpan/Logic-LLM).
- **PAL** genera programas y delega operaciones a Python. Sería un control importante para saber cuánto de la mejora viene de ejecutar cálculos exactos y cuánto del formalismo lógico. [Artículo](https://arxiv.org/abs/2211.10435) · [GitHub](https://github.com/reasoning-machines/pal).
- **Program of Thoughts Prompting** también separa la formulación del problema de la computación de la respuesta en tareas numéricas. [Artículo](https://arxiv.org/abs/2211.12588).
- **Recursos del estudio Prolog:** [conjunto GSM8K-Prolog](https://huggingface.co/datasets/Thomas-X-Yang/gsm8k-prolog), [PySwip](https://github.com/yuce/pyswip), [manual de CLP(FD) de SWI-Prolog](https://www.swi-prolog.org/man/clpfd.html) y [reproducción independiente](https://github.com/artzhuravel/arithmetic-reasoning-llm-prolog-repro).

## Cómo comparar agentes completos

1. **Fijar tareas y referencia.** Incluir cálculo, deducción con hechos incompletos y restricciones con varias soluciones. Añadir paráfrasis y cambios de números manteniendo separadas las familias de problemas entre ajuste y prueba.
2. **Controlar el motor y la orquestación.** Usar el mismo modelo base, los mismos hechos y un presupuesto común. Comparar texto, agente con calculadora o Python, agente con Prolog y Prolog con formalización humana. La última configuración estima el potencial del motor cuando se elimina el error de traducción.
3. **Medir extremo a extremo.** Registrar exactitud sobre todas las tareas, errores de ejecución, capacidad para reconocer indeterminación, ejecutabilidad, coste, latencia y acierto entre las respuestas emitidas. Si un sistema se abstiene, informar también de la cobertura.
4. **Auditar la formalización.** Revisar argumentos, condiciones, unidades y supuestos de mundo abierto o cerrado. Si se utiliza código generado, ejecutar solo un subconjunto autorizado y acotar tiempo y recursos.
5. **Comparar pares.** Conservar la predicción de ambos sistemas por pregunta. Calcular un intervalo por remuestreo emparejado o aplicar McNemar a los desacuerdos binarios. Informar por dominio y dificultad, y seguir el mismo criterio de cómputo entre métodos.

**Conclusión.** La evidencia de la tabla favorece a Prolog en el experimento aritmético estudiado. La extrapolación a agentes completos exige una evaluación que controle el acceso a herramientas y mida también la traducción al formalismo. En un sistema híbrido, el LLM puede aportar interpretación semántica y Prolog puede aportar deducción o cálculo comprobable sobre una representación explícita.

## Lectura adicional de los resultados

La mayor diferencia absoluta de la tabla entre Prolog sin el aumento PROPER y CoT aparece en CodeLlama sobre GSM-HARD: **41,6 % frente a 13,9 %, +27,7 puntos**. En GSM8K ese mismo modelo mejora **17,5 puntos**. Mistral parte de la puntuación textual más alta y conserva la mejor precisión absoluta del estudio. Esto distingue dos preguntas: qué método da el mayor incremento para un modelo y qué sistema alcanza la mayor precisión final.

GSM-HARD estresa el cálculo con números mayores manteniendo una estructura de problemas relacionada con GSM8K. El contraste ayuda a localizar un tipo de fallo del razonamiento textual. Para investigar el efecto específico del lenguaje Prolog habría que añadir un control con un intérprete alternativo, pues ambos sistemas podrían descargar operaciones aritméticas en un motor exacto.

### Ejemplo hipotético de comparación emparejada

Supongamos 100 problemas y estos resultados, inventados solo para ilustrar el método.

| Mismo problema en ambos sistemas | Número |
|---|---:|
| Ambos aciertan | 55 |
| Solo acierta el agente con Prolog | 15 |
| Solo acierta el agente sin Prolog | 5 |
| Ambos fallan | 25 |

La precisión sería 70 % y 60 %, respectivamente. La diferencia es de 10 puntos y depende de los **20 casos discordantes**, que un análisis emparejado aprovecha. Si se publican únicamente las dos medias, se pierde la información sobre cuáles son los casos que cambian. Esta tabla no se ha usado en los gráficos.

### Diagnóstico de fallos por capa

| Observación | Pregunta que conviene resolver |
|---|---|
| El programa se ejecuta y devuelve un número equivocado | ¿La formalización conserva las relaciones del enunciado? |
| El programa es correcto con los hechos conocidos pero omite uno | ¿Falló la recuperación de hechos o su traducción? |
| Prolog devuelve varias soluciones | ¿La pregunta admite varias respuestas o falta una condición? |
| El agente verbaliza un resultado distinto del devuelto por el motor | ¿La etapa final copia el valor y conserva sus unidades? |
| El LLM textual acierta y el programa no se ejecuta | ¿Puede una revisión guiada por el diagnóstico recuperar el caso dentro del presupuesto? |

Para separar esos efectos, una evaluación puede conservar en cada fila el enunciado, la versión del modelo, el programa o respuesta textual, el resultado del intérprete, la respuesta final y la etiqueta de error. Los casos con ambigüedad se pueden anotar con un criterio explícito de abstención. Los resultados del estudio original siguen siendo la referencia empírica de los gráficos de este anexo.
