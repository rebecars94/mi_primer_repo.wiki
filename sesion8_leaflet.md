Visualización de datos geográficos con leaflet
================
Kimberley Isabel Orozco Cornejo
2023-06-27

# Introducción

Hoy aprenderemos sobre el mundo de la visualización de datos geográficos
utilizando la biblioteca ‘leaflet’ en R. Leaflet es una de las
bibliotecas más populares para crear mapas interactivos directamente
desde R.

Esta biblioteca es una biblioteca de código abierto, podemos utilizarla
para crear mapas increíblemente versátiles y personalizables
directamente desde nuestro entorno de trabajo de R. Con leaflet, podemos
trazar nuestros datos en mapas con características como marcadores, y
popups. Además, Leaflet es compatible con una amplia variedad de capas
de mapa, lo que nos permite elegir la apariencia exacta que deseamos
para nuestro mapa.

Para crear un mapa con leaflet, el primer paso es llamar a la función
leaflet y pasarle seguidamente la función addTiles, como se ve a
continuación:

``` r
mapa <- leaflet() |> 
  addTiles()  # Añade OpenStreetMap map por defecto

mapa
```

<div class="leaflet html-widget html-fill-item-overflow-hidden html-fill-item" id="htmlwidget-9a6bafd15bb4d5a5b319" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-9a6bafd15bb4d5a5b319">{"x":{"options":{"crs":{"crsClass":"L.CRS.EPSG3857","code":null,"proj4def":null,"projectedBounds":null,"options":{}}},"calls":[{"method":"addTiles","args":["https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",null,null,{"minZoom":0,"maxZoom":18,"tileSize":256,"subdomains":"abc","errorTileUrl":"","tms":false,"noWrap":false,"zoomOffset":0,"zoomReverse":false,"opacity":1,"zIndex":1,"detectRetina":false,"attribution":"&copy; <a href=\"https://openstreetmap.org\">OpenStreetMap<\/a> contributors, <a href=\"https://creativecommons.org/licenses/by-sa/2.0/\">CC-BY-SA<\/a>"}]}]},"evals":[],"jsHooks":[]}</script>

Observe que se abre el Viewer en su RStudio con un mapa, en el que puede
hacer Zoom, mover el mapa y ver con detalle las regiones que desee.

Ahora bien, este mapa así como está no es muy util que digamos, ya que
no nos brinda información adicional. Adicionalmente, no siempre queremos
ver todo el mapa, en algunas ocasiones queremos enfocarnos en ciertas
regiones.

Para delimitar la región del mapa que queremos ver, podemos usar varias
funciones, por ejemplo fitBounds o setView.

### fitBounds

La función fitBounds ajusta la vista al rectángulo con coordenadas
\[lng1, lat1\] – \[lng2, lat2\].

Acá es importante tener en cuenta que la función fitBounds recibe los
números en grados decimales. Si las coordenadas no están en grados
decimales (es decir, si indican Norte, Sur, Este u Oeste), deberemos
colocarlos son su signo correspondiente, de acuerdo a la siguiente
convención:

Norte : + Sur : - Este : + Oeste : -

Por ejemplo, suponga que queremos setear la vista para obtener el mapa
que se encuentra entre la longitud 5° Oeste y 10° Este, y la latitud 40°
Norte y 50° Norte.

En este caso, tendríamos: Longitud1 : -5 Longitud2: 10 Latitud1: 40
Latitud2: 50

``` r
mapa1 <- leaflet() |> 
  addTiles() |> 
  fitBounds(-5, 40, 10, 50) # longitud1, latitud1, longitud2, latitud2

mapa1
```

