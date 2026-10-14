<!--
{
    "source": "https://docs.joomla.org/Help4.x:Editors",
    "title": "Editores: Introducci\u00f3n",
    "description": " ",
    "author": ""
}
-->

## TinyMCE

TinyMCE es el editor predeterminado para los usuarios del Frontend y del Backend. El editor
permite a los usuarios utilizar una interfaz familiar de procesamiento de textos al editar
contenido.

TinyMCE se puede configurar con 3 conjuntos diferentes de botones de la barra de herramientas. Esto
se establece en el plugin Editor - TinyMCE.

### Barras de herramientas

#### Preajuste simple

El conjunto de barra de herramientas 2 proporciona una fila de botones, como se muestra a continuación. El conjunto está
asignado de forma predeterminada al grupo de usuarios Público.

![Barra de herramientas 2 de TinyMCE](../../../es/images/editors/editors/01-set-2.png)

- Los botones permiten aplicar a un texto: negrita, subrayado o tachado.
- Deshacer y rehacer.
- Lista sin ordenar, lista ordenada.
- Pegar como texto: A menudo, al copiar y pegar texto de otras fuentes,
  como archivos PDF, documentos de texto o páginas web, el texto seleccionado
  contiene información de formato que no es necesaria ni deseada. Al utilizar
  «Pegar como texto» se elimina todo el formato del texto.

#### Preajuste medio

El conjunto de barra de herramientas 1 proporciona dos filas de botones, como se muestra a continuación. El conjunto
está asignado de forma predeterminada a los grupos de usuarios Gestor y Registrado.

![Barra de herramientas 1 de TinyMCE](../../../es/images/editors/editors/02-set-1.png)

Esta opción proporciona todos los mismos botones documentados anteriormente en la barra de herramientas
del conjunto 2. Además, están disponibles las siguientes opciones.

#### Medio: fila superior

- Contenido del CMS: la lista desplegable proporciona acceso para enlazar a un artículo,
  contacto, campo, medio, menú o módulo.

Artículo: el ejemplo muestra cómo crear fácilmente un enlace a cualquier artículo del
sitio actual.

![Ventana modal del selector de enlaces de TinyMCE](../../../es/images/editors/editors/03-link-button.png)

Para crear un enlace al artículo deseado:

- Coloque el cursor en el punto del artículo donde desea insertar el título del
  artículo enlazado.
- Haga clic en el botón Artículo para abrir la ventana.
- Haga clic en el título para seleccionar el artículo deseado en la ventana. Puede
  utilizar la búsqueda y los filtros para ayudar a encontrar el artículo deseado.
- Se insertará un enlace con el título del artículo en la ubicación actual del cursor.
- Si es necesario, puede editar el texto del enlace.

Del mismo modo, puede enlazar otros elementos como medios, módulos, etc.

Salto de página: este botón permite insertar un salto de página dentro de un
artículo. Un salto de página permite la navegación entre páginas cuando el artículo se
muestra en una presentación. Esto resulta útil para artículos largos. Al pulsar este
botón, se muestra una ventana como la siguiente:

![Formulario de salto de página de TinyMCE](../../../es/images/editors/editors/04-pagebreak-button.png)

- **Título de la página**. Introduzca el título que se mostrará para la nueva página (por
  ejemplo, «Página 2»).
- **Alias de la tabla de contenidos**. Campo opcional que se muestra en la tabla de
  contenidos de esta página. En un artículo de varias páginas, Joomla muestra una
  «tabla de contenidos» de la página que permite al usuario seleccionar cualquier
  página. Si este campo está vacío, se utilizará el título de la página. Si desea un
  título diferente en la tabla de contenidos, introdúzcalo aquí.
- **Insertar salto de página**. Haga clic en este botón para insertar el salto de página con
  los campos introducidos. El salto de página se mostrará como una línea discontinua gris
  que atraviesa el artículo. Tenga en cuenta que un salto de página no se puede editar. Si
  necesita cambiar un campo del salto de página, haga clic en el artículo justo
  después del salto de página, pulse Retroceso hasta que se elimine el salto de página
  y, a continuación, inserte un nuevo salto de página con la información deseada.
