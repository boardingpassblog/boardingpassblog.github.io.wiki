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
| `enlace-X` | text | Permite ingresar la ruta del enlace X. Es un campo de texto donde se debe proporcionar la ruta de acceso o URL del enlace. |
| `title-enlace-X` | text | Permite ingresar el título del enlace X. Es un campo de texto donde se debe proporcionar el título del enlace. |
| `featured-enlace-X` | checkbox | Permite destacar el enlace X en el boletín. |
| `description-enlace-X` | text | Permite indicar la descripción del enlace X. |
| `image-enlace-X` | text | Permite indicar la ruta de la imagen relacionada con el enlace X. Se debe proporcionar la ruta de acceso o URL de la imagen. |
| `banner-enlace-X` | text | Permite indicar la ruta del primer banner relacionado con el enlace X. Se debe proporcionar la ruta de acceso o URL del banner. |
| `banner-image-enlace-X` | text | Permite indicar la imagen del primer banner relacionado con el enlace X. Se debe proporcionar la ruta de acceso o URL de la imagen del banner. |
| `banner-alt-enlace-X` | text | Permite indicar el atributo "alt" del primer banner del enlace X. El atributo "alt" proporciona texto alternativo para la imagen del banner, que se muestra si la imagen no se puede cargar. |
| `banner-event-enlace-X` | text | Permite indicar el nombre del evento relacionado con el primer banner del enlace X. Se puede ingresar el nombre del evento en este campo. |

## ¿Cómo publicar un boletín?

1. Accede a [Prose](https://prose.io/).
2. Inicia sesión en tu cuenta de GitHub y accede al repositorio del proyecto [boardingpassblog.github.io](https://prose.io/#boardingpassblog/boardingpassblog.github.io).
3. En la rama principal (main), navega hasta la carpeta [_boletines](https://prose.io/#boardingpassblog/boardingpassblog.github.io/tree/main/_boletines).
4. Crea un nuevo archivo.
5. En el encabezado, que por defecto aparece como "Untitled", introduce el título que has elegido para el boletín.
6. En el apartado "A New Post", borra el contenido predeterminado.
7. A continuación, selecciona los metadatos en la barra lateral derecha.
8. Completa los campos relevantes y requeridos para personalizar el contenido del boletín.
9. Es importante tomar en cuenta, que se pueden incluir hasta 10 enlaces, pueden ser externos o internos del sitio web de Boarding Pass.
9. Una vez que tengas toda la información necesaria, selecciona la opción "Guardar".
10. En el campo para describir los cambios, añade un nombre para el commit y presiona el botón correspondiente.
11. ¡Tu boletín estará listo!












