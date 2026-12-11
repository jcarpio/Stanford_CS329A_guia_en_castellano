# 07 · Búsqueda de soluciones y agentes de investigación profunda

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=Uni9dqyuuDM)

## Resumen original de la lección

La [séptima clase de Stanford CS329A, *Self-Improvement and Deep Research Agents*](https://www.youtube.com/watch?v=Uni9dqyuuDM), explora **dos formas de mejorar un agente mediante búsqueda**. AlphaCode busca una solución entre programas que el propio modelo genera. Search‑o1 busca evidencia externa y usa lo que encuentra para decidir qué necesita investigar después.

| Minuto | Tema | Qué muestra la clase |
|---|---|---|
| [1:11](https://www.youtube.com/watch?v=Uni9dqyuuDM&t=71s) | **AlphaCode · Buscar entre soluciones** | Para un problema de programación competitiva, genera muchos programas, descarta los que fallan las pruebas disponibles y agrupa los restantes según cómo se comportan con entradas de prueba. Así conserva unas pocas soluciones diversas y evita gastar los envíos en variantes que se comportan igual. |
| [30:07](https://www.youtube.com/watch?v=Uni9dqyuuDM&t=1807s) | **AlphaCode 2 · Mejor generación y selección** | Combina modelos más capaces, un muestreo más diverso y un evaluador que ordena las soluciones. En la comparación mostrada, **unas 100 muestras de AlphaCode 2 igualaron la tasa de resolución que AlphaCode alcanzaba con un millón**. Con un millón de muestras en ambos sistemas, la tasa pasó del 25 % al 43 %. |
| [46:49](https://www.youtube.com/watch?v=Uni9dqyuuDM&t=2809s) | **Search‑o1 · Buscar evidencia en varias rondas** | El agente detecta qué información le falta, formula una consulta y analiza los documentos recuperados para extraer lo pertinente. Después puede reformular la búsqueda según la evidencia obtenida. Ese ciclo permite resolver preguntas cuya respuesta exige conectar información dispersa en varias fuentes. |
| [1:08:59](https://www.youtube.com/watch?v=Uni9dqyuuDM&t=4139s) | **Confianza y alucinaciones** | La probabilidad que el modelo asigna a sus propios tokens puede estar mal calibrada respecto al acierto real. Una respuesta que el modelo genera con mucha confianza puede necesitar comprobación externa. |

**La conexión con las clases anteriores está en cómo se emplea el siguiente intento.** En AlphaCode 2, mejorar los candidatos y su selección reduce cuántos intentos hacen falta. En Search‑o1, cada resultado ayuda a formular una consulta más precisa. En ambos casos, la búsqueda mejora cuando el sistema puede aprovechar lo que ya ha encontrado.

## Esquema de la lección

La clase presenta dos formas de búsqueda. **AlphaCode** explora el espacio de programas que genera un modelo. Filtra por ejecución, agrupa programas con comportamiento similar y elige qué soluciones enviar. **Search‑o1** explora fuentes externas durante una trayectoria de razonamiento. Cada resultado puede aportar evidencia o revelar la necesidad de otra consulta. El cierre analiza por qué la confianza del modelo requiere calibración empírica.

| Pasaje | Tema | Qué se aprende |
|---|---|---|
| 1:11–22:36 | AlphaCode | El muestreo masivo solo resulta útil si quedan candidatos diversos y comprobables. |
| 30:07 | AlphaCode 2 | Una generación y una selección mejores pueden igualar una tasa dada con menos muestras. |
| 46:49 | Search‑o1 | Los huecos en la evidencia gobiernan búsquedas sucesivas. |
| 1:08:59 | Confianza | La probabilidad asignada a la salida no está calibrada automáticamente como probabilidad de acierto. |

## AlphaCode: encontrar una solución entre programas generados

El sistema muestrea programas, elimina los que fallan ejemplos disponibles y agrupa candidatos con comportamientos similares en entradas de prueba. Dos programas con sintaxis diferente pueden comportarse igual y ocupar un mismo grupo. La selección final utiliza un conjunto mucho menor y más diverso que el conjunto generado. En programación competitiva el objetivo es resolver el problema bajo un límite de envíos.

AlphaCode 2 añade una familia de modelos, datos más curados y una puntuación aprendida para clasificar candidatos. En la comparación mostrada, unas 100 muestras de AlphaCode 2 alcanzan una tasa similar a la de AlphaCode con un millón. Aplicando un millón a ambos, la clase cita alrededor del 43 % frente al 25 %. Son tasas de resolución del estudio con sus reglas de selección y evaluación.

**Ejemplo basado en el vídeo.** Tres implementaciones pueden pasar los ejemplos públicos y devolver las mismas salidas frente a pruebas generadas. Conservar una representante deja sitio para otra estrategia. La diversidad de comportamiento ayuda si el fallo de las tres primeras aparece luego en una prueba oculta.

## CodeMonkeys: llevar la búsqueda a repositorios

La clase enlaza los concursos de programación con la resolución de incidencias reales. CodeMonkeys genera varias trayectorias de edición. Dentro de cada trayectoria, el modelo puede redactar un parche y un programa de prueba, ejecutarlos y revisar el cambio. Luego usa pruebas generadas y una etapa de selección para elegir entre parches. Aumentar rondas dentro de una trayectoria escala el cómputo en serie. Aumentar el número de trayectorias escala la exploración en paralelo.

**Ejemplo didáctico.** Si una incidencia describe un fallo con una entrada vacía, un candidato añade una validación y otro cambia la operación que causa la excepción. Una prueba que reproduce la entrada vacía permite descartar un parche ineficaz. El conjunto de regresión evalúa además si la corrección conserva los casos habituales.

## Search‑o1: buscar evidencia a medida que se razona

El modelo detecta huecos de información, formula una consulta y examina los documentos. Un componente de razonamiento sobre documentos extrae material pertinente para el problema y la trayectoria actual. Esa información se incorpora al contexto y puede inducir otra búsqueda. Esta estrategia reduce el contexto que aporta poco y permite enlazar evidencias repartidas en varias fuentes.

**Ejemplo didáctico.** Para responder una pregunta que enlaza una persona con una institución y una fecha, la primera búsqueda identifica la institución. Tras aislar el dato útil, la segunda verifica el año y su relación con el hecho exacto. Una cita por relación ayuda a detectar qué premisa falta.

## Confianza y evaluación

El debate final distingue fluidez, probabilidades de tokens y calibración empírica. Una confianza estimada del 80 % debería corresponder a cerca del 80 % de aciertos en casos comparables si la estimación está bien calibrada. Conviene medir la precisión por intervalos de confianza y la cobertura al permitir abstención. La presencia de documentos pertinentes tampoco garantiza que cada afirmación esté sustentada por ellos.

## Vídeo y referencias

- [1:11 · AlphaCode](https://www.youtube.com/watch?v=Uni9dqyuuDM&t=71s), [30:07 · Comparativa de presupuestos](https://www.youtube.com/watch?v=Uni9dqyuuDM&t=1807s), [46:49 · Search‑o1](https://www.youtube.com/watch?v=Uni9dqyuuDM&t=2809s), [1:08:59 · Calibración](https://www.youtube.com/watch?v=Uni9dqyuuDM&t=4139s).
- Li et al., [Competition-Level Code Generation with AlphaCode](https://doi.org/10.1126/science.abq1158) y [proyecto AlphaCode](https://alphacode.deepmind.com/).
- Google DeepMind, [informe técnico de AlphaCode 2](https://storage.googleapis.com/deepmind-media/AlphaCode2/AlphaCode2_Tech_Report.pdf).
- Li et al., [Search‑o1](https://arxiv.org/abs/2501.05366) y [repositorio](https://github.com/sunnynexus/Search-o1).
- [Codeforces](https://codeforces.com/), plataforma de las comparativas de programación competitiva descritas.

- [CodeMonkeys](https://arxiv.org/abs/2501.14723), [página del proyecto](https://scalingintelligence.stanford.edu/pubs/codemonkeys) y [repositorio](https://github.com/ScalingIntelligence/codemonkeys).

## Desarrollo adicional

### Del candidato compilable al candidato distinto

El primer filtro en AlphaCode usa compilación y ejemplos del enunciado. Después se aplican entradas que ayudan a agrupar programas por sus salidas. Esta aproximación descubre redundancia funcional en los casos probados, aunque dos programas con las mismas respuestas en esas entradas pueden diferir en pruebas ocultas. AlphaCode 2 aprende una puntuación para seleccionar representantes de los grupos. La comparación que se presenta —aproximadamente 43 % frente a 25 % con un millón de muestras— corresponde al sistema completo y reúne generadores, datos y selección.

**Ejemplo didáctico.** Cinco programas contienen tres estrategias. Cuatro superan el ejemplo inicial. Dos hacen exactamente lo mismo en las entradas generadas. Guardar un representante de ese grupo y los de otras estrategias ofrece mayor cobertura de soluciones que gastar el mismo número de envíos en las dos variantes redundantes.

### De una búsqueda única a una investigación iterativa

En una consulta complicada, recuperar muchos documentos de una vez puede introducir material no pertinente. Search‑o1 refina lo recuperado según la pregunta y la incertidumbre de la trayectoria antes de continuar. El agente puede resolver una relación, extraer la entidad intermedia y abrir después otra búsqueda. El producto final requiere relacionar la evidencia con las afirmaciones que se entregan.

**Ejemplo.** Una pregunta cruza dos acontecimientos con nombres parecidos. Tras una primera consulta, el agente encuentra fechas inconsistentes. Una segunda busca por fecha y organizador. El agente conserva los pasajes que discriminan los dos casos y cita la fuente que avala el acontecimiento correcto.

### Diagnóstico de confianza

En una evaluación se pueden agrupar las salidas por confianza declarada. Si entre 40 respuestas con confianza cercana a 0,8 solo 20 son correctas, la frecuencia observada es 0,5. Si un sistema se abstiene en las consultas de menor confianza, hay que observar simultáneamente la cobertura y la precisión del resto. Las expresiones de duda en una trayectoria pueden cambiar con mejores fuentes, pero la disminución de esas expresiones no sustituye a verificar la respuesta.

## Índice completo del vídeo

- [0:00 · Introducción a la búsqueda de programas](https://www.youtube.com/watch?v=Uni9dqyuuDM&t=0s)
- [1:11 · AlphaCode y AlphaCode 2](https://www.youtube.com/watch?v=Uni9dqyuuDM&t=71s)
- [46:49 · Search‑o1 y búsqueda con agentes](https://www.youtube.com/watch?v=Uni9dqyuuDM&t=2809s)
- [1:08:59 · Confianza y alucinaciones](https://www.youtube.com/watch?v=Uni9dqyuuDM&t=4139s)
