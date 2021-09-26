# ApiWikiDexAppAssetBundle

Obtiene datos de configuración del wiki, y el CSS y scripts generales.

Está disponible como `action=wikidexappassetbundle`

## Invocación

Para que se beneficie de la caché de servidor, debe invocarse exactamente con esta URL:

`/api.php?action=wikidexappassetbundle&format=json&formatversion=2`

## Parámetros de entrada

No tiene parámetros de entrada propios

## Estructura de salida

El retorno es un elemento `wikidexappassetbundle` que tiene esta estructura:

| Elemento         | Tipo       | Comentarios                                                                           |
|------------------|------------|---------------------------------------------------------------------------------------|
| mainpage         | string     | Nombre de la página principal                                                         |
| base             | string     | URL de la página principal                                                            |
| mediawikiversion | string     | Versión de MediaWiki (por si conviene realizar alguna comprobación de compatibilidad) |
| resources        | resource[] | Lista de recursos                                                                     |

El elemento `resource` tiene esta estructura:

| Elemento      | Tipo    | Comentarios                           |
|---------------|---------|---------------------------------------|
| title         | string  | Título del recurso (página)           |
| contentformat | string  | Formato (text/css, text/javascript)   |
| contentmodel  | string  | Modelo de contenido (css, javascript) |
| content       | content | Contenido del recurso                 |

El elemento `content` contiene el contenido del recurso. En json con formatversion=2 será directamente el contenido. Si no, estará en un elemento `*` anidado.

### Ejemplo de salida

```json
{
  "wikidexappassetbundle": {
    "mainpage": "WikiDex",
    "base": "https://www.wikidextest.net/wiki/WikiDex",
    "mediawikiversion": "1.36.1",
    "resources": [
      {
        "title": "MediaWiki:App/estilos.css",
        "contentformat": "text/css",
        "contentmodel": "css",
        "content": "(snip)"
      },
      {
        "title": "MediaWiki:App/estilosdiurnos.css",
        "contentformat": "text/css",
        "contentmodel": "css",
        "content": "(snip)"
      },
      {
        "title": "MediaWiki:App/estilosnocturnos.css",
        "contentformat": "text/css",
        "contentmodel": "css",
        "content": "(snip)"
      },
      {
        "title": "MediaWiki:App/scripts.js",
        "contentformat": "text/javascript",
        "contentmodel": "javascript",
        "content": "(snip)"
      }
    ]
  }
}
```

== Notas ==

Los scripts y estilos que se obtienen siempre son estos:

* MediaWiki:App/estilos.css
* MediaWiki:App/estilosdiurnos.css
* MediaWiki:App/estilosnocturnos.css
* MediaWiki:App/scripts.js

No se descarta que en un futuro puedan haber más.