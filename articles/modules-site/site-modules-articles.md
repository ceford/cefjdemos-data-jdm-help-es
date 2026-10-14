<!--
{
    "source": "https://docs.joomla.org/Help5.x:Site_Modules:_Articles",
    "title": "M\u00f3dulos: Art\u00edculos",
    "description": " ",
    "author": ""
}
-->

## Descripción

El módulo **Artículos** muestra una lista de artículos. Está diseñado para reemplazar
otros cinco módulos de artículos:

* [Módulos: Artículos - Archivados](jdocmanual?article=help/modules-site/site-modules-articles-archived).
* [Módulos: Artículos - Categoría](jdocmanual?article=help/modules-site/site-modules-articles-category).
* [Módulos: Artículos - Últimos](jdocmanual?article=help/modules-site/site-modules-articles-latest).
* [Módulos: Artículos - Más leídos](jdocmanual?article=help/modules-site/site-modules-articles-most-read).
* [Módulos: Artículos - Noticias](jdocmanual?article=help/modules-site/site-modules-articles-newsflash).

Las opciones del módulo **Artículos** se configuran principalmente mediante cuatro pestañas:

- La *pestaña Opciones de filtrado* se utiliza para especificar qué artículos se muestran.
- La *pestaña Opciones de visualización* especifica cómo se muestran los artículos en el módulo y qué detalles se incluyen.
- La *pestaña Opciones de ordenación* se utiliza para configurar la precedencia de los artículos.
- La *pestaña Opciones de agrupación* se utiliza para configurar la precedencia de los artículos.

**Importante:** El módulo solo aparece cuando hay uno o más artículos coincidentes para mostrar. Si está vacío, el módulo no aparecerá.

### Elementos comunes

Algunos elementos de esta página se explican en artículos de ayuda independientes:

* [Barras de herramientas](jdocmanual?article=help/common-elements/toolbars).
* [La pestaña Módulos: Módulos](jdocmanual?article=help/modules/modules-module-tab).
* [La pestaña Módulos: Asignación de menús](jdocmanual?article=help/modules/modules-menu-assignment-tab).
* [La pestaña Módulos: Avanzado](jdocmanual?article=help/modules/modules-advanced-tab).
* [La pestaña Permisos](jdocmanual?article=help/common-elements/edit-permissions).

## Cómo acceder

- Seleccione **Contenido → Módulos del sitio** o **Sistema → Panel de gestión → Módulos del sitio**
  en el menú de administración, o **Panel del sitio → Módulos** desde el panel de inicio.
  Después...
  - Para crear un módulo nuevo: seleccione el botón **Nuevo** de la barra de herramientas en la
    lista de *Módulos*. Después...
     - Seleccione el módulo **Artículos**.
  - Para editar un módulo existente: busque el módulo en la lista de módulos instalados
    y seleccione el enlace del título en la columna **Título**.

## Captura de pantalla

![Formulario del módulo Artículos, pestaña del módulo](../../../es/images/modules-site/site-modules-articles/01-module-tab.png)

## Campos del formulario

### Pestaña Módulo

#### Panel izquierdo

- **Modo**
  - El *Modo normal* configura el módulo para mostrar una lista estática de artículos.
  - El *Modo dinámico* configura el módulo para detectar si está utilizando una vista de categoría y mostrar la lista de artículos de esa categoría en consecuencia. Cuando se selecciona el modo dinámico, es mejor dejar el módulo configurado para que se muestre en todas las páginas, ya que decidirá dinámicamente si debe mostrar algo.
- **Artículos que se mostrarán** El número máximo de artículos que se mostrarán.
- **Tipo de filtrado de categorías** Especifica cómo se filtran los artículos según las categorías proporcionadas en el campo *Categoría*.
  - *Inclusivo* Solo se muestran los artículos de las categorías especificadas.
  - *Exclusivo* Se excluyen los artículos de las categorías especificadas.
