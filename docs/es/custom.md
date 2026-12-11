# Configuración Personalizada

>Introducción

![Configuración Personalizada](_images/custom/custom_1.png)

En `Custom Menu`, los administradores configuran los mensajes de bienvenida, los pedidos de comida en línea y la información sobre lugares turísticos cercanos.

## Palabras de Bienvenida

>Introducción

![Palabra de Bienvenida](_images/custom/custom_2.png)

`Welcome Words` es el mensaje de bienvenida que se muestra en la TV después del check-in del huésped, por ejemplo `Dear Mr. Smith, welcome to Ocean View Hotel`. El mensaje se redacta una sola vez como plantilla y se copia a la habitación en el momento del check-in. No es un ajuste permanente: el check-out lo borra automáticamente.

> **Nota**
> `Welcome Words` es el texto de la pantalla de bienvenida. `Welcome Background`, en `System`, es la imagen de fondo de ese texto. Se configuran en páginas distintas y no dependen entre sí.

### Cuándo se muestra el mensaje

El mensaje solo aparece en la TV cuando se cumplen las tres condiciones siguientes:

1. Existe una plantilla y la habitación está seleccionada en ella.
2. La plantilla de TV está habilitada e incluye un componente `Welcome Words` en la página de inicio.
3. La habitación tiene el check-in realizado.

### Paso 1 - Crear la plantilla

Pulse `Add`.

![Palabra de Bienvenida - Agregar](_images/custom/custom_3.png)

<font color="red">**ID**</font>: El número de orden de esta plantilla. **No** lo genera el sistema y debe introducirse manualmente: `1`, `2`, `3`, etc. La lista se ordena por este número y el check-in automático del PMS siempre usa la plantilla con el ID más pequeño. Si se deja vacío, el registro se guarda con un orden no válido (`-1`) y queda en primer lugar, por lo que puede aplicarse por error en todos los check-in automáticos.

<font color="red">**Clients**</font>: Las habitaciones que pueden usar este mensaje. Una habitación no seleccionada aquí no encontrará esta plantilla en su lista de check-in.

<font color="red">**Welcome Words**</font>: El texto del mensaje. Use `%s%` una sola vez, donde debe aparecer el nombre del huésped: por ejemplo `Dear %s%, welcome to our hotel`. La página de check-in solo sustituye la primera aparición. El campo en inglés se rellena automáticamente con el mismo texto; no hay un mensaje en inglés independiente que mantener.

### Paso 2 - Colocar el componente en la plantilla de TV

> **Nota: solo plantillas habilitadas**
> Este paso solo se aplica a una plantilla habilitada. En `Template List`, la plantilla habilitada es aquella sobre la que ha pulsado `Apply`, y el servidor solo envía esa plantilla a la TV. Si no hay ninguna plantilla habilitada, la TV usa su pantalla de bienvenida integrada y muestra el mensaje automáticamente: puede omitir este paso.

Para una plantilla habilitada, abra `Template Setting`, edítela y arrastre el componente `Welcome Words` a la posición donde debe aparecer el mensaje.

<!-- 📷 Captura pendiente: componente Welcome Words en el editor de plantillas -->

En una plantilla habilitada, sin este componente el mensaje no se muestra en la TV, aunque la plantilla y la habitación estén bien configuradas.

### Paso 3 - Realizar el check-in

Abra `Room Status`, pulse `Check in` en la habitación, introduzca el nombre del huésped y elija un mensaje en la lista desplegable. La lista solo contiene las plantillas cuyo campo `Clients` incluye esta habitación.

El nombre del huésped se inserta en `%s%` en cuanto se escribe, y al modificar el nombre se vuelve a aplicar la plantilla seleccionada (se sobrescriben los cambios manuales del texto).

Si la habitación no tiene ninguna plantilla seleccionada, la lista está vacía; el administrador puede escribir el mensaje directamente en el cuadro de texto.

### Paso 4 - Realizar el check-out

El check-out borra el mensaje de la habitación. La plantilla permanece en la lista y puede usarla el siguiente huésped.