<div class="leaflet html-widget html-fill-item-overflow-hidden html-fill-item" id="htmlwidget-14001fbdb657c96be48d" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-14001fbdb657c96be48d">{"x":{"options":{"crs":{"crsClass":"L.CRS.EPSG3857","code":null,"proj4def":null,"projectedBounds":null,"options":{}}},"calls":[{"method":"addTiles","args":["https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",null,null,{"minZoom":0,"maxZoom":18,"tileSize":256,"subdomains":"abc","errorTileUrl":"","tms":false,"noWrap":false,"zoomOffset":0,"zoomReverse":false,"opacity":1,"zIndex":1,"detectRetina":false,"attribution":"&copy; <a href=\"https://openstreetmap.org\">OpenStreetMap<\/a> contributors, <a href=\"https://creativecommons.org/licenses/by-sa/2.0/\">CC-BY-SA<\/a>"}]}],"fitBounds":[40,-5,50,10,[]]},"evals":[],"jsHooks":[]}</script>

Práctica

Costa Rica se encuentra en el Istmo Centroamericano, dentro de las
coordenadas geográficas 8 ° y 11 ° de latitud norte y 82 ° y 85 °, de
longitud Oeste.

Cree una vista con el mapa de Costa Rica.

### setView

Con la función setView, podemos setear la vista indicando solamente el
punto central del mapa y su nivel de Zoom. Volviendo al ejemplo de Costa
Rica, si buscamos sus coordenadas en
<https://www.geodatos.net/coordenadas/costa-rica>, nos indica un valor
de 9.748917, -83.753428 (latitud, longitud).

Podemos crer entonces nuestro mapa de la siguiente manera:

``` r
mapa2 <- leaflet() |> 
  addTiles() |> 
  setView(-83.753428, 9.748917, zoom = 5) #longitud, latitud

mapa2
```

<div class="leaflet html-widget html-fill-item-overflow-hidden html-fill-item" id="htmlwidget-2848f076e5e0a599e69e" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-2848f076e5e0a599e69e">{"x":{"options":{"crs":{"crsClass":"L.CRS.EPSG3857","code":null,"proj4def":null,"projectedBounds":null,"options":{}}},"calls":[{"method":"addTiles","args":["https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",null,null,{"minZoom":0,"maxZoom":18,"tileSize":256,"subdomains":"abc","errorTileUrl":"","tms":false,"noWrap":false,"zoomOffset":0,"zoomReverse":false,"opacity":1,"zIndex":1,"detectRetina":false,"attribution":"&copy; <a href=\"https://openstreetmap.org\">OpenStreetMap<\/a> contributors, <a href=\"https://creativecommons.org/licenses/by-sa/2.0/\">CC-BY-SA<\/a>"}]}],"setView":[[9.748917,-83.753428],5,[]]},"evals":[],"jsHooks":[]}</script>

El nivel de Zoom necesario no es inmediatamente obvio en la mayoría de
los casos, por lo que conviene experimentar un poco hasta obtener una
vista que nos sirva.

#### Ejercicio

Experimente cambiando varios valores de Zoom en el código anterior.

Observe que con el zoom obtenemos un mapa más delimitado, y podemos
hacer zooom tanto como queramos. Si queremos delimitar las opciones de
Zoom, podemos indicarlo como argumento dentro de la función leaflet, de
la siguiente manera:

``` r
mapa3 <- leaflet(options = leafletOptions(minZoom = 5, maxZoom = 15)) |> 
  addTiles() |> 
   setView(-83.753428, 9.748917, zoom = 5)
  
mapa3
```

<div class="leaflet html-widget html-fill-item-overflow-hidden html-fill-item" id="htmlwidget-f81ce6d61fe2f6f92dae" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-f81ce6d61fe2f6f92dae">{"x":{"options":{"minZoom":5,"maxZoom":15,"crs":{"crsClass":"L.CRS.EPSG3857","code":null,"proj4def":null,"projectedBounds":null,"options":{}}},"calls":[{"method":"addTiles","args":["https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",null,null,{"minZoom":0,"maxZoom":18,"tileSize":256,"subdomains":"abc","errorTileUrl":"","tms":false,"noWrap":false,"zoomOffset":0,"zoomReverse":false,"opacity":1,"zIndex":1,"detectRetina":false,"attribution":"&copy; <a href=\"https://openstreetmap.org\">OpenStreetMap<\/a> contributors, <a href=\"https://creativecommons.org/licenses/by-sa/2.0/\">CC-BY-SA<\/a>"}]}],"setView":[[9.748917,-83.753428],5,[]]},"evals":[],"jsHooks":[]}</script>

