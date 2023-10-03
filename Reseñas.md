# Descripción

En esta sección, aprenderás cómo agregar la reseña para las entradas destacadas del directorio y utilizar los atributos correspondientes para enriquecer el contenido. Para simplificar el proceso de edición y publicación, utilizaremos Prose.io, una herramienta de edición de contenido que se integra con GitHub.

## Atributos

| Parámetro | Elemento | Descripción |
| --- | --- | --- |
| `layout` | hidden | Determina el diseño o formato de la reseña. |
| `title` | text | Permite ingresar el nombre de la reseña de la entrada destacada del directorio. |
| `date` | text | Permite especificar la fecha de la creación de la reseña. Por defecto, se establece como CURRENT_DATETIME, lo que indica la fecha y hora actual. |
| `published` | checkbox | Permite decidir si se debe publicar la reseña o mantenerla como borrador. Si se selecciona, se publicará; de lo contrario, se guardará como borrador. |
| `author` | text | Permite especificar el nombre del autor de la reseña. |
| `image` | text | Permite ingresar la ruta o URL de la imagen relacionada con la reseña. |
| `audio` | text | Permite indicar la ruta del archivo de audio relacionado con la reseña. |
| `title_carousel` | text  | Permite agregar un título para el carrusel de imágenes relacionado con la reseña. |
| `image_carousel` | textarea | Permite agregar las rutas de las imágenes que se mostrarán en el carrusel de la reseña. |

## ¿Cómo agregar entradas al directorio?

1. Accede a [Prose](https://prose.io/).
2. Inicia sesión en tu cuenta de GitHub y accede al repositorio del proyecto [boardingpassblog.github.io](https://prose.io/#boardingpassblog/boardingpassblog.github.io).
3. En la rama principal (main), navega hasta la carpeta [_review](https://prose.io/#boardingpassblog/boardingpassblog.github.io/tree/main/_review).
4. Crea un nuevo archivo.
5. En el encabezado, que por defecto aparece como "Untitled", introduce el título que has elegido para la reseña, el cual debe corresponder con el mismo título de la entrada del directorio destacada al que se quiere relacionar la reseña.
6. En el apartado "A New Post", borra el contenido predeterminado.
7. A continuación, selecciona los metadatos en la barra lateral derecha.
8. Completa los campos relevantes y requeridos para personalizar el contenido de la reseña.
9. Una vez que tengas toda la información necesaria, selecciona la opción "Guardar".
10. En el campo para describir los cambios, añade un nombre para el commit y presiona el botón correspondiente.
11. ¡Tu reseña estará lista!
