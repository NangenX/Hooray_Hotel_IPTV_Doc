# Configuración de Gestión de Clientes

>Introducción

![Menú de Cliente](_images/client/client_1.png ':size=40%')

En `Client Menu`, el administrador necesita configurar la información de equipo correspondiente en `Room Category`, `Room Information` y `Room Status` y operar el check-in y check-out de visitantes.

## Categoría de Sala

>Introducción

![Categoría de Sala](_images/client/client_2.png ':size=80%')

En `Room Category`, el administrador necesita establecer el nombre de clasificación lógica. En la clasificación lógica de Hooray Hotel IPTV se utiliza para distinguir equipos pertenecientes a diferentes pisos o diferentes usos. Por ejemplo, si hay más de una pieza de equipo colocada en el 1er piso, entonces establezca el nombre de clasificación como L1, y así sucesivamente.

Presione el botón `Add` para crear la `Room Category`

![Categoría de Sala - Agregar](_images/client/client_3.png ':size=80%')

1. <font color="red">**Group Name**</font>: En `Group Name`, el administrador establece el nombre de categoría lógica.

## Información de Habitación

>Introducción

![Información de Cliente](_images/client/client_4.png ':size=80%')

En `Room Information`, esta página muestra todos los dispositivos actualmente en línea y fuera de línea. El administrador puede administrar el nombre del dispositivo y el estado del `WIFI hotspot status` (abandonado) a través de esta página. En la lista de dispositivos, puede ver la clasificación a la que pertenece el dispositivo, el número de habitación correspondiente y otra información de dispositivo, etc.

Presione el botón `Add` para crear la `Room Information`

![Información de Cliente - Agregar](_images/client/client_5.png ':size=40%') ![Información de Cliente - Editar](_images/client/client_6.png ':size=40%')

<font color="red">**MAC Address**</font>: En `Mac Address`, si el dispositivo no está en Información de Cliente, entonces se puede agregar manualmente ingresando la dirección MAC. Si el dispositivo ha sido descubierto por el servidor IPTV del hotel, la dirección MAC solo se puede ver.

<font color="red">**IP**</font>: En `IP`, se muestra información sobre la dirección IP de la última vez que el dispositivo estuvo en línea.

<font color="red">**Room Name**</font>: En `Room Name`, ingrese el nombre de la sala a la que pertenece el dispositivo.

<font color="red">**Room Category**</font>: En `Room Category`, seleccione la categoría de sala a la que pertenece el dispositivo.

<font color="red">**WiFi**</font>: En `WiFi`, el administrador puede ENCENDER y APAGAR la función de punto de acceso del dispositivo, y puede establecer el nombre y contraseña del WiFi de la función de punto de acceso. Debido a la protección de Google para Android, esta función ya no se puede habilitar.

## Estado de Habitación

>Introducción

![Estado de Cliente](_images/client/client_7.png ':size=80%')

En la página Estado de Cliente, el administrador puede operar el check-in y check-out del equipo correspondiente. En el equipo sin check-in, puede ver la información de los clientes que realizaron check-in anteriormente y sus registros de consumo. En los dispositivos con check-in, puede operar pedidos en línea, registros de consumo, editar información de huéspedes, ver registros de check-in anteriores y operaciones de check-out.

![Estado de Cliente - Estado de Check-In](_images/client/client_8.png ':size=50%')

<font color="red">**Request**</font>: Haga clic en el botón `Request`, se abrirá la página actual de operación de reserva del huésped. En la página, el administrador puede ver la reserva de la sala del huésped. El administrador puede confirmar o eliminar el pedido a través del botón de operación. Después de la operación correspondiente, el resultado se devolverá al huésped y se mostrará el estado en la aplicación del hotel.

<font color="red">**Consume**</font>: Haga clic en el botón `Consume`, se le redirigirá a la página de registro de consumo actual del huésped, que muestra el pedido completado actual del huésped desde la aplicación.

<font color="red">**Edit**</font>: Haga clic en el botón `Edit`, el administrador puede restablecer el nombre del huésped que realizó check-in y el mensaje de bienvenida.

<font color="red">**Records**</font>: Haga clic en el botón `Record`, el administrador puede ver el registro de check-in del dispositivo, incluyendo el nombre del ocupante, hora de check-in, hora de check-out y registro de consumo.

