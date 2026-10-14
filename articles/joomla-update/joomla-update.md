<!--
{
    "source": "https://docs.joomla.org/Help4.x:Joomla_Update",
    "title": "Actualizaci\u00f3n de Joomla: Introducci\u00f3n",
    "description": " ",
    "author": ""
}
-->

## Descripción

Esta página permite actualizar Joomla! utilizando un paquete de actualización del
repositorio de código de Joomla!. Es mejor y más seguro permitir que Joomla se
actualice automáticamente mediante este método.

## Cómo acceder

En el **Panel de inicio → Panel de notificaciones**, el icono de Joomla mostrará
uno de estos dos mensajes:
- **Joomla está actualizado**
- **X.Y.Z disponible - ¡Actualizar ahora!**

Seleccione el icono.

Además, **Sistema → Panel de actualización → Joomla** mostrará una marca de
verificación, lo que significa que está actualizado, o un número de versión, lo
que significa que hay una nueva versión disponible.

## Captura de pantalla

Si su sitio está actualizado, verá esta pantalla:

![Carga y actualización: actualizado](../../../en/images/joomla-update/joomla-update/01-upload-update-up-to-date.png)

Si hay una actualización disponible, verá esta pantalla:

![Carga y actualización: actualización disponible](../../../en/images/joomla-update/joomla-update/02-upload-update-available.png)

Si está actualizando una versión principal o secundaria, verá una pantalla de
comprobación previa a la actualización:

![Carga y actualización: comprobación previa a la actualización](../../../en/images/joomla-update/joomla-update/03-upload-update-pre-update-check.png)

Seleccione cada uno de los tres elementos del menú para comprobar si hay algo
que requiera atención.

## Iniciar actualización

Si no está utilizando la versión más reciente de Joomla, puede instalar la
última actualización desde esta página. Para ello, asegúrese de haber realizado
una copia de seguridad y marque la casilla **Soy consciente de que...** para
indicar que lo ha hecho. A continuación, seleccione el botón **Iniciar
actualización** y Joomla instalará la versión más reciente.

La pantalla de actualización muestra una barra de progreso mientras la
actualización está en curso.

### Cargar y actualizar

Puede utilizar este botón para actualizar Joomla si su servidor está detrás de
un cortafuegos o no puede ponerse en contacto con los servidores de
actualización por algún otro motivo. Primero, descargue el paquete de
actualización de Joomla en formato ZIP desde la página oficial de descargas de
Joomla.

Debe tener *upload_max_filesize* y *post_max_size* de PHP establecidos en 64 Mb
y el límite de memoria de PHP establecido en 256 Mb. De lo contrario, la
actualización puede fallar. ¡Otra buena razón para realizar esa copia de
seguridad!

![Cargar y actualizar: cargar e instalar](../../../en/images/joomla-update/joomla-update/04-upload-update-upload-install.png)

## Opciones de actualización

El botón de opciones de la barra de herramientas permite seleccionar el tipo de
actualización:

- **Predeterminada** Se utiliza para sitios configurados para permanecer en la versión instalada.
- **Joomla Next** Se utiliza para sitios que normalmente pasan a la siguiente
  versión principal tan pronto como se publica una versión estable.
- **URL personalizada** Para que los desarrolladores seleccionen una fuente de actualización.

*Traducido por openai.com*