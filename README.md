![Detección de fraude](cabecera.svg)

# Detección de fraude en transacciones

Proyecto de análisis de datos para comparar modelos de clasificación de transacciones. El cuaderno explora variables, prepara los datos y compara regresión logística y Random Forest.

![Flujo de análisis y evaluación](flujo.svg)

## Qué se estudia

La evaluación utiliza precisión, exhaustividad, F1 y matrices de confusión. El cuaderno explora distintos umbrales sobre el conjunto de prueba y usa ese conjunto en la evaluación final. Para estimar el rendimiento con independencia, el umbral debe seleccionarse con datos de validación separados.

## Archivos

| Archivo | Función |
|---|---|
| [trabajo final.ipynb](trabajo%20final.ipynb) | Exploración, preparación, entrenamiento y evaluación |
| [Presentacion.pdf](Presentacion.pdf) | Presentación del trabajo |
| [TRABAJO GRAFICAS.pbix](TRABAJO%20GRAFICAS.pbix) | Visualizaciones en Power BI |
| [csv limpio trabajo.xls](csv%20limpio%20trabajo.xls) | Datos incluidos para revisión |

## Reproducción y privacidad

El cuaderno requiere pandas, NumPy, Matplotlib, seaborn y scikit-learn. Espera un archivo llamado Fraudulent_E-Commerce_Transaction_Data_2.csv. El nombre difiere del archivo incluido y habrá que revisar formato y ruta antes de ejecutarlo.

El cuaderno contiene una salida tabular con campos de direcciones e IP. Su procedencia y carácter ficticio siguen pendientes de verificar. Conviene revisar también el libro, la presentación y el historial antes de redistribuirlos. Las métricas del cuaderno no acreditan eficacia en producción.

