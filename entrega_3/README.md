# Entrega 3 — Evaluación final del uso problemático de internet

**Autora:** Viviana Fernández Payán · Universidad Icesi · Especialización en Inteligencia Artificial Aplicada · 2026-2.

Presento una evaluación interna, retrospectiva y exploratoria de modelos para estimar los cuatro niveles ordinales de severidad `sii` (0–3) en niños y adolescentes. No constituye diagnóstico ni pronóstico de evolución futura.

## Archivos

- [Notebook final ejecutado](Notebook_Final_PIU_Viviana.ipynb): código, gráficos, diez celdas de código ejecutadas y resultados guardados.
- [Resultados agregados](resultados_piu_viviana.json): métricas y contrastes estructurados, sin identificadores individuales.
- [Síntesis e interpretación](RESULTADOS.md): lectura de los hallazgos y limitaciones.
- [Protocolo metodológico](PROTOCOLO_EVALUACION.md): particiones, búsqueda, métricas, hipótesis y controles.
- [Dependencias](requirements.txt): bibliotecas necesarias para reproducción.

## Datos y reproducibilidad

Los datos proceden de la [competencia Child Mind Institute — Problematic Internet Use](https://www.kaggle.com/competitions/child-mind-institute-problematic-internet-use/data). No redistribuyo los registros individuales. Para ejecutar el notebook, descargar desde Kaggle los archivos `train.csv` y `data_dictionary.csv` y colocarlos en la carpeta `data/` del entorno local, o subirlos cuando Colab lo solicite. También es posible configurar `KAGGLE_API_TOKEN` en los Secretos de Colab. No es necesario publicar credenciales.

La ejecución de entrega se realizó con `PIU_MODO=COMPLETA` (valor predeterminado), con **5 pliegues externos y 3 internos**, y 2.652 participantes de 5–17 años con `sii` observado, entre ellos 30 casos severos. El cuaderno comprueba las huellas SHA-256 de ambos CSV. Opcionalmente, definir `PIU_RESULTS_DIR` para exportar tablas agregadas.

**Importante:** `PIU_MODO=PRUEBA` reduce la búsqueda para una comprobación técnica; no produce resultados válidos para el informe final.

## Hallazgos y alcance

El mayor QWK global externo fue **0,4128** (Random Forest fijo balanceado); sin embargo, identificó **3 de 30** casos severos y produjo **35** falsas alertas severas. La comparación H1 mostró incremento de QWK al agregar sueño y uso declarado de internet al bloque físico (ΔQWK **+0,0920**, IC pareado exploratorio 95 % **[+0,0586; +0,1272]**). La optimización del Random Forest no mejoró concluyentemente el QWK respecto de la configuración fija (H2: ΔQWK **−0,0035**, IC **[−0,0221; +0,0144]**).

No se realizó validación externa, temporal ni prospectiva. Las métricas corresponden a una única cohorte ya examinada y sus diferencias son descriptivas.

La [segunda entrega](../entrega_2/EDA_PIU_Viviana.ipynb) permanece disponible como antecedente, sin modificaciones.
