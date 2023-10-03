# Descripción

En esta sección, te mostraré cómo agregar nuevos boletines al sitio web de Boarding Pass utilizando la funcionalidad de Prose.io, una herramienta de edición de contenido que se integra con GitHub. Además, se explicarán los diferentes atributos que componen estas publicaciones y cómo utilizarlos para personalizar y enriquecer el contenido.

## Atributos

| Parámetro | Elemento | Descripción |
| --- | --- | --- |
| `layout` | hidden | Indica el diseño de la publicación. |
| `title` | text | Permite introducir el título descriptivo que identificará el contenido. |
| `date` | text | Permite especificar la fecha de publicación de la entrada. Por defecto, se establece como CURRENT_DATETIME, lo que indica la fecha y hora actual. |
| `published` | checkbox | Un checkbox que indica si la publicación debe publicarse inmediatamente o si se debe dejar como borrador. Si se marca como true, la publicación será publicada. |
| `author` | text | Permite ingresar el nombre del autor de la publicación. |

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












