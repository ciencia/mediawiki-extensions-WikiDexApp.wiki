# ApiWikiDexPage

Obtiene la información de una página.

Está disponible como `action=wikidexpage`

## Invocación

Para que se beneficie de la caché de servidor, debe invocarse exactamente con esta URL:

`/api.php?action=wikidexpage&format=json&formatversion=2&title=%s`

Donde `%s` debe sustituirse por el nombre de la página, con la URL correctamente codificada. Según pruebas realizadas, la codificación de la app es codificar caracteres especiales y no ASCII, a excepción de los siguientes caracteres, que no son codificados: `! ' ( )`. Los espacios son codificados también (el carácter `_` no se usa en sustitución del espacio, se usa `%20`). Debe usar las mayúsculas correctamente (primera letra en mayúsculas). Cualquier forma de codificar el título de la página no especificado aquí, generará la misma información, pero la página no será almacenada en la caché del servidor.

## Parámetros de entrada

* `title`: Título de la página a obtener.

## Estructura de salida

El retorno es un elemento `wikidexpage` que tiene esta estructura:

| Elemento      | Tipo       | Comentarios                                                                                                                                            |
|---------------|------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| redirects     | redirect[] | Lista de redirecciones                                                                                                                                 |
| title         | string     | Título del recurso (página)                                                                                                                            |
| text          | content    | Contenido de la página                                                                                                                                 |
| displaytitle  | string     | (Elemento opcional) Título para mostrar. Algunas páginas pueden mostrar un título diferente al nombre de la página                                     |
| noeditsection | bool       | (Elemento opcional) Vendrá informado a `true` si no deben mostrarse enlaces de editar sección                                                          |
| notoc         | bool       | (Elemento opcional) Vendrá informado a `true` si no debe mostrarse la tabla de contenidos                                                              |
| sections      | section[]  | Lista de secciones (tabla de contenidos)                                                                                                               |
| categories    | category[] | Lista de categorías                                                                                                                                    |
| userCanEdit   | bool       | Indica si el usuario actual (según la sesión activa, o usuario anónimo) tiene permitido editar la página (en base al nivel de protección de la página) |

El elemento `redirect` tiene esta estructura:

| Elemento | Tipo   | Comentarios                             |
|----------|--------|-----------------------------------------|
| from     | string | Título original antes de la redirección |
| to       | string | Título final después de la redirección  |

Podría haber más de un elemento, pero actualmente solo se permite 1 nivel de redirecciones.

El elemento `content` contiene el contenido de la página, en formato HTML. En json con `formatversion=2` será directamente el contenido. Si no, estará en un elemento `*` anidado.

El elemento `section` tiene esta estructura:

| Elemento  | Tipo          | Comentarios                                                                                                                      |
|-----------|---------------|----------------------------------------------------------------------------------------------------------------------------------|
| toclevel  | number        | Nivel de TOC (eL primer nivel siempre es 1)                                                                                      |
| level     | string        | Nivel de encabezado (normalmente empieza en 2)                                                                                   |
| line      | string        | Título de la sección                                                                                                             |
| number    | string        | Número de la sección (si está anidada, puede tener formato "1.1", etc)                                                           |
| index     | string        | Indice de la sección. Se puede usar para editar la sección indicada. Puede venir vacío si es una transclusión de otra página     |
| fromtitle | string\|false | Título de la página que proporciona la sección. La sección puede venir de otra página transcluida, o ser una sección no editable |
| anchor    | string        | Ancla/ID de la sección para navegar a ella                                                                                       |

El elemento `category` tiene esta estructura:

| Elemento | Tipo   | Comentarios                                                                                               |
|----------|--------|-----------------------------------------------------------------------------------------------------------|
| sortkey  | string | Clave de ordenación                                                                                       |
| category | string | Nombre de la categoría (sin el espacio de nombres "Categoría:")                                           |
| hidden   | string | (Elemento opcional) Informado a `true` si se trata de una categoría oculta (normalmente de mantenimiento) |

### Ejemplo de salida