- La configuración se establece en el plugin Contenido - Salto de página.

Leer más: este botón inserta un salto de Leer más en el artículo. Esto
se muestra como una línea de puntos roja que atraviesa el artículo.

- Si un artículo tiene un salto de Leer más, inicialmente solo se mostrará el texto
  anterior al salto, denominado Texto de introducción, junto con un enlace Leer más. Si el usuario hace clic en este enlace,
  se mostrará el artículo completo o solo la parte posterior al enlace Leer más. Esto
  depende de la configuración de los parámetros del
  Texto
  de introducción del artículo.
- El salto de Leer más permite ahorrar espacio en las páginas mostrando únicamente
  el Texto de introducción.
- Si desea insertar saltos para un artículo mostrado en una presentación de artículo, utilice el botón
  Salto de página.

Los botones de la lista desplegable de contenido del CMS se pueden desactivar en
Plugins - editors-xtd.

- Los botones de la parte superior izquierda permiten aplicar al texto: cursiva. Junto a ellos
  hay botones para alinear a la izquierda, a la derecha, al centro y justificar.
- Formatos: seleccione formatos predefinidos para encabezados, elementos en línea, bloques y
  demás.
- Disminuir sangría (mover a la izquierda) y aumentar sangría (sangrar a la derecha).
- 3 puntos: mostrar la segunda fila de la barra de herramientas.

#### Medio: segunda fila

- Insertar/editar enlace: Para insertar o editar un enlace, seleccione el texto
  enlazado y pulse este botón. Se muestra un cuadro de diálogo emergente que
  permite introducir los detalles del enlace.
- Eliminar enlace: Para eliminar un enlace, resalte el texto enlazado y pulse
  este botón.
- Ancla: Un ancla es un marcador dentro de un artículo que permite enlazar
  directamente con ese punto del artículo.
- Código fuente: Se muestra una ventana emergente con el código fuente HTML,
  lo que permite editarlo.
- Insertar una línea horizontal: Para insertar una línea horizontal, mueva el
  cursor a la ubicación deseada dentro del artículo y haga clic en este botón.
- Tabla: Insertar tabla nueva, Propiedades de fila de tabla, Propiedades de
  celda de tabla, Insertar fila antes, Insertar fila después, Eliminar fila,
  Insertar columna antes, Insertar columna después, Eliminar columna, Dividir
  celdas combinadas de tabla, Combinar celdas de tabla.
- Subíndice, superíndice, carácter especial.
- Vista previa del texto en una ventana emergente.

#### Preajuste avanzado

El conjunto de herramientas 0 proporciona las opciones de edición más
extensas, como se muestra a continuación. El conjunto está asignado de forma
predeterminada al grupo de usuarios Administrador, Editor y Superusuarios.

![Conjunto de datos 0 de TinyMCE](../../../es/images/editors/editors/05-set-0.png)

Esta opción proporciona todos los mismos botones que se documentan en la barra
de herramientas del conjunto 1 anterior. Además, están disponibles las
siguientes opciones.

#### Avanzado: fila superior

- Bloques: párrafo, encabezados, preformateado.
- Fuentes: seleccione la fuente deseada.
- Tamaño de fuente: seleccione el tamaño de fuente deseado.
- Buscar y reemplazar.
- Insertar/editar imagen: Para insertar una imagen, coloque el cursor en la
  ubicación deseada y pulse este botón. Se mostrará un cuadro de diálogo
  emergente que permite introducir el origen, el ancho o la altura, además de
  otra información sobre la imagen.

#### Avanzado: segunda fila

- Seleccionar el color del texto o el color de fondo.
- Pantalla completa.
- Emoticonos.
- Insertar contenido multimedia: Para insertar contenido multimedia, coloque el
  cursor en la ubicación deseada y pulse este botón. Se mostrará un cuadro de
  diálogo emergente que permite introducir el tipo, el archivo o la URL, además
  de otra información sobre el contenido multimedia.
