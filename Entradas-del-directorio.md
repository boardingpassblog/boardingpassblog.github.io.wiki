# Descripción

En esta sección, aprenderás cómo agregar nuevas entradas al directorio y utilizar los atributos correspondientes para personalizar y enriquecer el contenido. Utilizaremos la funcionalidad de Prose.io, una herramienta de edición de contenido que se integra con GitHub, para facilitar el proceso de edición y publicación.

## Atributos

| Parámetro | Elemento | Descripción |
| --- | --- | --- |
| `title` | text | Permite introducir el nombre de la entrada del directorio. |
| `date` | text | Permite especificar la fecha de la entrada del directorio. Por defecto, se establece como CURRENT_DATETIME, lo que indica la fecha y hora actual. |
| `published` | checkbox | Permite decidir si se debe publicar la entrada o mantenerla como borrador. Si se selecciona, la entrada se mostrará en el directorio; de lo contrario, solo estará visible para el editor. |
| `region` | select | Permite seleccionar la región geográfica de Venezuela a la que pertenece la entrada. |
| `state` | select | Permite seleccionar el estado de Venezuela al que pertenece la entrada. |
| `phone_number` | text  | Permite ingresar el número de teléfono relacionado con la entrada. |
| `address` | text  | Permite ingresar la dirección física o ubicación de la entrada. |
| `website` | text  | Permite ingresar la dirección del sitio web relacionado con la entrada. |
| `facebook_user` | text  | Permite ingresar el nombre de usuario de Facebook relacionado con la entrada. |
| `twitter_user` | text  | Permite ingresar el nombre de usuario de Twitter relacionado con la entrada. |
| `instagram_user` | text  | Permite ingresar el nombre de usuario de Instagram relacionado con la entrada. |
| `services` | multiselect | Permite seleccionar los servicios que ofrece la entrada. Es útil para indicar los servicios disponibles |
| `featured` | checkbox | Permite marcar la entrada como destacada en la sección de Directorio. Cuando se selecciona, la entrada ofrece mayores detalles e información, incluyendo una reseña de la misma. |
| `image` | text | Permite ingresar la ruta o URL de la imagen relacionada con la entrada. |
| `types` | multiselect | Permite seleccionar los tipos o categorías a los que pertenece la entrada. |

## ¿Cómo agregar entradas al directorio?

1. Accede a [Prose](https://prose.io/).
2. Inicia sesión en tu cuenta de GitHub y accede al repositorio del proyecto [boardingpassblog.github.io](https://prose.io/#boardingpassblog/boardingpassblog.github.io).
3. En la rama principal (main), navega hasta la carpeta [_directorio](https://prose.io/#boardingpassblog/boardingpassblog.github.io/tree/main/_directorio).
4. Crea un nuevo archivo.
5. En el encabezado, que por defecto aparece como "Untitled", introduce el título que has elegido para la entrada.
6. En el apartado "A New Post", borra el contenido predeterminado.
7. A continuación, selecciona los metadatos en la barra lateral derecha.
8. Completa los campos relevantes y requeridos para personalizar el contenido de la entrada destinada al directorio.
9. Una vez que tengas toda la información necesaria, selecciona la opción "Guardar".
10. En el campo para describir los cambios, añade un nombre para el commit y presiona el botón correspondiente.
11. ¡Tu entrada al directorio estará lista!
