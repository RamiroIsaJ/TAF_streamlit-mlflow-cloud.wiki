# Lectura de los datasets
Utilizando pandas se leen los datasets en forma de dataframes:

## Para el dataset en archivo CSV
Se usa el código:
`data_db1 = pd.read_csv('data/diabetes.csv')`
`data_db1.head()`

## Para el dataset en archivo sql
Se usa el código:
`conn = sqlite3.connect('data/diabetes_012_health_indicators_BRFSS2015.sqlite')`
`query = "SELECT * FROM diabetes_012_health_indicators_BRFSS2015"`
`data_db2 = pd.read_sql_query(query, conn)`
`conn.close()`
`data_db2.head()`

# Generación de visualizaciones

## Con matplotlib
Se puede presentar un **histrograma** de las columnas de los dataframes:
`plt.hist(data_db1['BMI'])`
`plt.xlabel('BMI values')`
`plt.ylabel('Frequencies')`

## Con pywalker
Se puede generar visualizaciones dinámicas, donde se pueden seleccionar los ejes de las figuras a los id de las columnas de los dataframes:
`walker1 = pyg.walk(data_db1)`

## Con Bokeh
Se generan gráficos con un alto nivel de visualización. Se pueden generar gráfico tipo histograma, línea, histogramas.
` p.scatter(x='x_val', y='y_val', source=source, size=10, color="blue", alpha=0.5) `
` p.quad(top=hist, bottom=0, left=edges[:-1], right=edges[1:], fill_color="navy", line_color="white", alpha=0.7)`

Dependiendo el tipo de visualización se puede analizar la distribución de los datos, tendencias y si existen datos atípicos.

# Vinculación de los datasets
En el dataset 1 se incluyen los campos `Smoker` y `Stroker` del dataset 2 para completar el dataset final.

# Modelo de clasificación
Finalmente se genera un `pipeline` para generar un modelo de árboles de clasificación mediante Mlflow por medio de `dagshub` como lo muestra el repositorio:
- https://dagshub.com/ramiro.isaj/TAF_herramientas_IA.git

# Despliegue usando Render
La aplicación ha sido desplegada usando Render y se puede visualizar en el siguiente enlace:
- https://taf-streamlit-mlflow-cloud.onrender.com/
