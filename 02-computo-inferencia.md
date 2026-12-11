# 02 · Escalado del cómputo durante la inferencia

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=-Ggc37xLj_Y)

## Muestreo y cobertura

En *Large Language Monkeys* se genera un conjunto de respuestas independientes para cada problema. La cobertura, también llamada pass@k en este contexto, mide si hay al menos un acierto entre k intentos. El sistema desplegado necesita además un selector. Si el acierto es infrecuente, la mayoría puede elegir sistemáticamente el mismo error. Los experimentos muestran curvas previsibles de cobertura frente a muestras en varios modelos y conjuntos, dentro de los regímenes estudiados.

**Ejemplo didáctico.** Si un generador tiene probabilidad p = 0,10 de acertar un problema y los intentos son independientes, la probabilidad de encontrar algún acierto con diez intentos es 1 − 0,9¹⁰ ≈ 65,1 %. Para convertir esa cobertura en precisión final hace falta reconocer el acierto. En código, unas pruebas unitarias ayudan a descartar candidatas, pero su capacidad depende de los casos cubiertos.

## Revisión, búsqueda y presupuesto

El muestreo paralelo permite probar estrategias independientes y aprovechar concurrencia. La revisión secuencial usa un borrador como punto de partida y puede reparar fallos concretos. Los métodos basados en árbol exploran algunos pasos intermedios según sus puntuaciones. Un evaluador de resultado puntúa la respuesta completa y un evaluador de proceso puede guiar la elección de prefijos prometedores.

En el estudio de Snell y colaboradores, el mejor uso del presupuesto depende de la dificultad relativa al modelo. La revisión secuencial fue competitiva en problemas fáciles. Los casos difíciles mostraron más variación y los modelos más capaces conservaron ventajas en los más exigentes bajo los presupuestos estudiados. El coste de inferencia se paga al resolver cada consulta. El coste de entrenar se puede distribuir entre muchas consultas.

**Ejemplo de asignación.** En un problema matemático con un error aritmético identificable se puede revisar un solo borrador. Si la primera formulación no progresa, se pueden probar por separado una solución algebraica y una enumeración. La comparación debe registrar exactitud final, coste de verificación y latencia, además de cobertura.

## Archon

Trata el flujo de inferencia como un diseño que se puede buscar. Recibe modelos y operaciones disponibles, tareas objetivo y presupuesto. Explora configuraciones que combinan generación, fusión, puntuación, verificación y selección. Una configuración optimizada en un dominio debe volver a evaluarse antes de asumir que funciona en otro.

## Vídeo y referencias

- [1:11 · Muestreo repetido](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=71s), [15:38 · Brecha de verificación](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=938s), [26:55 · Revisión y búsqueda](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=1615s), [45:47 · Archon](https://www.youtube.com/watch?v=-Ggc37xLj_Y&t=2747s).
- Brown et al., [Large Language Monkeys](https://arxiv.org/abs/2407.21787) y [sitio del trabajo](https://scalingintelligence.stanford.edu/).
- Snell et al., [Scaling LLM Test-Time Compute Optimally Can Be More Effective Than Scaling Model Parameters](https://arxiv.org/abs/2408.03314).
- Saad-Falcon et al., [Archon](https://arxiv.org/abs/2409.15254) y [repositorio](https://github.com/ScalingIntelligence/Archon).
- Schaeffer et al., [How Do Large Language Monkeys Get Their Power (Laws)?](https://arxiv.org/abs/2502.17578).
