# 05 · Planificación y razonamiento en varios pasos

[Índice](README.md) · [Vídeo](https://www.youtube.com/watch?v=Ml_fp9XkB8Y)

## LATS: buscar secuencias de acciones

Language Agent Tree Search extiende el ciclo de razonamiento y acción con búsqueda de árbol de Monte Carlo. Un nodo representa un estado o trayectoria parcial. El método selecciona una rama equilibrando exploración y aprovechamiento, genera acciones candidatas, observa el entorno y usa estas señales para valorar los nodos. Las recompensas obtenidas actualizan la valoración de los predecesores. La reflexión sobre intentos fallidos aporta contexto a expansiones posteriores.

**Ejemplo basado en los entornos estudiados.** En una compra simulada, una rama explora un producto cuyo precio cumple las condiciones y otra busca un producto de la talla correcta. Las observaciones permiten valorar qué rama necesita una consulta adicional. Una compra real exige tratar la confirmación como una acción con efectos. La búsqueda funciona mejor cuando se puede ensayar en un simulador o en etapas reversibles.

## SPRINT: el camino crítico del razonamiento

Se reorganizan trayectorias secuenciales en rondas de planificación y ejecución. Para preparar datos de ajuste se separan componentes y se estructuran sus dependencias. En ejecución, un planificador reparte subtareas independientes, recupera sus resultados y formula la siguiente ronda. El artículo reporta hasta alrededor de un 39 % menos de tokens secuenciales para problemas de matemáticas con más de 8.000 tokens de salida, en su configuración. Tokens secuenciales, coste total y tiempo real son métricas distintas: el paralelismo requiere capacidad y añade coordinación.

**Ejemplo didáctico.** Comprobar un caso límite y derivar una cota general son trabajos independientes si ambos tienen el mismo enunciado. La prueba final sí depende de sus resultados. El plan puede ejecutar las comprobaciones en paralelo y dedicar una segunda ronda a integrarlas.

## SWiRL: convertir experiencias en datos de entrenamiento

Se generan trayectorias de varios pasos con razonamiento, acciones, observaciones y respuestas finales. Se descomponen en subtrayectorias ligadas a cada acción, se filtran y se usan en aprendizaje por refuerzo. Las observaciones se obtienen durante la generación de los datos. El ajuste posterior reutiliza ese material y evita depender de herramientas vivas en cada actualización. La clase destaca que una fase de entrenamiento sobre HotpotQA con búsqueda produjo mejoras en tareas matemáticas de evaluación. En el artículo, la mejora en GSM8K zero-shot del ejemplo transferido fue relativa, del 16,9 %.

**Ejemplo didáctico.** Si una primera búsqueda no encuentra una entidad, una trayectoria útil registra esa observación y cambia la consulta. Otra termina cuando la evidencia ya es suficiente. Ambas enseñan decisiones de control además del resultado final.

## Vídeo y referencias

- [0:00 · LATS](https://www.youtube.com/watch?v=Ml_fp9XkB8Y), [20:35 · Discusión de límites](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=1235s), [23:32 · SPRINT](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=1412s), [50:29 · SWiRL](https://www.youtube.com/watch?v=Ml_fp9XkB8Y&t=3029s).
- Zhou et al., [LATS](https://arxiv.org/abs/2310.04406) y [repositorio](https://github.com/lapisrocks/LanguageAgentTreeSearch).
- Biju et al., [SPRINT](https://arxiv.org/abs/2506.05745) y [repositorio](https://github.com/ShayanTalaei/SPRINT).
- Goldie et al., [SWiRL](https://arxiv.org/abs/2504.04736) y [actas de COLM](https://proceedings.colm.cc/paper_files/paper/2025/hash/9b01333262789ea3a65a5fab4c22feae-Abstract-Conference.html).
