# La Paz con relieve real

Vuelo 3D interactivo sobre el relieve real de La Paz y El Alto, en Bolivia, con el Illimani y las diez líneas de Mi Teleférico en su ubicación real. Hecho con Three.js y WebGL.

**Ábrelo aquí:** [https://jchelo21.github.io/lapaz-relieve/](https://jchelo21.github.io/lapaz-relieve/)

![Vista aérea de La Paz con las líneas de Mi Teleférico](og-preview.jpg)

## Controles

- **Vuelo automático:** la cámara recorre la ciudad. Puedes pausar y reanudar el vuelo.
- **Vista libre:** arrastra con el mouse o el dedo para girar la cámara y usa la rueda o dos dedos para acercarte o alejarte.
- **Viajar en una línea:** sigue una de las diez líneas de Mi Teleférico: Roja, Amarilla, Verde, Azul, Naranja, Blanca, Celeste, Morada, Café y Plateada.
- **Luz:** cambia entre día, atardecer y noche.
- **Exageración vertical:** ajusta el relieve entre 1× y 3×. La exageración vertical predeterminada es **1,5×**; elige **1×** para ver las proporciones reales.
- **Etiquetas:** muestra u oculta los nombres de lugares y estaciones.
- El botón **Ocultar controles** oculta el panel. En el celular, el panel comienza oculto.

## Fuentes de datos reales

- **Relieve:** [AWS Terrain Tiles / Mapzen Terrain Tiles](https://registry.opendata.aws/terrain-tiles/), en formato Terrarium. Se usa el nivel de zoom 14 para la zona de la ciudad y los niveles 11 y 13 para sus alrededores. Este conjunto combina varias fuentes de elevación, entre ellas SRTM. Consulta las [atribuciones de Terrain Tiles](https://github.com/tilezen/joerd/blob/master/docs/attribution.md).
- **Cobertura del suelo:** [ESA WorldCover 10 m 2021 v200](https://esa-worldcover.org), para identificar zonas urbanas, vegetación y nieve. © ESA WorldCover project 2021 / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium, licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Teleférico y vías:** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), datos disponibles bajo la licencia [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/). De aquí provienen las líneas y estaciones de Mi Teleférico y las vías principales.

## Qué es ilustrativo

Los **edificios son ilustrativos**: se generan sobre las zonas urbanas y no representan edificios individuales reales. Los colores del terreno también se generan a partir de los datos; no son imágenes satelitales. Las cabinas, las líneas y sus colores están adaptados para que se distingan mejor.

La escena combina una zona más detallada de La Paz con un terreno de menor detalle para los alrededores. En algunas vistas puede notarse ligeramente la unión entre ambas.

## Ejecutar en local

Sirve esta carpeta con un servidor web local, por ejemplo:

```sh
python3 -m http.server 8000
```

Después abre `http://localhost:8000` en un navegador con WebGL. Three.js r170 y OrbitControls están incluidos en `vendor/` (licencia MIT). Los datos procesados del terreno están en `data/`.

Este es un proyecto no oficial, inspirado en La Paz y su transporte público.