Es importante notar que delimitar el mapa con las funciones setView o
fitBounds no es estrictamente necesario, sino lo indicamos leaflet se
encargará por nosotros de centrar más o menos el mapa.

## Añadir marcadores en el mapa

Ahora, suponga que queremos marcar en el mapa el lugar donde nació el
lenguage R (En la Universidad de Auckland, Nueva Zelanda). Para marcar
este punto, necesitamos añadir al widget del mapa la función
addMarkers() usando como argumentos la longitud (lng) y latitud (lat) en
grados decimales. En nuestro caso estos números son 174.768 y -36.852
respectivamente.

``` r
mapa4 <- leaflet() |> 
  addTiles() |> # Anade mapa mundial por defecto "OpenStreetMap"
  addMarkers(lng = 174.768, lat = -36.852, popup = "Donde nació R")
  
mapa4
```

<div class="leaflet html-widget html-fill-item-overflow-hidden html-fill-item" id="htmlwidget-14c37599c8ef4a0f4230" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-14c37599c8ef4a0f4230">{"x":{"options":{"crs":{"crsClass":"L.CRS.EPSG3857","code":null,"proj4def":null,"projectedBounds":null,"options":{}}},"calls":[{"method":"addTiles","args":["https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",null,null,{"minZoom":0,"maxZoom":18,"tileSize":256,"subdomains":"abc","errorTileUrl":"","tms":false,"noWrap":false,"zoomOffset":0,"zoomReverse":false,"opacity":1,"zIndex":1,"detectRetina":false,"attribution":"&copy; <a href=\"https://openstreetmap.org\">OpenStreetMap<\/a> contributors, <a href=\"https://creativecommons.org/licenses/by-sa/2.0/\">CC-BY-SA<\/a>"}]},{"method":"addMarkers","args":[-36.852,174.768,null,null,null,{"interactive":true,"draggable":false,"keyboard":true,"title":"","alt":"","zIndexOffset":0,"opacity":1,"riseOnHover":false,"riseOffset":250},"Donde nació R",null,null,null,null,{"interactive":false,"permanent":false,"direction":"auto","opacity":1,"offset":[0,0],"textsize":"10px","textOnly":false,"className":"","sticky":true},null]}],"limits":{"lat":[-36.852,-36.852],"lng":[174.768,174.768]}},"evals":[],"jsHooks":[]}</script>

Otra manera es usando por ejemplo addCircles, como se ve en el siguiente
ejemplo:

``` r
mapa5 <- leaflet() |> 
  addTiles() |> # Anade mapa mundial por defecto "OpenStreetMap"
  addCircles(lng = 174.768, lat = -36.852, radius = 100, color = "red", popup = "Donde nació R")
  
mapa5
```

<div class="leaflet html-widget html-fill-item-overflow-hidden html-fill-item" id="htmlwidget-00c232ad66688943be99" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-00c232ad66688943be99">{"x":{"options":{"crs":{"crsClass":"L.CRS.EPSG3857","code":null,"proj4def":null,"projectedBounds":null,"options":{}}},"calls":[{"method":"addTiles","args":["https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",null,null,{"minZoom":0,"maxZoom":18,"tileSize":256,"subdomains":"abc","errorTileUrl":"","tms":false,"noWrap":false,"zoomOffset":0,"zoomReverse":false,"opacity":1,"zIndex":1,"detectRetina":false,"attribution":"&copy; <a href=\"https://openstreetmap.org\">OpenStreetMap<\/a> contributors, <a href=\"https://creativecommons.org/licenses/by-sa/2.0/\">CC-BY-SA<\/a>"}]},{"method":"addCircles","args":[-36.852,174.768,100,null,null,{"interactive":true,"className":"","stroke":true,"color":"red","weight":5,"opacity":0.5,"fill":true,"fillColor":"red","fillOpacity":0.2},"Donde nació R",null,null,{"interactive":false,"permanent":false,"direction":"auto","opacity":1,"offset":[0,0],"textsize":"10px","textOnly":false,"className":"","sticky":true},null,null]}],"limits":{"lat":[-36.852,-36.852],"lng":[174.768,174.768]}},"evals":[],"jsHooks":[]}</script>

