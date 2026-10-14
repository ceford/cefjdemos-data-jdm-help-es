<!--
{
    "source": "https://docs.joomla.org/Help4.x:Joomla_Update:_Options",
    "title": "Actualizaci\u00f3n de Joomla: Opciones",
    "description": " ",
    "author": ""
}
-->

## Descripción

La página Actualización de Joomla: Opciones se utiliza para establecer parámetros que controlan el proceso de actualización del núcleo de Joomla.

### Elementos comunes

Algunos aspectos de esta página se tratan en artículos de ayuda independientes:

* [Barras de herramientas](jdocmanual?article=help/common-elements/toolbars)

## Cómo acceder

- Seleccione **Sistema → Panel de actualización → Joomla** en el menú de administración. Después...
  - Seleccione el botón **Opciones** en la barra de herramientas.

## Captura de pantalla

![Origen de actualización de las opciones de actualización de Joomla](../../../es/images/joomla-update/joomla-update-options/01-update-source.png)

## Campos del formulario

### Pestaña Origen de actualización

- **Canal de actualización**
  - **Predeterminado** Esta configuración hace que Joomla muestre un aviso cuando hay disponible una nueva versión menor o de parche para la versión principal actual. 
  - **Joomla Next** Esta configuración hace que Joomla muestre un aviso cuando hay disponible una nueva versión principal estable y todas las versiones menores y extensiones existentes están actualizadas.
  - **URL personalizada** Para desarrolladores de Joomla. Aparecerán más campos.
- **Estabilidad mínima** La estabilidad mínima de las actualizaciones de extensiones que desea ver. Desarrollo es el nivel menos estable; Estable es de calidad de producción. Si una extensión no especifica un nivel, se considera Estable.
  - **Desarrollo** Para sitios de desarrolladores de Joomla.
  - **Alfa** Para sitios de pruebas alfa.
  - **Beta** Para sitios de pruebas beta.
  - **Candidata a versión** Para sitios que prueban candidatas a versión.
  - **Estable** Para sitios de producción.
- **URL personalizada** Si se seleccionó una URL personalizada en el canal de actualización, aquí aparece un campo para introducir la URL.
- **Casilla de extensiones potencialmente incompatibles** Muestra la casilla en la comprobación previa a la actualización si alguna de las extensiones instaladas en su sitio es potencialmente incompatible con la versión de Joomla a la que está actualizando. 
  *Nota:* la casilla se muestra al actualizar a una nueva familia de versiones de Joomla (versión menor o principal).
- **Casilla de confirmación de copia de seguridad** Muestra la casilla para confirmar que ha realizado una copia de seguridad y que está preparado para actualizar en el último paso antes de que la actualización se aplique realmente. 

### Pestaña Actualizaciones automatizadas

*Las actualizaciones automatizadas están disponibles a partir de Joomla 5.4 para sitios accesibles públicamente en Internet. Si su sitio está detrás de un cortafuegos o no es accesible públicamente, como en un entorno de pruebas local, deberá actualizarlo manualmente.*

![Origen de actualización de las opciones de actualización de Joomla](../../../es/images/joomla-update/joomla-update-options/02-automated-updates.png)

- **Actualización automatizada** Cuando se establece en *Sí*, su sitio se actualizará automáticamente a la última versión menor o de parche (incluidos los parches de seguridad) en cuanto esté disponible. Las versiones principales no están incluidas.
- **Token de actualización** Este es un token que identifica este sitio. Lo crea el servidor remoto de actualización de Joomla y el usuario no puede cambiarlo.
- **Última comprobación** La fecha más reciente en la que su sitio se puso en contacto con el servidor de actualización.
- **Enviar correo electrónico a los grupos de usuarios** Todos los usuarios de los grupos seleccionados recibirán correos electrónicos sobre las actualizaciones automatizadas correctas o fallidas. Si no se encuentran usuarios, los correos electrónicos se envían a todos los superusuarios. Los destinatarios deben tener activada la opción Recibir correos electrónicos del sistema.

Utilice el botón *Alternar ayuda contextual* para obtener más detalles.

*Traducido por openai.com*