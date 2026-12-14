# Análisis estadístico y de segmentación — ConnectaTel

## Objetivo del proyecto
Traducir los hallazgos del análisis estadístico de datos en conclusiones accionables para *ConnectaTel, enfocadas en la calidad de los datos, la segmentación de clientes por edad y nivel de uso, los patrones de consumo extremo (*outliers) y oportunidades comerciales para mejorar o crear planes.

## Datasets utilizados
- *plans.csv* (2 filas, 8 columnas): catálogo de planes (Basico y Premium), incluyendo cuotas mensuales ($12 USD y $25 USD), franquicias incluidas (mensajes, GB y minutos) y tarifas por excedentes.
- *users_latam.csv* (4,000 filas, 8 columnas): información demográfica y de suscripción de clientes (user_id, nombre, apellido, age, city, reg_date, plan y churn_date).
- *usage.csv* (40,000 filas, 6 columnas): registro de actividad/uso (id, user_id, type con 'call' y 'text', date, duration y length).

## Etapas del análisis realizadas
1. *Exploración inicial:* inspección de dimensiones (.shape), vistas previas (.head()) y estructura/tipos de datos (.info()).
2. *Identificación de problemas de calidad:* detección de valores nulos con .isna().sum() y .isna().mean(), revisión de valores únicos, identificación de centinelas (-999 en age, "?" en city), abreviaturas en ciudades y fechas fuera de rango en reg_date (40 registros del año 2026).
3. *Limpieza básica y verificación de nulos:* conversión de fechas a datetime, reemplazo de -999 en age por la mediana de edades válidas, conversión de "?" en city a pd.NA, marcado de fechas de 2026 como pd.NaT y comprobación de que los nulos en duration y length dependen de type.
4. *Resumen estadístico por usuario:* agregación de usage por user_id (cant_mensajes, cant_llamadas, cant_minutos_llamada), unión (left merge) con users en user_profile y revisión de estadísticos y distribución de planes (Basico 64.88% vs. Premium 35.13%).
5. *Visualización de distribuciones y *outliers:* histogramas por plan y *boxplots + cálculo de límites superiores con el método *IQR* (Q3 + 1.5 * IQR), conservando los outliers de uso intensivo por representar comportamientos reales.
6. *Segmentación de clientes y análisis ejecutivo:* creación de grupo_uso (Bajo uso, Uso medio, Alto uso) y grupo_edad (Joven, Adulto, Adulto Mayor), síntesis de hallazgos y recomendaciones comerciales.

## Cómo ejecutar el notebook y guía de reproducción
1. Clona o descarga este repositorio en tu equipo o ábrelo directamente en *Google Colab* / *Jupyter Notebook*.
2. Asegúrate de contar con Python 3 y las librerías pandas, matplotlib y seaborn instaladas.
3. Verifica que las rutas de los archivos (plans.csv, users_latam.csv y usage.csv) coincidan con tu entorno de ejecución.
4. Ejecuta las celdas en orden de arriba hacia abajo (Run All o celda por celda) para reproducir la limpieza, agregaciones, gráficos y conclusiones.