### Check-in automático desde el PMS

Cuando el check-in procede del PMS o de la interfaz middleware y no del panel de administración, la selección de `Clients` se ignora: el sistema aplica siempre la plantilla con el `ID` más pequeño, sin importar a qué habitación esté asociada. Mantenga al menos un mensaje correcto para cualquier habitación (por ejemplo `Dear %s%, welcome to our hotel`) y asígnele el ID más pequeño.

### Permisos

El menú se controla con cuatro etiquetas de permiso: `welcome_word` (ver), `welcome_word_add`, `welcome_word_edit` y `welcome_word_delete`. Consulte `Authority Setting` para asignarlas a los roles.


## Tipo de Comida

>Introducción

![Tipo de Comida](_images/custom/custom_4.png)

En `Food Type`, los administradores crean categorías para diferentes tipos de comida. Esto facilita la distinción entre diferentes alimentos.

Presione el botón `Add` para crear un nuevo tipo de comida

![Tipo de Comida - Agregar](_images/custom/custom_5.png)

<font color="red">**ID**</font>: En `ID`, los ID se administran y generan automáticamente por el sistema. No es necesario completarlos.

<font color="red">**Name**</font>: En `Name`, ingrese el nombre utilizado para identificar este tipo de comida.

## Comida

>Introducción

![Comida](_images/custom/custom_6.png)

En el menú `Food`, esta página muestra toda la información de comida reservable, incluyendo imágenes, nombres, precios, categorías, descripciones y el número de reservas. Los administradores pueden agregar, editar y eliminar la información de comida de reserva especificada.

Presione el botón `Add` para crear nueva información de comida reservable.

![Comida - Agregar](_images/custom/custom_7.png)

<font color="red">**Imagen**</font>: En `Imagen`, el administrador carga la imagen de la comida de venta correspondiente. El formato de imagen admite PNG y JPG.

<font color="red">**Name**</font>: En `Name`, ingrese el nombre utilizado para identificar la comida.

<font color="red">**Price($)**</font>: En `Prices`, el administrador establece el precio de esta reserva de comida.

<font color="red">**Food Type**</font>: En `Food Type`, seleccione el tipo de comida al que pertenece la comida.

<font color="red">**Description**</font>: En `Description`, la descripción se utiliza para presentar la información de la comida, que se mostrará en el terminal del usuario.

## Escenario

>Introducción

![Escenario](_images/custom/custom_8.png)

En `Scenery`, los administradores pueden agregar información de imagen e introducción, que puede ser una introducción de las instalaciones del hotel, servicios del hotel o atracciones cercanas.

Presione el botón `Add` para crear nueva información

![Escenario - Agregar](_images/custom/custom_9.png)

Cargue la imagen de vista previa e información del título de la introducción general en esta capa. Después de completar la operación, haga clic en el botón Enviar para enviar. Después del envío, comience a agregar imágenes y información detalladas. Haga clic en el icono más para acceder a la página de configuración detallada. En esta página, puede cargar imágenes correspondientes y agregar información de texto.

![Escenario - Agregar2](_images/custom/custom_10.png ':size=40%') ![Escenario - Agregar3](_images/custom/custom_11.png ':size=40%')

## Fondo de video

>Introduction

![Video Background](_images/custom/custom_12.png ':size=80%')

En el menú `Video Background`, los administradores pueden gestionar y controlar el fondo de video. Tras habilitar esta función, suba un archivo de video en formato MP4 para mostrarse en este menú; el dispositivo terminal descargará y reproducirá automáticamente el archivo.

Presione `Add` para crear el `Video Background`.

![Video Background - Add](_images/custom/custom_13.png ':size=80%')

<font color="red">**Video**</font>: Seleccione el archivo MP4 que desea subir; el archivo debe cumplir el formato de video H.264 y audio AAC.
<font color="red">**Clients**</font>: En `Clients`, seleccione un grupo o especifique un dispositivo para mostrar el fondo de video.

<font color="red">**Description**</font>: Describa los detalles de esta operación de fondo de video.