- **Categoría** Muestra o excluye los artículos de las categorías seleccionadas. Esto funciona además de otros parámetros de filtrado.
- **Artículos de categorías secundarias** Solo es visible cuando el parámetro *Excluir o incluir artículos* está establecido en *Incluir*. Incluye o excluye los artículos de categorías que son subcategorías de las categorías proporcionadas en el campo *Categoría*.
- **Profundidad de categoría** Solo es visible cuando el parámetro *Artículos de categorías secundarias* está establecido en *Incluir*. Especifica cuántos niveles de subcategorías se utilizan.
- **Excluir o incluir artículos** Incluye o excluye artículos específicos.
- **Artículos que se incluirán** Solo es visible cuando el parámetro *Excluir o incluir artículos* está establecido en *Incluir*. Si está vacío, se incluyen todos los artículos; de lo contrario, solo se incluyen los artículos seleccionados.
- **Excluir el artículo actual** Solo es visible cuando el parámetro *Excluir o incluir artículos* está establecido en *Excluir*. Excluye o incluye el artículo actual.
- **Artículos que se excluirán** Solo es visible cuando el parámetro *Excluir o incluir artículos* está establecido en *Excluir*. Especifica los artículos que se excluirán de la lista.

### Pestaña Opciones de visualización

![Pestaña del módulo de formulario del módulo de artículos](../../../es/images/modules-site/site-modules-articles/02-display-options-tab.png)

- **Solo título (listas)** (*Sí/No*). Si se establece en *Sí*, la lista de artículos consta únicamente de los títulos de los artículos, enlazados al artículo. Todas las demás opciones se ocultan.
- **Diseño**
  - *Vertical* Los artículos aparecen en una sola columna vertical.
  - *Horizontal* Los artículos aparecen en un máximo de 1 a 4 columnas verticales, según el ancho del módulo; el ancho del módulo está determinado por la posición del módulo, el diseño de la página, la plantilla, el ancho de la pantalla, el ancho de visualización del navegador y otros factores.
- **Número máximo de columnas** Esta opción aparece solo cuando el diseño está establecido en Horizontal. Especifica el número máximo de columnas en un diseño horizontal (*2–4*).
- **Título del artículo** Muestra u oculta el título del artículo.
- **Nivel del encabezado** Esta opción aparece solo cuando *Título del artículo* está establecido en *Mostrar*. Especifica el nivel del encabezado HTML del título del artículo (*h1–h5, ninguno*).
- **Enlace del título** Esta opción aparece solo cuando *Título del artículo* está establecido en *Mostrar*.
  - *Sí* El título es un hipervínculo al artículo.
  - *No* El título no es un hipervínculo al artículo.
- **Autor** Muestra u oculta el autor del artículo.
- **Categoría** Muestra u oculta la categoría del artículo.
- **Enlace de categoría** Solo aparece si se muestra *Categoría*.
  - *Mostrar* Enlaza el título de la categoría con su página de categoría.
  - *Ocultar* Muestra el título de la categoría, pero no lo enlaza.
