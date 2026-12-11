# 07 · Búsqueda de soluciones y agentes de investigación profunda

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=Uni9dqyuuDM)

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