Observe que el popup nos permite indicar una leyenda para el punto
definido!

### Práctica

Cree una vista del mapa de Costa Rica (que se visualice entero) y añada
con addMarkers o addCircles las coordenadas de Heredia, Puntarenas y
Limón. Las coordenadas debe buscarlas en google, geodatos.net es una
buena opción.

### Indicar múltiples puntos en el mapa

La forma anterior de añadir “Markers” no es la más efectiva. Haremos
ahora uso de un dataset con información geográfica de las coordenadas de
distintos países.

``` r
datos_pais <- read_csv("datos/countries.csv")
```

    ## Rows: 184 Columns: 5
    ## ── Column specification ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (1): Country
    ## dbl (4): Importance, Altitude, Latitude, Longitude
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

Eliminemos las columnas Importance y Altitude que no necesitaremos, y
usemos la librería janitor para “limpiar” los nombres de las columnas:

``` r
datos_pais <- datos_pais |> 
  select(-Importance, -Altitude) |> 
  clean_names()
```

Suponga que queremos representar en el mapa aquellos países que se
empiezan con “A”.

``` r
paises_con_a <- datos_pais |> 
  filter(str_starts(country, "A"))
```

Ahora, añadamos las capas que conocemos

``` r
mi_mapa <- paises_con_a |> # conjunto de datos
  leaflet() |> # crea mapa vacío
  addTiles() |> #añade capa mapa por defecto
  addMarkers(lng = ~longitude, lat = ~latitude, popup = ~country) # añade marcadores usando las columnas indicadas del dataframe

mi_mapa
```

<div class="leaflet html-widget html-fill-item-overflow-hidden html-fill-item" id="htmlwidget-ad767a0f313fadd5f50f" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-ad767a0f313fadd5f50f">{"x":{"options":{"crs":{"crsClass":"L.CRS.EPSG3857","code":null,"proj4def":null,"projectedBounds":null,"options":{}}},"calls":[{"method":"addTiles","args":["https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",null,null,{"minZoom":0,"maxZoom":18,"tileSize":256,"subdomains":"abc","errorTileUrl":"","tms":false,"noWrap":false,"zoomOffset":0,"zoomReverse":false,"opacity":1,"zIndex":1,"detectRetina":false,"attribution":"&copy; <a href=\"https://openstreetmap.org\">OpenStreetMap<\/a> contributors, <a href=\"https://creativecommons.org/licenses/by-sa/2.0/\">CC-BY-SA<\/a>"}]},{"method":"addMarkers","args":[[33.7680065,41.000028,28.0000272,42.5407167,-11.8775768,17.2234721,-34.9964963,40.7696272,-24.7761086,47.2000338,40.3936294],[66.2385139,19.9999619,2.9999825,1.5732033,17.5691241,-61.9554608,-64.9672817,44.6736646,134.755,13.199959,47.7872508],null,null,null,{"interactive":true,"draggable":false,"keyboard":true,"title":"","alt":"","zIndexOffset":0,"opacity":1,"riseOnHover":false,"riseOffset":250},["Afghanistan","Albania","Algeria","Andorra","Angola","Antigua and Barbuda","Argentina","Armenia","Australia","Austria","Azerbaijan"],null,null,null,null,{"interactive":false,"permanent":false,"direction":"auto","opacity":1,"offset":[0,0],"textsize":"10px","textOnly":false,"className":"","sticky":true},null]}],"limits":{"lat":[-34.9964963,47.2000338],"lng":[-64.9672817,134.755]}},"evals":[],"jsHooks":[]}</script>

Muy bien! Hemos aprendido las funcionalidades básicas de la librería
leaflet, que nos brinda una herramienta relativamente sencilla pero muy
poderosa para la representación de información en mapas. La librería
leaflet tiene muchas otras funcionalidades, puede explorarlas más
profundamente en el siguiente enlace
<https://rstudio.github.io/leaflet/map_widget.html>.