- **Fecha** Muestra u oculta la fecha del artículo.
- **Campo de fecha** Esta opción aparece solo cuando *Fecha* está establecida en *Mostrar*. Especifica qué fecha del artículo aparecerá: *Fecha de creación/Fecha de modificación/Fecha de inicio de publicación*.
- **Formato de fecha** Esta opción aparece solo cuando *Fecha* está establecida en *Mostrar*. Especifica el formato de fecha, por ejemplo, Y-m-d H-i-s. Consulte el [manual de PHP](https://www.php.net/manual/en/datetime.format.php) para obtener información sobre el formato.
- **Visitas** Muestra u oculta el número de veces que se ha visto el artículo.
- **Diseño de la información del artículo** Solo aparece si se muestra uno de los campos de metadatos anteriores (*Autor, Categoría, Fecha o Visitas*). Especifica cómo se muestran los metadatos del artículo:
  - *Varias líneas* Cada parámetro se muestra en su propia línea.
  - *Una sola línea* Los parámetros aparecen uno junto a otro en una sola línea, que puede ajustarse según su tamaño y el ancho del módulo.
- **Etiquetas** Muestra u oculta las etiquetas de un artículo.
- **Activar eventos de complementos** Establezca esta opción en *Sí* para activar eventos adicionales de complementos que muestren contenido adicional, como campos personalizados o información de votación.
- **Texto introductorio** Muestra u oculta el texto introductorio del artículo. La cantidad de texto mostrada se controla mediante el parámetro *Límite del texto introductorio (caracteres)*.
- **Límite del texto introductorio (caracteres)** Esta opción aparece solo cuando *Texto introductorio* está establecido en *Mostrar*. Especifica el número de caracteres introductorios que se muestran. Si se establece en 0, se muestra el texto del artículo completo.
- **Mostrar imágenes del artículo** Esta opción aparece solo cuando *Texto introductorio* está establecido en *Mostrar* y *Límite del texto introductorio (caracteres)* está establecido en cero (lo que muestra el texto completo del artículo). Si se establece en *Mostrar*, las imágenes del artículo se muestran junto con el texto.
- **Mostrar imagen introductoria/completa** Muestra la imagen introductoria del artículo, la imagen completa o ninguna imagen encima del título y los detalles del artículo.
- **Enlace «Leer más»** Muestra u oculta un enlace «Leer más» debajo de los detalles del artículo.
- **Leer más con título** Esta opción aparece solo cuando la opción *Leer más* está establecida en *Mostrar*. Añade el título al enlace *Leer más*.
- **Límite de «Leer más» (caracteres)** Esta opción aparece solo cuando la opción *Leer más con título* está establecida en *Mostrar*. Especifica el número máximo de caracteres del título que aparecerán en el enlace *Leer más*.

### Pestaña de opciones de filtrado

![Pestaña del formulario del módulo de artículos](../../../es/images/modules-site/site-modules-articles/03-filtering-options-tab.png)

- **Artículos destacados**
  - *Mostrar* Permite que los artículos destacados aparezcan en la lista.
  - *Ocultar* Excluye los artículos destacados de la lista.
  - *Solo* Muestra únicamente los artículos destacados en la lista.
- **Artículos archivados** Especifica cómo aparecen los artículos archivados en la lista.
  - *Ninguno* Excluye los artículos archivados de la lista.
  - *Solo* Muestra únicamente los artículos archivados en la lista.
- **Etiquetas** Si se especifica, restringe la lista únicamente a los artículos que tienen una o más de las etiquetas especificadas.
- **Tipo de filtrado por autor** Filtra la lista por autor.
  - *Inclusivo* Restringe la lista únicamente a los artículos de los autores especificados.
  - *Exclusivo* Excluye los artículos del autor especificado.
  - *Solo del usuario actual* Muestra únicamente los artículos escritos por el usuario actual.
- **Autores** Lista de autores que se incluirán o excluirán. 
- **Tipo de filtrado por alias de autor** Filtra la lista por alias de autor.
  - *Inclusivo* Restringe la lista únicamente a los artículos de los alias de autor especificados.
  - *Exclusivo* Excluye los artículos de los alias de autor especificados.
- **Alias de autor** Lista de alias de autor que se incluirán o excluirán. 
- **Filtrado por fecha** Especifica cómo se filtran los artículos por fecha.
  - *Desactivado* No se aplica ningún filtrado por fecha.
  - *Intervalo de fechas* Restringe la lista a los artículos cuyas fechas se encuentran dentro del intervalo de fechas especificado. 
  - *Fecha relativa* Restringe la lista a los artículos que se encuentran dentro de un número especificado de días de la fecha actual.
- **Campo del intervalo de fechas** Esta opción aparece únicamente cuando *Filtrado por fecha* está establecido en *Intervalo de fechas* o *Fecha relativa*. Especifica qué fecha del artículo se utilizará al filtrar por fecha (*Fecha de creación/Fecha de modificación/Fecha de inicio de publicación*).
- **Inicio del intervalo de fechas** Esta opción aparece únicamente cuando *Filtrado por fecha* está establecido en *Intervalo de fechas*. Especifica la fecha y hora de inicio del filtro de intervalo de fechas.
- **Hasta la fecha** Esta opción aparece únicamente cuando *Filtrado por fecha* está establecido en *Intervalo de fechas*. Especifica la fecha y hora de finalización del filtro de intervalo de fechas.
- **Fecha relativa** Esta opción aparece únicamente cuando *Filtrado por fecha* está establecido en *Fecha relativa*. Especifica el número de días relativos a la fecha actual que se incluirán en la lista de artículos.

### Pestaña de opciones de ordenación

![Pestaña del formulario del módulo de artículos](../../../es/images/modules-site/site-modules-articles/04-ordering-options-tab.png)

- **Campo del artículo por el que ordenar**
  - *Orden del artículo* El orden en el que los artículos se organizan manualmente en la pantalla del administrador *Contenido > Artículos*.
  - *Orden de los artículos destacados* El orden en el que los artículos destacados se organizan en la pantalla del administrador *Contenido > Artículos destacados*.
  - *Visitas* Ordenados por el número de visualizaciones de la página (visitas).
  - *Título* Ordenados por el título del artículo.
  - *ID* Ordenados por el número de ID del artículo.
  - *Alias* El alias de navegación del artículo.
  - *Fecha de creación/Fecha de modificación/Fecha de inicio de publicación/Fecha de finalización de publicación* Ordenados por la fecha del artículo.
  - *Aleatorio* Orden aleatorio cada vez que se accede a la página o se actualiza. Se ignora la *Dirección de ordenación*.

### Pestaña de opciones de agrupación

![Pestaña del formulario del módulo de artículos](../../../es/images/modules-site/site-modules-articles/05-grouping-options-tab.png)

Los campos *Campo de agrupación por fecha* y *Formato de visualización de mes y año* solo están visibles cuando se selecciona una agrupación relacionada con fechas.

- **Agrupación de artículos**
  - *Ninguna* Sin agrupación.
  - *Año* Muestra el año como encabezado.
  - *Mes y año* Muestra el mes y el año como encabezado.
  - *Autor* Muestra el *Alias de autor* o el *Autor* como encabezado. 
  - *Categoría* Las categorías aparecen como encabezados.
  - *Etiquetas* Las etiquetas aparecen como encabezados. Los artículos con varias etiquetas aparecen bajo varios encabezados.
- **Campo de agrupación por fecha** Se muestra únicamente cuando se selecciona *Año* o *Mes y año*. La fecha del artículo por la que se agrupará (*Fecha de creación/Fecha de modificación/Fecha de inicio de publicación*).
- **Formato de visualización de mes y año** Se muestra únicamente cuando se selecciona *Año* o *Mes y año*. Especifica cómo mostrar el encabezado de mes y año. Consulte el [manual de PHP](https://www.php.net/manual/en/datetime.format.php) para obtener información sobre el formato.
- **Dirección de agrupación** Especifica cómo ordenar los encabezados de los grupos (*Ascendente/Descendente*).

## Captura de pantalla del frontend

*Las imágenes de ejemplo del sitio frontend se obtuvieron con la plantilla Cassiopeia.*

Módulo de artículos en la barra lateral derecha que muestra solo los títulos.

![Captura de pantalla del sitio del módulo con solo los títulos de los artículos](../../../en/images/modules-site/site-modules-articles/06-site-titles.png)

Módulo de artículos en la barra lateral derecha que muestra el título, el autor y la fecha.

![Captura de pantalla del sitio del módulo con los títulos, el autor y la fecha de los artículos](../../../en/images/modules-site/site-modules-articles/07-title-author-date.png)

Módulo de artículos en la ubicación superior principal que muestra el texto introductorio y la imagen, y un botón *Leer más*.

![Captura de pantalla del sitio del módulo en la ubicación superior y de Leer más](../../../en/images/modules-site/site-modules-articles/08-top-text-image-readmore.png)

Módulo de artículos en la ubicación superior principal configurado para un diseño horizontal con texto introductorio e imagen, y un botón *Leer más*.

![Captura de pantalla del sitio del módulo con el texto introductorio, la imagen y Leer más del artículo](../../../en/images/modules-site/site-modules-articles/09-text-image-readmore.png)

## Ejemplos de configuración

El módulo de artículos muestra una lista de artículos en diversos formatos y diseños. Se diseñó con el objetivo de crear un único módulo altamente configurable capaz de reemplazar la funcionalidad limitada de cinco módulos de artículos independientes. Esta sección ofrece ejemplos sencillos de cómo configurar el módulo para cada una de estas funciones.

## Artículos - Archivados

El módulo *Artículos - Archivados* muestra una lista de encabezados de mes/año correspondientes a los meses que contienen artículos archivados. El encabezado es un enlace a la vista de artículos archivados, donde se muestran los artículos individuales. El módulo *Artículos* se puede configurar para obtener un resultado similar.

**Opciones de configuración**

| Pestaña               | Parámetro          | Configuración |
|-------------------|--------------------|---------|
| Opciones de visualización   | Solo título (listas) | Sí     |
| Opciones de filtrado | Artículos archivados  | Solo    |
| Opciones de agrupación  | Agrupación de artículos   | Mes y año |
| Opciones de agrupación  | Formato de visualización de mes y año | F, Y |

![Comparación de los artículos archivados usando cada método](../../../en/images/modules-site/site-modules-articles/10-config-archived.png)

<big>*Notas*</big>

El módulo *Artículos - Archivados* muestra un único enlace a una página de artículos archivados que muestra la lista de artículos archivados junto con la posibilidad de ajustar la fecha del archivo. El módulo *Artículos* muestra directamente la lista de artículos; la agrupación por mes y año es opcional. La lista se puede filtrar con precisión mediante los numerosos controles disponibles, y existe una amplia variedad de opciones de visualización para mostrar detalles adicionales de los artículos. 

## Artículos - Categoría

El módulo *Artículos - Categoría* muestra una lista de enlaces a los artículos de una categoría especificada.

**Opciones de configuración**

| Pestaña             | Parámetro          | Configuración |
|-----------------|--------------------|----|
| Módulo          | Categoría           | [especifique la categoría y las subcategorías deseadas]|
| Opciones de visualización | Solo título (listas) | Sí |

![Comparación de los artículos por categoría usando cada método](../../../en/images/modules-site/site-modules-articles/11-config-category.png)

## Artículos - Últimos

El módulo *Artículos - Últimos* muestra una lista de enlaces a los artículos más recientes.

**Opciones de configuración**

| Pestaña              | Parámetro          | Configuración |
|------------------|--------------------|----|
| Opciones de visualización  | Solo título (listas) | Sí |
| Opciones de ordenación | Campo del artículo por el que ordenar | Fecha de inicio de publicación|
| Opciones de ordenación | Dirección de ordenación | Descendente |

![Comparación de los artículos más recientes usando cada método](../../../en/images/modules-site/site-modules-articles/12-config-latest.png)

<big>*Notas*</big>

El módulo *Artículos* no ofrece el orden *Modificado* disponible en el módulo *Artículos - Últimos*, pero sí dispone de varias opciones de ordenación que no se encuentran en el módulo *Artículos - Últimos*. 

## Artículos - Más leídos

El módulo *Artículos - Más leídos* muestra una lista de enlaces a los artículos con más visitas.

**Opciones de configuración**

| Pestaña              | Parámetro          | Configuración |
|------------------|--------------------|----|
| Opciones de visualización  | Solo título (listas) | Sí |
| Opciones de ordenación | Campo del artículo por el que ordenar | Visitas |
| Opciones de ordenación | Dirección de ordenación | Descendente |

![Comparación de los artículos más leídos usando cada método](../../../en/images/modules-site/site-modules-articles/13-config-most-read.png)

## Artículos - Noticias rápidas

El módulo *Artículos - Noticias rápidas* muestra el texto de uno o más artículos. De forma predeterminada, solo se muestra el texto del artículo; sin embargo, se puede configurar para mostrar el título, las imágenes, los enlaces de lectura y mucho más. Aquí se ha configurado para mostrar el título título y el texto de varios artículos. En este ejemplo, el módulo *Artículos* está configurado para replicar este comportamiento básico.

**Ajustes de configuración**

| Pestaña              | Parámetro          | Configuración |
|------------------|--------------------|----|
| Opciones de ordenación | Campo del artículo por el que ordenar | Fecha de inicio de publicación |
| Opciones de ordenación | Dirección de ordenación | Descendente |
| Opciones de visualización  | Solo título (listas) | No |
| Opciones de visualización  | Enlace del título         | No |
| Opciones de visualización  | Texto introductorio          | Mostrar |
| Opciones de visualización  | Límite del texto introductorio (caracteres) | 0 (para texto ilimitado) |

![Comparación de las noticias rápidas de artículos mediante cada método](../../../en/images/modules-site/site-modules-articles/14-config-news-flash.png)

*Traducido por openai.com*