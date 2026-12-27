<!--
{
  "source": "https://docs.joomla.org/Help4.x:Extensions:_Update",
  "title": "Extensions: Mise à jour",
  "description": "", 
  "author": ""
}
-->

## Descripción

Esta página te permite actualizar las extensiones instaladas que proporcionan un servidor de actualizaciones. La actualización en vivo de la extensión ocurre sin la necesidad de cargar e instalar manualmente los archivos actualizados de la extensión. Estos se obtienen del servidor de actualizaciones remoto utilizando métodos estándar de conexión HTTP.

### Elementos Comunes

Algunos elementos de esta página se tratan en artículos de ayuda separados:

* [Barras de Herramientas](jdocmanual?article=help/common-elements/toolbars).
* [Filtros de Lista](jdocmanual?article=help/common-elements/list-filters).
* [Encabezados de Columnas de Lista](jdocmanual?article=help/common-elements/list-column-headers).
* [Ordenación de Elementos de Lista](jdocmanual?article=help/common-elements/list-ordering).
* [Paginación de Lista](jdocmanual?article=help/common-elements/list-pagination).

## Cómo Acceder

- Seleccione **Sistema → Panel de Actualización → Extensiones** desde el
  menú del Administrador. Luego, para realizar una actualización...
  - Seleccione la casilla de verificación de uno o más elementos para actualizar.
  - Seleccione el botón **Actualizar** en la Barra de Herramientas.

## Captura de pantalla

![Lista de actualización de extensiones](../../../es/images/extensions/extensions-update/01-update-list.png)

## Actualizaciones de seguridad

A partir de Joomla 5.4.9 y 6.2, una etiqueta debajo del nombre muestra que una actualización corrige un problema de seguridad y la gravedad de ese problema:

- **Critical** (crítico) o **High** (alto): una etiqueta roja. Instala la actualización lo antes posible.
- **Medium** (medio) o **Bajo**: una etiqueta naranja.

La etiqueta muestra el problema más grave corregido desde la versión que tienes instalada. Puede ser un problema corregido en una versión anterior a la que está disponible ahora.

El desarrollador de la extensión proporciona esta información. Una actualización sin etiqueta también puede corregir un problema de seguridad.

## Consejos

- Solo las extensiones que soportan el sistema de actualización de Joomla! serán listadas en esta pantalla. Si usas extensiones que no soportan el sistema de actualización o no estás seguro, consulta el sitio web del desarrollador de la extensión.
- Es importante mantener tus extensiones actualizadas. No hacerlo puede exponer una vulnerabilidad en tu instalación de Joomla! que puede ser explotada por hackers.
- Se recomienda hacer una copia de seguridad de los archivos de instalación de Joomla! y de la base de datos antes de intentar actualizar las extensiones o la propia instalación de Joomla!. Esto asegurará que puedas restaurar tu instalación de Joomla! a su estado previo si la actualización falla o causa resultados inesperados.

*Traducido por openai.com*

