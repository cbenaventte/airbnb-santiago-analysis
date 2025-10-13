# Análisis de Airbnb en Santiago, Chile

Este proyecto analiza datos de Airbnb en Santiago, Chile (datos del 27/12/2024), explorando precios, ocupación, rentabilidad y calidad para 22 barrios con al menos 20 listings (price_count >= 20). Los ratings de listings sin reseñas (rating = 0) se imputaron con la media de rating > 0 por barrio, usando la media global (~4.75) como respaldo, para obtener promedios más representativos. El análisis incluye visualizaciones interactivas y un mapa de calor en Looker Studio.

## Descripción

El análisis se basa en 12,282 listings de Airbnb, procesados en un notebook de Jupyter. Las modificaciones clave incluyen:

- **Imputación de ratings**: Los valores rating = 0 (sin reseñas) se imputaron con la media de rating > 0 por barrio en la Sección 6, mejorando la representatividad de rating_mean (e.g., Conchalí: de ~1.29 a ~4.0).
- **Filtro de barrios**: Solo se incluyeron barrios con price_count >= 20 (22 barrios), excluyendo barrios con pocos datos (e.g., La Granja: 8 listings).
- **Histograma actualizado**: La Sección 5 usa rating_mean por barrio, alineándose con la Sección 6.
- **Resultados**: Visualizaciones (dashboard, gráficos de barras, heatmap) y un mapa interactivo muestran patrones de rentabilidad y calidad.

## Variables Analizadas

Las siguientes variables clave se analizaron para entender el mercado de Airbnb en Santiago:

- **Precio (price)**: Precio por noche en CLP, calculado como promedio (price_mean) y mediana (price_median) por barrio.
- **Número de listings (price_count)**: Cantidad de propiedades por barrio, filtrando barrios con al menos 20 listings.
- **Ocupación estimada (estimated_occupancy_mean)**: Tasa de ocupación promedio por barrio, estimada a partir de reviews_per_month (suponiendo un 40% de huéspedes dejan reseñas, estadía promedio de 3 noches, y factores por tipo de propiedad).
- **Ingresos netos (monthly_revenue_net_mean, annual_revenue_net_mean)**: Ingresos mensuales y anuales netos estimados por barrio, calculados como price * estimated_occupancy * 30 * (1 - 0.25) (25% de costos operativos).
- **Rating promedio (rating_mean)**: Calificación promedio por barrio (0-5), con rating = 0 imputado usando la media de rating > 0 por barrio o la media global (~4.75) si no hay ratings válidos.
- **Ubicación (latitude_mean, longitude_mean)**: Coordenadas promedio por barrio, usadas para visualizaciones geográficas (mapa interactivo y Looker Studio).
- **Tipo de propiedad (room_type)**: Categorías como "Entire home/apt", "Private room", "Shared room", y "Hotel room", analizadas para precios promedio.
- **Capacidad (accommodates)**: Número promedio de huéspedes que puede alojar una propiedad por barrio.

## Estructura del Repositorio

- **Análisis de Airbnb Santiago - Versión Optimizada.ipynb**: Notebook con el análisis completo.
- **assets/profitability_analysis_updated.csv**: Datos de rentabilidad para 22 barrios (precios, ocupación, ingresos, ratings imputados).
- **assets/correlation_matrix.csv**: Matriz de correlaciones entre métricas clave.
- **assets/santiago_airbnb_analysis_updated.html**: Mapa interactivo con capa de calor y marcadores.
- **Imágenes en assets/**:
  - dashboard_airbnb_santiago.png: Dashboard de visualizaciones exploratorias.
  - profitability_bar_revenue_santiago.png: Top 10 barrios por ingresos anuales netos.
  - profitability_bar_occupancy_santiago.png: Top 10 barrios por tasa de ocupación.
  - correlation_heatmap_santiago.png: Heatmap de correlaciones.
  - rating_distribution.png: Histograma de ratings promedio por barrio.
  - heatmap_looker_santiago.png: Captura del mapa de calor en Looker Studio.
- **listings_clean.csv**: Dataset original (opcional, no incluido si es grande; descárgalo desde fuente externa si es necesario).

## Requisitos

- Python 3.8+
- Librerías: pandas, plotly, folium
- Jupyter Notebook o JupyterLab
- Navegador web para visualizar el mapa interactivo y Looker Studio

## Instrucciones para Ejecutar

1. Clona el repositorio:
   ```
   git clone https://github.com/tu-usuario/airbnb-santiago-analysis.git
   cd airbnb-santiago-analysis
   ```

2. Instala las dependencias:
   ```
   pip install pandas plotly folium
   ```

3. Abre el notebook:
   ```
   jupyter notebook "Análisis de Airbnb Santiago - Versión Optimizada.ipynb"
   ```

4. Ejecuta las celdas en orden. Asegúrate de tener listings_clean.csv en el directorio raíz si no está incluido.

5. Explora el mapa interactivo (assets/santiago_airbnb_analysis_updated.html) y el mapa de calor en Looker Studio.

## Notas

- **Imputación de ratings**: Los valores rating = 0 se imputaron con la media de rating > 0 por barrio para los 22 barrios con price_count >= 20. Si un barrio no tiene ratings > 0, se usó la media global (~4.75). Esto corrige promedios bajos (e.g., Conchalí: de ~1.29 a ~4.0).
- **Filtro de barrios**: El análisis se limita a barrios con al menos 20 listings para garantizar robustez estadística.
- **La Granja**: Excluida por tener 8 listings, pero su media de rating > 0 (~4.43) valida el enfoque de imputación para los barrios incluidos.
- **Mapa de calor**: Visualiza los resultados de los 22 barrios en Looker Studio.
- **Regulaciones**: Verifica las normativas locales sobre alquileres de corta duración antes de usar estos datos para decisiones comerciales.

## Insights Clave

- **Barrios Populares**: Santiago (4,857 listings) y Providencia (2,367) lideran en número de propiedades.
- **Precios Premium**: Lo Barnechea ($103,460 CLP/noche) y Vitacura ($98,683 CLP/noche) son ideales para un mercado de lujo.
- **Alta Rentabilidad**: Las Condes ($7.91M CLP/año) y Providencia ($6.52M CLP/año) ofrecen los mayores ingresos netos.
- **Ocupación Alta**: La Cisterna (57% ocupación) e Independencia (52%) destacan por demanda a precios accesibles.
- **Calidad Mejorada**: Tras imputación, San Joaquín (4.24/5) y Providencia (4.09/5) lideran en ratings.

Consulta la Sección 7 del notebook para más detalles y recomendaciones.

## Contribuciones

Si deseas contribuir, crea un pull request con mejoras al código, visualizaciones o documentación. Reporta problemas en la sección de Issues.

## Licencia

MIT License

## Contacto

Para preguntas, contacta a https://github.com/cbenaventte en GitHub o revisa el notebook para más detalles.