```json
{
    "wikidexpage": {
        "redirects": [
            {
                "from": "Ash",
                "to": "Ash Ketchum"
            }
        ],
        "title": "Ash Ketchum",
        "text": "(snip)",
        "sections": [
            {
                "toclevel": 1,
                "level": "2",
                "line": "Historia",
                "number": "1",
                "index": "1",
                "fromtitle": "Ash_Ketchum",
                "byteoffset": 2529,
                "anchor": "Historia"
            },
            {
                "toclevel": 2,
                "level": "3",
                "line": "Temporadas 1 - 5",
                "number": "1.1",
                "index": "2",
                "fromtitle": "Ash_Ketchum",
                "byteoffset": 2565,
                "anchor": "Temporadas_1_-_5"
            },
            {
                "toclevel": 2,
                "level": "3",
                "line": "Temporadas 6 - 9",
                "number": "1.2",
                "index": "3",
                "fromtitle": "Ash_Ketchum",
                "byteoffset": 7256,
                "anchor": "Temporadas_6_-_9"
            },
            {
                "toclevel": 2,
                "level": "3",
                "line": "Temporadas 10 - 13",
                "number": "1.3",
                "index": "4",
                "fromtitle": "Ash_Ketchum",
                "byteoffset": 10408,
                "anchor": "Temporadas_10_-_13"
            },
            {
                "toclevel": 2,
                "level": "3",
                "line": "Temporadas 14 - 16",
                "number": "1.4",
                "index": "5",
                "fromtitle": "Ash_Ketchum",
                "byteoffset": 12852,
                "anchor": "Temporadas_14_-_16"
            },
            {
                "toclevel": 2,
                "level": "3",
                "line": "Temporadas 17 - 19",
                "number": "1.5",
                "index": "6",
                "fromtitle": "Ash_Ketchum",
                "byteoffset": 17842,
                "anchor": "Temporadas_17_-_19"
            },
            {
                "toclevel": 2,
                "level": "3",
                "line": "Temporada 20 - 22",
                "number": "1.6",
                "index": "7",
                "fromtitle": "Ash_Ketchum",
                "byteoffset": 30627,
                "anchor": "Temporada_20_-_22"
            },
            {
                "toclevel": 2,
                "level": "3",
                "line": "Temporada 23 - Actualidad",
                "number": "1.7",
                "index": "8",
                "fromtitle": "Ash_Ketchum",
                "byteoffset": 49326,
                "anchor": "Temporada_23_-_Actualidad"
            },
            {
                "toclevel": 1,
                "level": "2",
                "line": "Apariencia",
                "number": "2",
                "index": "9",
                "fromtitle": "Ash_Ketchum",
                "byteoffset": 58561,
                "anchor": "Apariencia"
            },
            {
                "toclevel": 1,
                "level": "2",
                "line": "Otros personajes",
                "number": "15",
                "index": "",
                "fromtitle": false,
                "byteoffset": null,
                "anchor": "Otros_personajes"
            }
        ],
        "categories": [
            {
                "sortkey": "",
                "category": "Personajes_del_anime"
            },
            {
                "sortkey": "",
                "category": "Artículos_con_enlaces_rotos_a_archivos",
                "hidden": true
            }
        ],
        "userCanEdit": true
    }
}
```

## Errores

Esta api puede retornar error en los siguientes casos (además de casos no controlados):

* Si la página no existe, se retorna `missingtitle`.
* Si el nombre de la página no es válido (caracteres no soportados, etc), se retorna `invalidtitle`.
* Si la página no puede existir, se retorna `pagecannotexist`.
* Si no hay permisos para ver la página (actualmente esto no sucederá nunca), se retorna `cannotviewtitle`.
* La generación del código HTML de cada página se guarda en caché para ser reutilizado. En caso de generación masiva de páginas, puede producirse el error `concurrency-limit` si el usuario trata de generar el HTML de muchas páginas que no se encuentran en caché en poco tiempo.

```json
{
  "error": {
    "code": "invalidtitle",
    "info": "Bad title \"no valido[]\"."
  }
}
```

## Notas

* Las **redirecciones** se resuelven automáticamente. Si se solicita una redirección, la respuesta contendrá la información de la página final de la redirección, rellenando el elemento `redirects`. El tiempo de almacenamiento en caché de las peticiones con redirección se verá reducido drásticamente.