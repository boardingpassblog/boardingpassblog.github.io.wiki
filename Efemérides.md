# Descripción

En esta sección de nuestro sitio web, te explicaremos cómo agregar efemérides a la marquesina superior que se muestra en todas las páginas. Las efemérides son eventos o fechas conmemorativas que deseamos resaltar y compartir con nuestros visitantes.

## ¿Cómo agregar efemérides?

1. Accede a [Prose](https://prose.io/).
2. Inicia sesión en tu cuenta de GitHub y accede al repositorio del proyecto [boardingpassblog.github.io](https://prose.io/#boardingpassblog/boardingpassblog.github.io).
3. En la rama principal (main), navega hasta la carpeta [efemerides](https://prose.io/#boardingpassblog/boardingpassblog.github.io/tree/main/efemerides).
4. Accede al archivo de [efemerides.json](https://prose.io/#boardingpassblog/boardingpassblog.github.io/edit/main/efemerides/efemerides.json).
5. Identifica la fecha en la que deseas agregar la nueva efeméride. Por ejemplo, si quieres agregar una efeméride para el 5 de enero, busca la sección correspondiente a esa fecha dentro del archivo JSON, si no se encuentra agrégala donde corresponda.
6. Si estás utilizando una lista para las efemérides de una fecha en particular, agrega la nueva efeméride como un elemento adicional dentro de esa lista. Por ejemplo:

      > "5 de enero": ["Nueva efeméride 1", "Nueva efeméride 2"],

      Si ya existe una lista en esa fecha, simplemente agrega las nuevas efemérides separadas por comas dentro de los corchetes.

7. Si estás utilizando atributos individuales para una fecha en particular, agrega un nuevo atributo con la fecha como clave y la efeméride como valor. Por ejemplo:
 
       > "5 de enero": "Nueva efeméride 1",

8. Guarda los cambios realizados en el archivo JSON, para ello selecciona la opción "Guardar".
10. En el campo para describir los cambios, añade un nombre para el commit y presiona el botón correspondiente.
11. ¡Tu efeméride estará lista!