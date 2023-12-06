### Los gists

Los [gist](https://docs.github.com/es/get-started/writing-on-github/editing-and-sharing-content-with-gists/creating-gists) proporcionan una manera sencilla de compartir fragmentos de código con otros usuarios. Todo gist es un repositorio Git, lo que significa que se puede bifurcar y clonar. Si está conectado a GitHub, cuando cree un gist, este se asociará a su cuenta y lo verá en su lista de gists cuando navegue a la [página principal del gist](https://gist.github.com/marlucjo).

1. Desde tu página principal del gist (https://gist.github.com/marlucjo).
2. Pulsa + para nuevo gist.
3. Opcionalmente, en el campo "Descripción del gist", escribe una descripción para el gist.
4. En el campo "Nombre de archivo incluida la extensión", escribe un nombre de archivo para el gist, incluidas las ``extensiones`` de archivo. Por ejemplo ``.geojson``.
5. En el campo de contenido del archivo, escribe el texto del gist. Por ejemplo lo tomamos de ``https://geojson.io/``.

```txt
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "id": 104,
      "properties": {
        "ID_POL": 107,
        "PROVINCIA": "05",
        "MUNICIPIO": "022",
        "C_TIP_MONT": 1,
        "NUM_MONTE": "0000000060",
        "MONT": "0502210000000060",
        "PROCCAPT": "GPS",
        "PRECISIO": "E10",
        "RECURSOP": "TERRENO",
        "CARTOPROP": "DGMN",
        "FECHACTU": 20090707,
        "OBSERVAC": "Levantamiento de mojones con gps CF2",
        "T_SUP_EST": 5484.9986,
        "PERIMETER": 38816.925172,
        "Eti": "060",
        "Categoria": "PE"
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
```
6. También puede crear un gist interno haciendo clic en  y haciendo clic en Create internal gist.

Ejemplo: ``map.geojson`` https://gist.github.com/marlucjo/e3c01a566acbbd6caa2096fa8af7821e

### [Compartiendo geodatos](https://geoinnova.org/blog-territorio/geojson-io-herramienta-para-generar-geodatos/)

1. Accedemos a https://geojson.io/
2. Creamos un archivo geojson o topojson
3. Pegamos el contenido de esos archivos en un gist de GiHub
4. Utilizamos la URL generada directamente en nuestro navegador, para compartirlos. Por ejemplo:

``http://geojson.io/#id=gist:``

https://geojson.io/#id=gist:marlucjo/e3c01a566acbbd6caa2096fa8af7821e

