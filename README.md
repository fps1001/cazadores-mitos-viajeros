# Cazadores de mitos viajeros

**¿Reservamos nuestros hoteles como creemos que lo hacemos?** Reportaje
visual interactivo construido con D3.js y *scrollytelling* que somete a
prueba tres creencias muy extendidas sobre las reservas hoteleras,
usando como evidencia el dataset *Hotel Booking Demand*.

## Los tres mitos

1. **«Reservar con mucha antelación garantiza que harás el viaje»** — la
   cancelación crece con la antelación (de un 18,9 % a menos de 30 días
   a un 59,4 % por encima de 200 días).
2. **«Reservar a última hora te garantiza precios chollo»** — la tarifa
   más baja se consigue anticipándose; el descuento real se limita a la
   última semana.
3. **«Reservar directo es SIEMPRE más barato que con agencias»** — los
   turoperadores tradicionales pagan menos de mediana que la venta
   directa.

Al final del reportaje hay un explorador interactivo para filtrar por
tipo de hotel y comparar tarifas, cancelaciones, antelación y volumen
por segmento de mercado.

## Datos

Análisis exploratorio del conjunto de datos *Hotel Booking Demand*
(Antonio, N., de Almeida, A. y Nunes, L., 2019, *Data in Brief* 22,
41-49): 119.390 reservas de dos hoteles de Portugal (un *resort* del
Algarve y un hotel urbano de Lisboa) con llegada prevista entre julio de
2015 y agosto de 2017. Todas las cifras del reportaje proceden de ese
análisis; las variables y su descripción se recogen en el artículo de
referencia.

**Rigor:** las relaciones mostradas son asociaciones en estos datos, no
relaciones causales; los resultados de 2015-2017 no describen el mercado
hotelero actual ni otros destinos. Estas y otras limitaciones se recogen
en el propio reportaje.

## Tecnología

- D3.js v7 y Scrollama.js (CDN) para las visualizaciones y la narrativa
  con scroll.
- HTML/CSS/JS sin paso de build: se puede abrir `index.html` directamente
  o servirlo con cualquier servidor estático (este sitio se publica con
  GitHub Pages).
- Fotografías generadas con IA para ambientar el reportaje.

## Créditos

Reportaje visual realizado como parte de un trabajo académico de
visualización de datos y narración de historias. Dataset: *Hotel Booking
Demand* (Antonio, de Almeida y Nunes, 2019).
