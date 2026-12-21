![Detección de fraude](cabecera.svg)

# Detección de fraude en transacciones

Proyecto de análisis de datos orientado a identificar transacciones potencialmente fraudulentas. El cuaderno explora variables, prepara los datos y compara modelos de regresión logística y Random Forest.

## Contenido

| Archivo | Función |
|---|---|
| [trabajo final.ipynb](trabajo%20final.ipynb) | Análisis exploratorio, preparación, entrenamiento y evaluación |
| [Presentacion.pdf](Presentacion.pdf) | Presentación del trabajo |
| [TRABAJO GRAFICAS.pbix](TRABAJO%20GRAFICAS.pbix) | Visualizaciones en Power BI |
| [csv limpio trabajo.xls](csv%20limpio%20trabajo.xls) | Archivo de datos incluido en el repositorio |

## Método

1. Revisar valores ausentes, distribución de la clase y campos identificativos.
2. Preparar variables temporales y categóricas.
3. Separar entrenamiento y prueba con estratificación.
4. Comparar modelos con precisión, exhaustividad, F1 y matrices de confusión.
5. Explorar el efecto del umbral de clasificación.

## Ejecución y límites

El cuaderno usa Python con pandas, NumPy, Matplotlib, seaborn y scikit-learn. Espera un archivo llamado `Fraudulent_E-Commerce_Transaction_Data_2.csv`. Ese nombre no coincide con los archivos del repositorio. Antes de ejecutar, comprueba el origen y formato del conjunto, y adapta la ruta de lectura. Revisa los datos identificativos antes de compartir cualquier salida.

El cuaderno publicado contiene una salida tabular con valores de campos de IP y direcciones. Su procedencia y carácter ficticio están pendientes de verificar. Conviene revisar también el archivo de datos, la presentación y el historial antes de difundirlos.

La selección de umbral debe validarse con un conjunto independiente. Las métricas del cuaderno no acreditan eficacia en producción.
