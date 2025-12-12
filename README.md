# ForecastingUdeA
Pronóstico de demanda eléctrica del SIN colombiano con datos abiertos XM e IDEAM. ETL reproducible, integración clima-demanda y comparación de diferentes modelos (naive/ARIMA, XGBoost/LightGBM y Transformers).

## Idea del proyecto
El proyecto busca construir una solución reproducible de forecasting para estimar la demanda eléctrica a corto y mediano plazo en el Sistema Interconectado Nacional (SIN) de Colombia, integrando datos de demanda (XM) con variables climáticas (IDEAM).

## Fuentes de datos
- XM: Pronóstico de demanda y demanda atendida por mercado de comercialización. ID: 7z2b-5cer
- IDEAM: Temperatura ambiente del aire. ID: sbwg-7ju4

## Justificación
La predicción de la demanda eléctrica en el SIN colombiano no es solo una estimación estadística: es un insumo operativo y económico para (i) mejorar la programación y el despacho, reduciendo costos por sobrestimación o subestimación de la demanda esperada, (ii) sostener la confiabilidad del sistema al apoyar el balance oferta–demanda en la planeación operativa, (iii) gestionar y considerar la exposición a variabilidad climática (por ejemplo, temperaturas altas) que afectan tanto el consumo como la disponibilidad de recursos, y (iv) apoyar decisiones comerciales y de gestión del riesgo, dado que un pronóstico más preciso permite planear compras y coberturas con anticipación, reduciendo la exposición a compras en bolsa y el impacto financiero de las desviaciones.
