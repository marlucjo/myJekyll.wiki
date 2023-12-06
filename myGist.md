### Los gists

Los [gist](https://docs.github.com/es/get-started/writing-on-github/editing-and-sharing-content-with-gists/creating-gists) proporcionan una manera sencilla de compartir fragmentos de código con otros usuarios. Todo gist es un repositorio Git, lo que significa que se puede bifurcar y clonar. Si está conectado a GitHub, cuando cree un gist, este se asociará a su cuenta y lo verá en su lista de gists cuando navegue a la [página principal del gist](https://gist.github.com/marlucjo).

1. Desde tu página principal del gist (https://gist.github.com/marlucjo).
2. Pulsa + para nuevo gist.
3. Opcionalmente, en el campo "Descripción del gist", escribe una descripción para el gist.
4. En el campo "Nombre de archivo incluida la extensión", escribe un nombre de archivo para el gist, incluidas las ``extensiones`` de archivo. Por ejemplo ``.geojson``.
5. En el campo de contenido del archivo, escribe el texto del gist. Por ejemplo lo tomamos de ``https://geojson.io/``.

```txt
{
  "t{
  "type": "FeatureCollection",
  "features": []
}
```
6. También puede crear un gist interno haciendo clic en  y haciendo clic en Create internal gist.

Ejemplo: ``map.geojson`` https://gist.github.com/marlucjo/e3c01a566acbbd6caa2096fa8af7821e

### [Compartiendo geodatos](https://geoinnova.org/blog-territorio/geojson-io-herramienta-para-generar-geodatos/)

1. Accedemos a https://geojson.io/
2. Creamos un archivo geojson o topojson
3. Pegamos el contenido de esos archivos en un gist de GiHub
4. Utilizamos la URL generada directamente en nuestro navegador, para compartirlos. Por ejemplo:

``http://geojson.io/#id=gist:`` + **URL**

https://geojson.io/#id=gist:marlucjo/e3c01a566acbbd6caa2096fa8af7821e

https://geojson.io/#id=gist:marlucjo/a154cc18e277e0c4b9e7769f5aefc2c6/raw/c10eb4473729f72922c1036b5b4210f50d7fc07a/map.geojson
