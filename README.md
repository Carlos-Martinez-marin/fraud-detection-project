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
| [csv limpio trabajo.xls](csv%20limpio%20trabajo.xls) | Libro de datos de práctica |

## Datos de práctica y procedencia

Los datos son sintéticos. Los campos de direcciones e IP pertenecen al conjunto de ejercicios. El cuaderno espera un archivo llamado `Fraudulent_E-Commerce_Transaction_Data_2.csv`. El nombre y varios identificadores de la muestra coinciden con una [copia pública del conjunto](https://github.com/Ramu-gara/E-commerce-Fraudulent-Transactions-Analysis/blob/main/Fraudulent_E-Commerce_Transaction_Data_2.csv), que remite a [Fraudulent E-Commerce Transactions en Kaggle](https://www.kaggle.com/datasets/shriyashjagtap/fraudulent-e-commerce-transactions). El libro incluido está transformado y no se ha comprobado su identidad completa con el original. Consulta las condiciones de uso de la fuente antes de redistribuir los datos.

## Reproducir

Instala pandas, NumPy, Matplotlib, seaborn y scikit-learn. Exporta la hoja correspondiente del libro a CSV UTF-8 con el nombre que espera el cuaderno y comprueba los nombres de las columnas antes de ejecutarlo. El cuaderno contiene varias referencias a ese nombre de archivo.

Las métricas de este ejercicio no acreditan eficacia en producción.
