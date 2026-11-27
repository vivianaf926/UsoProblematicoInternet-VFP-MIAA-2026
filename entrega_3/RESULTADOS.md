# Entrega 3 · Resultados de la evaluación interna

**Cohorte analizada:** 2.652 menores de 5 a 17 años con `sii` observado, 30 en categoría 3. **Evaluación:** validación cruzada anidada, cinco particiones externas y tres internas; QWK global de predicciones externas, una por participante.

| Modelo | QWK | F1-macro | Severos detectados | Falsas alertas |
|---|---:|---:|---:|---:|
| Random Forest fijo balanceado | 0,413 | 0,371 | 3/30 | 35 |
| Random Forest optimizado | 0,409 | 0,383 | 4/30 | 33 |
| Regresión logística optimizada | 0,397 | 0,354 | 16/30 | 275 |
| Boosting por histogramas | 0,391 | 0,375 | 3/30 | 32 |
| Clasificador ordinal acumulativo | 0,356 | 0,302 | 12/30 | 295 |
| Clase mayoritaria | 0,000 | 0,185 | 0/30 | 0 |

**H1 — bloque C frente a bloque B (Random Forest optimizado):** ΔQWK +0,0920; intervalo pareado exploratorio 95 % [+0,0586; +0,1272], con mejora en 5/5 pliegues externos.

**H2 — optimizado frente a fijo (bloque C):** ΔQWK −0,0035; intervalo pareado exploratorio 95 % [−0,0221; +0,0144], mejora en 3/5 pliegues externos. No hay una mejora concluyente del QWK por optimización.

**Calibración de la logística:** Brier de 0,5982 a 0,5186; el QWK disminuyó de 0,3966 a 0,1571 y la detección de severos pasó de 16/30 a 0/30. Una mejor probabilidad promedio no equivale a una mejor decisión por categoría.

**Robustez:** la clase severa es infrecuente y su rendimiento varía por subgrupos de edad y sexo. La importancia por permutación del primer pliegue destacó edad, sueño e internet declarado; no representa influencia causal.

## Interpretación

Los resultados son exclusivamente internos, retrospectivos y exploratorios. Las métricas no justifican uso clínico, diagnóstico individual ni detección prospectiva. Los intervalos bootstrap son descriptivos y no incorporan toda la incertidumbre por selección de algoritmos. Los resultados detallados están en [el JSON](resultados_piu_viviana.json) y en las salidas del [notebook](Notebook_Final_PIU_Viviana.ipynb).