- Dirección de izquierda a derecha o dirección de derecha a izquierda: estos
  botones permiten introducir o cambiar la dirección del texto, por ejemplo,
  para idiomas que se leen de derecha a izquierda.
- Cortar, copiar, pegar.
- Mostrar caracteres invisibles (como los finales de párrafo).
- Mostrar bloques.
- Espacio de no separación.
- Cita en bloque.
- Insertar plantilla.

#### Avanzado: tercera fila

- Imprimir el texto del artículo.
- Insertar/editar ejemplo de código.
- Insertar fecha/hora.
- Borrar formato.

### Accesibilidad

TinyMCE es compatible con lectores de pantalla como
<a href="https://www.freedomscientific.com/products/software/jaws/"
rel="nofollow noreferrer noopener">JAWS</a> y
<a href="https://www.nvaccess.org/"
rel="nofollow noreferrer noopener">NVDA</a>. Puede utilizarlo
eficazmente incluso si no usa el ratón.

#### Atajos de teclado

| Tarea                                    | PC                     | macOS                  |
|------------------------------------------|------------------------|------------------------|
| Enfocar/saltar a la barra de menús      | Alt+F9                 | ⌥+F9                 |
| Enfocar/saltar a la barra de herramientas | Alt+F10                | ⌥+F10                |
| Enfocar/saltar a la ruta de elementos    | Alt+F11                | ⌥+F11                |
| Cerrar menú/submenú/diálogo              | Esc                    | esc                    |
| Volver al área de contenido del editor   | Esc                    | esc                    |
| Navegar a la izquierda/derecha por el menú o la barra de herramientas | Tab y las teclas de dirección | Tab y las teclas de dirección |

Consulte la siguiente información para obtener más detalles:

- <a href="https://www.tiny.cloud/docs/advanced/accessibility/"
  rel="nofollow noreferrer noopener">TinyMCE - Accesibilidad</a>
- Una lista de los
  <a href="https://www.tiny.cloud/docs/advanced/keyboard-shortcuts/"
  rel="nofollow noreferrer noopener">atajos de teclado</a> disponibles (pc, mac)
  dentro del cuerpo del editor.

## CodeMirror

El «Editor - CodeMirror» está diseñado para facilitar la introducción de código
HTML en un artículo o una descripción. CodeMirror admite el resaltado de sintaxis
y la finalización automática, como se muestra en esta captura de pantalla.

![formulario de edición de codemirror](../../../es/images/editors/editors/06-codemirror.png)

- Los botones que se muestran debajo de la ventana de edición permiten acceder
  a enlaces de cualquier elemento del sitio.
- CodeMirror ofrece algunas de las mismas ventajas que «Editor -
  Ninguno», pero facilita un poco el trabajo con código HTML sin procesar.
- La configuración se establece en el complemento Editor -
  CodeMirror
  .

## Ninguno

Si se selecciona «Editor - Ninguno» para un usuario, se muestra un editor de texto simple. Esto permite introducir HTML sin formato. Puede utilizar el botón «Vista previa» de la barra de herramientas para previsualizar cómo se mostrará el HTML.

Tenga en cuenta que la opción «Ninguno» puede ser útil si está introduciendo HTML «prediseñado» o personalizado, por ejemplo, para crear un enlace de PayPal. TinyMCE vuelve a dar formato automáticamente a parte del HTML y elimina algunos elementos cuando se guarda un archivo. Esto puede provocar que el HTML complejo no funcione correctamente.

Si esto ocurre, puede cambiar temporalmente el editor a «Ninguno» y crear el contenido deseado. Tenga en cuenta que, si desea editar este contenido en el futuro, debe asegurarse de cambiar el editor a «Ninguno». De lo contrario, si abre y guarda el contenido con TinyMCE, puede perder su HTML personalizado.

El complemento «Editor - Ninguno» no tiene configuración.

*Traducido por openai.com*