<font color="red">**Check-Out**</font>: Después de hacer clic en el botón `Check-Out`, el dispositivo entra automáticamente en estado de Check-Out, en el cual todos los servicios no están disponibles.

![Estado de Cliente - Estado de Check-In](_images/client/client_9.png ':size=80%')

<font color="red">**Check-In**</font>: Haga clic en el botón `Check-In`, el administrador necesita rellenar el nombre del cliente que realiza check-in y el mensaje de bienvenida que se muestra en la pantalla grande. La lista de mensajes disponibles se configura en `Custom Setting` → `Welcome Words`.

## Gestión de dispositivos

> Introducción

![Gestión de dispositivos](_images/client/client_10.png ':size=80%')

En `Información del cliente`, la lista de dispositivos incorpora capacidades de gestión de dispositivos. Cuando un decodificador informa su estado, el administrador puede operar el dispositivo de forma remota sin entrar en la habitación, lo que reduce en gran medida el coste de mantenimiento informático.

### Telemetría del dispositivo

La lista de dispositivos muestra la telemetría en tiempo real reportada por cada decodificador, incluido el **uso de CPU** y el **uso de memoria**, de modo que el administrador pueda detectar rápidamente los dispositivos con problemas de rendimiento (p. ej. bloqueos o uso elevado de memoria).

### Detalle del dispositivo

![Detalle del dispositivo](_images/client/client_11.png ':size=80%')

Pulse el botón `Detail` de un dispositivo para abrir el diálogo de detalle. La información está agrupada para revisarla rápido:

- **Información del dispositivo**: nombre de habitación, MAC, dirección IP, versión de la APK y modelo del equipo.
- **Estado**: si el equipo está en línea, la última conexión y el último comando.
- **Historial de comandos**: los últimos 10 comandos con su estado y hora. Los comandos que devolvieron un registro muestran el botón `View Log`.
- **View Log**: abre el texto del registro en un diálogo aparte, sin alargar el diálogo de detalle.
- **CPU / memoria**: indicadores con el uso reportado por el equipo.

### Comandos del dispositivo

Con el botón de comando de cada fila, el administrador puede controlar el equipo sin entrar en la habitación:

| Comando | Descripción |
|---|---|
| **reboot** | Reinicia el equipo de forma remota. |
| **clear_guest_data** | Borra los datos del huésped en apps de terceros (sesión y caché de Netflix/YouTube, etc.). Los paquetes a limpiar los define la lista blanca de limpieza al check-out en `Room Information`. |
| **get_telemetry** | Pide al equipo que informe ahora mismo su estado de ejecución (uso de CPU/memoria). |
| **get_logs** | Pide al equipo el texto de su registro (hasta 100 KB). El contenido se consulta con `View Log` en el historial. |

**Estado del comando**: `Pending` (en cola, aún no recogido) -> `Sent` (entregado) -> `Success` o `Failed`. Un comando que nunca se recoge pasa a `Expired`.

> **Nota**: los botones de funciones que el equipo no ha declarado aparecen deshabilitados; `reboot` siempre está disponible. Las funciones declaradas las reporta el propio equipo, por lo que un equipo que nunca las reportó solo permite `reboot`.

> **Nota**: al hacer check-in de una habitación se cancelan sus comandos pendientes, para que una operación preparada para el huésped anterior no se ejecute sobre el nuevo.

### Limpieza masiva manual

![Limpieza masiva manual](_images/client/client_12.png ':size=80%')

En la lista de dispositivos, el administrador puede seleccionar varios dispositivos y realizar una **limpieza masiva manual** (`clear_guest_data`), que se suele utilizar antes de que un nuevo huésped se registre para proteger la privacidad del huésped anterior. Tras enviar el comando, el resultado de cada dispositivo se muestra en un diálogo aparte.

### Lista blanca de limpieza al check-out

![Lista blanca de limpieza al check-out](_images/client/client_13.png ':size=80%')

La lista blanca de limpieza al check-out se configura en la página `Información del cliente`: pulse el botón `Lista blanca` para abrir el diálogo e introduzca los nombres de paquete de las aplicaciones de terceros a limpiar (separados por comas, p. ej. `com.netflix.ninja,com.google.android.youtube`). Cuando un huésped hace check-out (o se activa un comando de limpieza), el terminal borrará los datos de estos paquetes localmente. Déjelo vacío para desactivar la limpieza automática al check-out.
