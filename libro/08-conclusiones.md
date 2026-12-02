# 8. Conclusiones, limitaciones y reproducibilidad

## Limitaciones

Entre las principales limitaciones del estudio se encuentran:

- El modelo utiliza información histórica de la propia serie, sin incorporar variables meteorológicas exógenas que podrían contribuir a mejorar los pronósticos.
- La búsqueda exhaustiva de arquitecturas se realizó sobre una única configuración representativa. Aunque posteriormente se reevaluaron las cinco mejores arquitecturas, no se garantiza haber encontrado la arquitectura óptima global para cada combinación de lag y horizonte.
- El desempeño disminuye conforme aumenta el horizonte de predicción.
- Las estrategias de validación cruzada presentan diferencias en el tamaño de los conjuntos de entrenamiento y en los periodos evaluados, lo que limita su comparabilidad directa.
- Algunas configuraciones presentan evidencia de dependencia residual.
- La evaluación corresponde a una serie y a un periodo de estudio específicos, por lo que los resultados no pueden generalizarse automáticamente a otras series meteorológicas.


## Conclusiones

El desarrollo experimental permitió evaluar 584 arquitecturas MLP, identificar configuraciones competitivas y analizar su comportamiento frente a diferentes ventanas históricas, horizontes de predicción y estrategias de validación cruzada.

Forward Chaining fue seleccionado como el procedimiento de validación definitivo debido a su coherencia con la naturaleza temporal del problema y a su desempeño favorable.

Los modelos desarrollados en Keras superaron descriptivamente a los modelos de referencia en términos de RMSE sobre el conjunto hold-out. Los modelos seleccionados para los horizontes de 7, 14, 21 y 28 días obtuvieron valores de RMSE entre 0.5663 y 0.5958, y valores de MAPE entre 21.14 % y 22.37 %.

Finalmente, se generaron los modelos destinados al despliegue mediante una API y se verificó su funcionamiento mediante 22 pruebas automatizadas, todas aprobadas.

En conjunto, los resultados muestran que el enfoque basado en redes neuronales MLP constituye una alternativa predictiva favorable frente a los baselines considerados, aunque conserva limitaciones relacionadas con la incertidumbre del pronóstico, la dependencia residual y la ausencia de variables exógenas.
## Reproducibilidad

El ZIP técnico contiene las versiones originales, los notebooks finales, los CSV, las particiones, los módulos Python, los resultados individuales y los artefactos de inferencia. Los capítulos 1 y 2 provienen de los notebooks de selección y EDA. El capítulo 3 integra el esquema de Mari con el notebook 03. Los capítulos 4 al 6 reproducen evidencias y análisis de los notebooks 04 y 05. El capítulo 7 usa la implementación de `app/`, el Dockerfile y el registro de pruebas.

La selección nacional de estaciones requiere los archivos horarios originales del banco histórico de INMET. El paquete incluye las extracciones de Brasília A001 utilizadas para el EDA y el modelado. Para consultar la evidencia basta con abrir el libro, que usa las salidas guardadas de los notebooks y los CSV de resultados.

## Fuentes del proyecto

- Instituto Nacional de Meteorología de Brasil (INMET), registros de la estación Brasília A001 y series históricas de 2015 a 2025.
- Enunciado de la Tarea 3, Universidad del Norte, pp. 154–161 y 167, citado en los notebooks de preprocesamiento y consolidación.

## Evidencia descargable

- [`comparacion_estrategias.csv`](evidencia/comparacion_estrategias.csv)
- [`diagnostico_particiones.csv`](evidencia/diagnostico_particiones.csv)
- [`holdout_modelo_final.csv`](evidencia/holdout_modelo_final.csv)
- [`mejor_arquitectura_por_lag_horizonte.csv`](evidencia/mejor_arquitectura_por_lag_horizonte.csv)
- [`seleccion_modelos_api.csv`](evidencia/seleccion_modelos_api.csv)
- [`top5_arquitecturas.csv`](evidencia/top5_arquitecturas.csv)

### Pronósticos por configuración

- [lag14 · h14](figuras/serie_pred_lag14_h14.png)
- [lag14 · h21](figuras/serie_pred_lag14_h21.png)
- [lag14 · h28](figuras/serie_pred_lag14_h28.png)
- [lag14 · h7](figuras/serie_pred_lag14_h7.png)
- [lag21 · h14](figuras/serie_pred_lag21_h14.png)
- [lag21 · h21](figuras/serie_pred_lag21_h21.png)
- [lag21 · h28](figuras/serie_pred_lag21_h28.png)
- [lag21 · h7](figuras/serie_pred_lag21_h7.png)
- [lag28 · h14](figuras/serie_pred_lag28_h14.png)
- [lag28 · h21](figuras/serie_pred_lag28_h21.png)
- [lag28 · h28](figuras/serie_pred_lag28_h28.png)
- [lag28 · h7](figuras/serie_pred_lag28_h7.png)
- [lag7 · h14](figuras/serie_pred_lag7_h14.png)
- [lag7 · h21](figuras/serie_pred_lag7_h21.png)
- [lag7 · h28](figuras/serie_pred_lag7_h28.png)
- [lag7 · h7](figuras/serie_pred_lag7_h7.png)
