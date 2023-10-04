
# [Descripción](https://github.com/boardingpassblog/boardingpassblog.github.io/wiki/Publicaciones#descripci%C3%B3n)

En esta sección, aprenderás cómo agregar nuevas publicaciones al sitio web de Boarding Pass utilizando la funcionalidad de Prose.io, una herramienta de edición de contenido que se integra con GitHub. Además, se describirán los diversos atributos que componen estas publicaciones y cómo utilizarlos para personalizar y enriquecer el contenido.

## Atributos

| Parámetro | Elemento | Descripción |
| --- | --- | --- |
| `layout` | hidden | Indica el diseño de la publicación. |
| `title` | text | Permite introducir el título descriptivo que identificará el contenido. |
| `date` | text | Permite especificar la fecha de publicación de la entrada. Por defecto, se establece como CURRENT_DATETIME, lo que indica la fecha y hora actual. |
| `description` | text  | Proporciona un resumen breve del contenido. |
| `featured` | checkbox | Un checkbox que permite destacar la publicación en la página principal. |
| `published` | checkbox | Un checkbox que indica si la publicación debe publicarse inmediatamente o si se debe dejar como borrador. Si se marca como true, la publicación será publicada. |
| `image` | text | Permite indicar la ruta de la imagen relacionada con la publicación. |
| `image-text` | text | Texto que describe la imagen relacionada con la publicación. |
| `banner-image` | text | Permite indicar la ruta del banner relacionado con la publicación. |
| `banner-alt` | text | Este campo de texto te permite ingresar el texto alternativo para el banner de la publicación. |
| `banner-url` | text | Permite especificar el enlace asociado al banner de la publicación. |
| `title_carousel` | text | Permite agregar un título para el carrusel de imágenes. |
| `image_carousel` | textarea | Este campo de texto permite agregar las rutas de las imágenes para el carrusel. Se puede ingresar una ruta de imagen por línea. |
| `author` | text | Permite ingresar el nombre del autor de la publicación. |
| `categories` | multiselect | Permite seleccionar las categorías de la publicación. Es un campo de selección múltiple, donde se puede elegir una o varias categorías de la lista proporcionada. |
| `audio` | text  | Este campo de texto permite indicar la ruta del archivo de audio relacionado con la publicación, si no se introduce un valor para este atributo, se colocó un audio por defecto proporcionado por el servicio de _responsivevoice_ el cual reproduce el contenido de la publicación. |

## ¿Cómo publicar un post?

1. Accede a [Prose](https://prose.io/).
2. Inicia sesión en tu cuenta de GitHub y accede al repositorio del proyecto [boardingpassblog.github.io](https://prose.io/#boardingpassblog/boardingpassblog.github.io).
3. En la rama principal (main), navega hasta la carpeta [_posts](https://prose.io/#boardingpassblog/boardingpassblog.github.io/tree/main/_posts).
4. Crea un nuevo archivo.
5. En el encabezado, que por defecto aparece como "Untitled", introduce el título que has elegido para la publicación.
6. En el apartado "A New Post", borra el contenido predeterminado y coloca toda la información relacionada con la publicación.
7. A continuación, selecciona los metadatos en la barra lateral derecha.
8. Completa los campos relevantes y requeridos para personalizar el contenido de la publicación.
9. Una vez que tengas toda la información necesaria, selecciona la opción "Guardar".
10. En el campo para describir los cambios, añade un nombre para el commit y presiona el botón correspondiente.
11. ¡Tu publicación estará lista!



















