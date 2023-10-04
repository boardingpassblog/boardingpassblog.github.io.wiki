# Descripción

Los banners en nuestra página web son elementos visuales destacados que se utilizan para mostrar publicidad y promociones. Esta sección de la wiki tiene como objetivo proporcionar información detallada sobre los atributos de cada banner, así como instrucciones sobre cómo cambiarlos y agregar eventos para contabilizar las vistas y clics.

Cada banner en nuestra página web está identificado de manera única, lo que facilita su manejo y seguimiento. En esta sección, se encontrará una descripción exhaustiva de los atributos disponibles para cada banner, lo que permitirá personalizar el contenido publicitario de forma efectiva.

## Atributos

| Parámetro | Descripción |
| --- | --- |
| `image` | Permite ingresar la ruta o URL de la imagen relacionada con la reseña. |
| `alt` | Permite ingresar un texto descriptivo que se muestra cuando la imagen no se carga correctamente o no está disponible. |  
| `event` | Permite ingresar el nombre del evento que se utiliza para registrar una interacción específica asociada al banner. Representa específicamente los clics en el banner que redirige a una página web específica. |  
| `view` |  Permite ingresar el nombre del evento de la vista para contabilizar el número de veces que el banner ha sido visualizado por los visitantes. Cada vez que el banner se carga y se muestra en la página web, se registra una vista. Este dato es útil para medir la visibilidad y el alcance del banner, así como para evaluar su efectividad en términos de exposición al público objetivo. |  
| `url` | Permite especificar la dirección web a la que se redirigirá a los usuarios cuando interactúen con el banner. |  

## ¿Cómo cambiar los banners?

1. Accede a [Prose](https://prose.io/).
2. Inicia sesión en tu cuenta de GitHub y accede al repositorio del proyecto [boardingpassblog.github.io](https://prose.io/#boardingpassblog/boardingpassblog.github.io).
3. En la rama principal (main), navega hasta la carpeta [_data](https://prose.io/#boardingpassblog/boardingpassblog.github.io/tree/main/_data).
4. En la carpeta _data, navega hasta el archivo [ads.yml](https://prose.io/#boardingpassblog/boardingpassblog.github.io/edit/main/_data/ads.yml).
5. Puedes sustituir la información por defecto de cada uno de los atributos, por la requerida y pertinente.
6. Es importante tomar en cuenta, que si se desea agregar el contador de clics se debe agregar el atributo de **event** con el nombre alusivo con el que se quiere llevar a cabo la contabilización de clics al banner y si se desea agregar el contador de vistas se debe agregar el atributo de **view** con el nombre alusivo con el que se quiere llevar a cabo la contabilización de vistas al banner.
6. Una vez que tengas toda la información necesaria, selecciona la opción "Guardar".
7. En el campo para describir los cambios, añade un nombre para el commit y presiona el botón correspondiente.
8. ¡Tus banners estarán listos!

## ¿Cómo visualizar la contabilización de clics y vistas de banners?

1. Accede a [Google Analytics](https://analytics.google.com/).
2. Inicia sesión con la cuenta de Boarding Pass.
3. En el menú principal ubicado en la parte superior izquierda de la pantalla, seleccionar la opción "Behavior".
4. Haz clic en "Events" y luego elige "Overview" u otra opción relevante relacionada con eventos, según lo que desees analizar.
5. En la página de visión general de eventos, verás una tabla que muestra los eventos más populares en tu sitio web.
6. Para obtener más detalles sobre un evento en particular, haz clic en su nombre en la tabla. Esto te llevará a una página con información más detallada sobre ese evento, incluyendo categoría, acción, etiquetas y otras métricas relevantes.
7. ¡De esta manera visualizarás los reportes de contabilización de los clics y vistas de cada banner configurado!











