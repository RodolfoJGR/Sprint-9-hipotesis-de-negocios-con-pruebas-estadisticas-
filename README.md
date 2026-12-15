# Sprint-9-hipotesis-de-negocios-con-pruebas-estadisticas-
Análisis de Experimento A/B – Landing Page

📌 Descripción del proyecto

El objetivo de este proyecto es analizar los resultados de un experimento A/B realizado en una página de inicio (Landing Page), comparando dos versiones (A y B) para identificar cuál ofrece mejores resultados en términos de conversión y comportamiento de los usuarios.

A través del análisis exploratorio, pruebas de hipótesis y visualización de datos, se busca generar insights que permitan tomar decisiones de negocio basadas en evidencia estadística.

🎯 Objetivos

Evaluar la calidad e integridad de los datos.

Comparar el gasto promedio de los usuarios entre las versiones A y B.

Analizar las diferencias en las tasas de conversión.

Identificar la relación entre las fuentes de tráfico y las conversiones.

Analizar el comportamiento de usuarios nuevos y recurrentes.

Generar recomendaciones estratégicas basadas en los resultados.

🛠️ Herramientas y tecnologías

Python: Lenguaje utilizado para el análisis de datos.

Pandas: Manipulación, limpieza y transformación de datos.

SciPy: Aplicación de pruebas estadísticas.

Statsmodels: Prueba Z para comparación de proporciones.

Matplotlib: Visualización de resultados.

Seaborn: Exploración y representación gráfica de datos.

Jupyter Notebook: Desarrollo y documentación del análisis.

Periodo analizado: 1 al 28 de enero de 2026.

🔍 Metodología de análisis

1. Exploración y limpieza de datos

Revisión de estructura y dimensiones del dataset.

Identificación de valores nulos.

Validación de tipos de datos.

Conversión de la variable date al formato datetime.

Análisis de variables categóricas.

2. Comparación del gasto promedio

Se utilizó una prueba T de Student para evaluar si existen diferencias estadísticamente significativas en el gasto entre las versiones A y B.

3. Comparación de tasas de conversión

Se aplicó una prueba Z de proporciones para determinar si existe una diferencia significativa entre las tasas de conversión de ambas páginas.

4. Análisis de fuentes de tráfico

Se utilizó la prueba Chi-cuadrado para evaluar la asociación entre la fuente de tráfico y la conversión.

5. Análisis del tipo de usuario

Se evaluó la relación entre usuarios nuevos y recurrentes y su comportamiento de conversión mediante la prueba Chi-cuadrado.

6. Visualización de resultados

Se elaboraron gráficos de barras apiladas para analizar las cantidades y proporciones de conversión por fuente de tráfico y tipo de usuario.
esultado: La página B obtuvo una tasa de conversión superior a la página A.

La prueba Z arrojó un valor p de 3.76e-22, lo que indica una diferencia estadísticamente significativa.

Gasto promedio

Gasto promedio general: $9.33.

Desviación estándar: $25.67.

Gasto máximo registrado: $303.68.

La prueba T de Student obtuvo un valor p de 1.14e-37, indicando diferencias estadísticamente significativas en el gasto entre ambas versiones.
La prueba Chi-cuadrado obtuvo un valor p de 0.474. No se encontró evidencia estadística suficiente para afirmar que existe una asociación entre el tipo de usuario y la conversión.

💡 Conclusiones y recomendaciones de negocio

Optimización de Landing Page: Considerar la implementación de la versión B debido a su mayor tasa de conversión.

Marketing digital: Fortalecer las estrategias de los canales Email y Ads, que presentan las mayores tasas de conversión.

Segmentación: Continuar analizando el comportamiento de usuarios nuevos y recurrentes, sin asumir que existen diferencias significativas entre ambos grupos.

Toma de decisiones: Utilizar pruebas estadísticas para respaldar las decisiones comerciales y evitar conclusiones basadas únicamente en observaciones visuales.

📚 Aprendizajes

Durante este proyecto reforcé mis conocimientos en:

Análisis exploratorio de datos (EDA).

Limpieza y transformación de información con Pandas.

Análisis de experimentos A/B.

Pruebas de hipótesis estadísticas.

Prueba T de Student.

Prueba Z de proporciones.

Prueba Chi-cuadrado.

Visualización de datos.

Interpretación de resultados y generación de insights de negocio.

👨‍💻 Autor

Rodolfo Guzmán

Data Analyst | Python | SQL | Power BI | Tableau

Este proyecto forma parte de mi preparación y desarrollo profesional en el área de análisis de datos.
