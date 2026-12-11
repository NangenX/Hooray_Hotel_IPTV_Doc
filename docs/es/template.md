# Configuración de plantillas

> Introducción

![Menú de plantillas](_images/template/template_1.png ':size=80%')

<!-- 📷 Captura pendiente: menú/lista de plantillas -->

En `Plantillas`, los administradores pueden crear y gestionar plantillas de interfaz de TV. Las plantillas definen la disposición y el estilo de la página de inicio y los menús del terminal, lo que permite al hotel personalizar la interfaz de TV sin modificar el APK. Una plantilla se edita con un editor visual y el contenido editado se entrega a los dispositivos terminales.

## Lista de plantillas

> Introducción

![Lista de plantillas](_images/template/template_2.png ':size=50%')

<!-- 📷 Captura pendiente: página Lista de plantillas -->

### Activar / desactivar una plantilla

Solo una plantilla está activa a la vez. La plantilla activa es la que se entrega a los terminales; las demás permanecen en la lista pero no se usan.

- `Apply`: en el menú `...` de la plantilla, pulse `Apply` para activarla. La plantilla que estaba activa se desactiva automáticamente.
- `Disable`: solo aparece en la plantilla activa. La desactiva sin eliminarla; si no hay ninguna plantilla activa, los terminales usan su interfaz integrada.

La plantilla activa se marca con la etiqueta `Applying...` bajo su nombre.

En `Lista de plantillas`, los administradores pueden ver, crear, editar y eliminar plantillas.

Pulse el botón `Añadir` para crear una nueva plantilla.

<!-- 📷 Captura pendiente: añadir/editar plantilla -->

1. <font color="red">**ID**</font>: El `ID` lo genera automáticamente el sistema. No es necesario rellenarlo.

2. <font color="red">**Nombre**</font>: En `Nombre`, introduzca el nombre utilizado para identificar esta plantilla.

3. <font color="red">**Tipo**</font>: En `Tipo`, seleccione el tipo de la plantilla.

4. <font color="red">**Versión**</font>: En `Versión`, el número de versión de la plantilla. Lo gestiona automáticamente el sistema cuando se actualiza la plantilla.

### Editor de plantillas

![Editor de plantillas](_images/template/template_4.png)

<!-- 📷 Captura pendiente: interfaz del editor de plantillas -->

Haga clic en el botón `Editar` de una plantilla para abrir el editor visual de plantillas, donde los administradores pueden:

- Organizar componentes (p. ej. entradas de menú, imágenes, texto) en la interfaz mediante arrastrar y soltar.
- Configurar las propiedades de cada componente (posición, tamaño, color, contenido).
- Copiar componentes para reutilizarlos.
- Deshacer/rehacer operaciones de edición.
- Guardar la plantilla y publicarla en los dispositivos terminales.

## Recurso de plantilla

> Introducción

![Recurso de plantilla](_images/template/template_5.png ':size=80%')

<!-- 📷 Captura pendiente: página Recurso de plantilla -->

En `Recurso de plantilla`, los administradores gestionan los recursos (imágenes, etc.) utilizados por las plantillas. Los recursos se cargan una vez y pueden ser referenciados por múltiples plantillas.

Pulse el botón `Añadir` para cargar un nuevo recurso de plantilla.

![Recurso de plantilla - Añadir](_images/template/template_6.png ':size=80%')

<!-- 📷 Captura pendiente: carga/edición de recurso de plantilla -->

<font color="red">**Nombre**</font>: En `Nombre`, introduzca el nombre utilizado para identificar este recurso.

<font color="red">**Tipo**</font>: En `Tipo`, seleccione el tipo del recurso.

<font color="red">**Imagen**</font>: En `Imagen`, cargue el archivo del recurso. El archivo cargado se almacenará en el servidor y será referenciado por las plantillas a través de su ruta.
