## Pandas & NumPy
Son el motor principal de el análisis de los datos. 

* NumPy: Se encarga de los cálculos numéricos y vectorizados rápidos, ideal para manejar grandes matrices de datos médicos.
* Pandas: permite gestionar la información mediante DataFrames (estructuras tabulares). Además, permite el filtrado, la limpieza de registros faltantes y los agrupamientos por rangos de edad o niveles de glucosa. 

## Matplotlib & Bokeh
Librerías fundamentales para la visualización de datos. 

* Matplotlib: se utiliza para crear gráficos estáticos y comprender distribuciones iniciales, como histogramas de niveles de insulina o diagramas de caja (boxplots) para detectar valores atípicos. 

* Bokeh: está diseñada para crear gráficos interactivos basados en la web. Permite hacer zoom, deslizar o filtrar visualmente los datos directamente desde el navegador, lo que facilita la presentación de hallazgos médicos. 

* PyGWalker
Es una herramienta fantástica que transforma el DataFrame de Pandas en una interfaz gráfica interactiva similar a Tableau con una sola línea de código. También permite realizar un análisis exploratorio visual mediante drag-and-drop (arrastrar y soltar), facilitando el descubrimiento de relaciones entre múltiples variables clínicas sin tener que escribir código para cada gráfico. 

## MLflow
Herramienta de nivel profesional para la gestión del ciclo de vida de proyectos de Machine Learning. Aunque se usa principalmente para registrar experimentos, en esta fase servirá para documentar las versiones del dataset, registrar parámetros de limpieza, almacenar métricas de correlación y guardar gráficos o hallazgos importantes de manera ordenada y reproducible.