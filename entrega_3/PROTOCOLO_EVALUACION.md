# Protocolo de evaluación — Entrega 3

**Objetivo.** Estimar la clasificación ordinal `sii` (0 a 3) de forma reproducible y comparar familias de algoritmos sin usar información PCIAT, de la cual deriva el desenlace.

**Cohorte.** Participantes HBN de 5 a 17 años y `sii` observado (n=2.652; categoría 3: n=30). Se excluyen participantes sin etiqueta del entrenamiento supervisado. No se publican datos individuales.

**Bloques.** A: edad y sexo registrado. B: A más IMC, frecuencia cardíaca y presiones sistólica y diastólica. C: B más puntuación T de sueño y categoría declarada de tiempo de internet. Los experimentos finales se concentran en C y un control con B.

**Prevención de fuga.** Se excluyen el identificador, el desenlace y todas las variables PCIAT. Se aplican controles deterministas de plausibilidad a mediciones físicas y categorías. La imputación, escalado y codificación se ajustan exclusivamente con observaciones de entrenamiento mediante pipelines.

**Particiones.** `PIU_MODO=COMPLETA`: validación estratificada anidada de 5 particiones externas (estimación de desempeño) y 3 internas (búsqueda de hiperparámetros), semilla `20261127`. Los pliegues externos se comparten entre modelos. Una predicción externa por persona permite comparar QWK global, F1-macro, MAE ordinal, errores severos, Brier y log-loss.

**Modelos.** Regresión logística multinomial, Random Forest, boosting por histogramas y clasificador ordinal acumulativo; referencias de clase mayoritaria y bosque aleatorio balanceado con parámetros fijos. Se realiza búsqueda en rejillas definidas previamente. El experimento control de B repite exactamente la familia, rejilla y particiones del Random Forest optimizado con C.

**Hipótesis.** H1: aporte incremental de C sobre B; H2: optimización del Random Forest frente a la configuración fija; H3: compensación entre detección severa y falsas alertas. H1/H2 se calculan con diferencias pareadas de QWK sobre predicciones externas y remuestreo estratificado por clase (1.500 iteraciones; intervalos percentiles del 95 %). Son contrastes exploratorios, no pruebas confirmatorias.

**Análisis ampliados.** Matrices de confusión, robustez por edad y sexo registrado, importancia por permutación en un pliegue externo y calibración sigmoide de logística ajustada dentro del entrenamiento externo.

**Limitaciones.** La muestra procede de una sola cohorte previamente explorada; no hay validación externa, temporal ni prospectiva. Solo 30 casos pertenecen a la clase más severa. Los modelos no son herramientas diagnósticas clínicas.

**Trazabilidad.** Fuente oficial: https://www.kaggle.com/competitions/child-mind-institute-problematic-internet-use/data . Los SHA-256 de los dos CSV constan en el notebook y el archivo de resultados.
