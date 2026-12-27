<!--
{
  "source": "https://guide.joomla.org/help-pages-references/workflows/workflow-editor",
  "title": "Editor de flujos de trabajo",
  "description": "",
  "author": ""
}
-->

## Descripción

El editor de flujos de trabajo muestra un flujo de trabajo como un diagrama. Las etapas son cuadros y las transiciones son las líneas entre ellos. Puedes añadir, editar, mover y eliminar etapas y transiciones en el diagrama, en lugar de en las listas separadas.

### Tutoriales

* [Flujo de Publicación](jdocmanual?article=user/workflows/workflow).
* [Escenarios de Flujo de Trabajo](jdocmanual?article=user/workflows/workflow-scenarios).

### Páginas de ayuda relacionadas

* [Flujos de trabajo](jdocmanual?article=help/workflows/workflows).
* [Etapas](jdocmanual?article=help/workflows/stages-basic-workflow).
* [Transiciones](jdocmanual?article=help/workflows/transitions-basic-workflow).

## Cómo Acceder

- Habilita los Flujos de trabajo en **Contenido → Artículos → Opciones → Pestaña de Integración** desde el menú del Administrador. Luego...
- Selecciona **Contenido → Flujos de trabajo** en el menú del Administrador.
- Selecciona el botón en la columna **Gráfico** del flujo de trabajo.

## Captura de pantalla

![editor de flujos de trabajo con tres etapas y tres transiciones](../../../es/images/workflows/workflow-editor/01-workflow-editor.png)

## El diagrama

Encima del diagrama ves el nombre del flujo de trabajo, si está habilitado y el número de etapas y transiciones.

- **Etapa** Un cuadro con el nombre de la etapa y su estado: Habilitado o Deshabilitado. La etapa para los elementos nuevos está marcada con Predeterminado.
- **Transición** Una línea con una flecha desde la etapa actual hasta la etapa de destino. El nombre de la transición está en la línea. Una transición deshabilitada tiene una línea discontinua.
- **Desde cualquiera** Este cuadro morado no es una etapa. Las líneas que salen de él son transiciones que se pueden usar en todas las etapas.

## Añadir una etapa

1. Selecciona **Añadir etapa**.
2. Rellena el formulario y selecciona **Guardar y cerrar**.
3. Arrastra la nueva etapa al lugar adecuado.

## Añadir una transición

Puedes hacerlo de dos maneras:

- Señala una etapa habilitada. En su borde aparecen puntos verdes. Arrastra desde un punto hasta otra etapa habilitada. El formulario se abre con ambas etapas ya rellenadas.
- Selecciona **Añadir transición** y elige la **Etapa actual** y la **Etapa de destino** en el formulario. Elige **Todas** como etapa actual para una transición desde cualquier etapa.

Rellena el resto del formulario y selecciona **Guardar y cerrar**. En el formulario también estableces qué hace la transición y quién puede usarla.

## Editar o eliminar una etapa o transición

Señala la etapa o el nombre de la transición y selecciona el botón con los tres puntos. Después elige editar o eliminar.

![menú de una etapa con las opciones Editar etapa y Eliminar etapa](../../../es/images/workflows/workflow-editor/02-workflow-editor-menu.png)

- La etapa predeterminada no se puede eliminar. Establece primero otra etapa como predeterminada.
- Una etapa con transiciones no se puede eliminar. Elimina primero sus transiciones.
- Las etapas y transiciones eliminadas van a la papelera y ya no se muestran en el diagrama. Para restaurarlas o eliminarlas definitivamente, abre la lista de etapas o transiciones, selecciona **Opciones de filtro** y elige el estado **Movido a la papelera**.

## Organizar el diagrama

- **Mover una etapa** Arrastra la etapa. La nueva posición se guarda automáticamente después de unos segundos. Espera el mensaje **Se guardaron todos los cambios.** arriba a la derecha antes de cerrar el editor.
- **Mover la vista** Arrastra el fondo, o arrastra en la pequeña vista general de abajo a la izquierda.
- **Zoom** Usa los botones de más y menos de abajo a la derecha. El botón que hay debajo, **Ajustar vista**, muestra todo el diagrama.
- **Vista general** Selecciona el botón de la vista general para ocultarla o mostrarla.

Las posiciones solo cambian el aspecto del diagrama, no el funcionamiento del flujo de trabajo.

## Ver el diagrama en un artículo

Los autores y editores también pueden ver el diagrama, sin poder cambiar el flujo de trabajo. Abre un artículo en la administración o en el sitio y selecciona **Vista de gráfico** junto a **Etapa del flujo de trabajo**. El diagrama muestra adónde puede ir el artículo a continuación.

## Barra de herramientas

- **Cerrar** Vuelve a la lista de flujos de trabajo.
- **Ayuda** Abre esta página de ayuda.
- **Atajos** Muestra los atajos de teclado.

## Atajos de teclado

| Tecla | Acción |
| --- | --- |
| Alt + N | Añadir una etapa |
| Alt + M | Añadir una transición |
| Tab | Ir al grupo siguiente: botones, etapas, transiciones |
| Teclas de flecha | Ir al elemento siguiente o anterior del grupo |
| Intro o Espacio | Seleccionar la etapa o transición y abrir su menú |
| E | Editar la etapa o transición seleccionada |
| Supr o Retroceso | Eliminar la etapa o transición seleccionada |
| Mayús + teclas de flecha | Mover la etapa seleccionada. Si no hay nada seleccionado: mover la vista |
| Escape | Quitar la selección |
| `+` o `=` | Acercar |
| `-` o `_` | Alejar |
| F | Ajustar todo el diagrama a la vista |

## Consejos

- Lo que puedes hacer depende de tus permisos. Si no puedes crear elementos en el flujo de trabajo, los botones **Añadir etapa** y **Añadir transición** no se muestran.
- El editor está disponible a partir de Joomla 6.1.
