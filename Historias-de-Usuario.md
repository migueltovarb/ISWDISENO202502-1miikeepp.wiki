## Historias de Usuario – Estudiante

#### HU001 – Inicio de sesión del estudiante

| Campo                  | Detalle |
|------------------------|---------|
| **Identificador**      | HU001 |
| **Nombre**             | Inicio de sesión del estudiante |
| **Descripción**        | Como **estudiante**, quiero iniciar sesión en el sistema con mis credenciales institucionales para acceder de forma segura a las funciones de reserva y consulta de equipos deportivos. |
| **Criterios de aceptación** | - El campo usuario no puede estar vacío.<br>- El campo contraseña no puede estar vacío.<br>- El sistema valida las credenciales contra la base de datos al presionar el botón **“Iniciar sesión”**.<br>- Si las credenciales son incorrectas, se muestra un mensaje de error: *“Usuario o contraseña incorrectos”*.<br>- Si las credenciales son correctas, el sistema redirige al panel principal del estudiante.<br>- El botón **“Iniciar sesión”** permanece deshabilitado hasta que ambos campos estén llenos. |
| **Mockup**             |  |

---

#### HU002 – Recuperar contraseña

| Campo                  | Detalle |
|------------------------|---------|
| **Identificador**      | HU002 |
| **Nombre**             | Recuperar contraseña |
| **Descripción**        | Como **estudiante**, quiero recuperar mi contraseña usando mi correo institucional para poder acceder nuevamente al sistema en caso de olvidarla. |
| **Criterios de aceptación** | - El estudiante debe ingresar un correo institucional válido.<br>- Si el correo no está registrado, el sistema muestra un mensaje indicando que la cuenta no existe.<br>- Si el correo es válido, el sistema envía un enlace o código temporal para restablecer la contraseña.<br>- El enlace o código tiene una vigencia limitada (por ejemplo, 24 horas).<br>- Una vez restablecida la contraseña, el sistema confirma la actualización y permite iniciar sesión con la nueva credencial. |
| **Mockup**             |  |

---

#### HU003 – Consultar disponibilidad de equipos

| Campo                  | Detalle |
|------------------------|---------|
| **Identificador**      | HU003 |
| **Nombre**             | Consulta de inventario de equipos deportivos |
| **Descripción**        | Como **estudiante**, quiero consultar el inventario de equipos deportivos y ver su disponibilidad para elegir el equipo que necesito antes de realizar una reserva. |
| **Criterios de aceptación** | - El sistema muestra un listado de equipos con nombre, categoría y estado (disponible, prestado, en mantenimiento, dañado).<br>- El estudiante puede filtrar por categoría (balones, raquetas, uniformes, etc.).<br>- El estudiante puede ver la cantidad disponible de cada tipo de equipo.<br>- El sistema solo permite seleccionar para reserva aquellos equipos con disponibilidad mayor a cero.<br>- Los cambios de disponibilidad se actualizan en tiempo casi real cuando se crean o cancelan reservas. |
| **Mockup**             |  |

---

#### HU004 – Reservar equipo con fecha y hora

| Campo                  | Detalle |
|------------------------|---------|
| **Identificador**      | HU004 |
| **Nombre**             | Reserva de equipo deportivo |
| **Descripción**        | Como **estudiante**, quiero reservar un equipo deportivo indicando fecha y hora para asegurar que el equipo esté disponible cuando lo necesite. |
| **Criterios de aceptación** | - El estudiante debe seleccionar equipo, fecha y hora de inicio y fin de la reserva.<br>- El sistema verifica automáticamente la disponibilidad del equipo en el rango de fechas y horas indicado.<br>- Si no hay disponibilidad, el sistema muestra un mensaje indicando que el horario está ocupado.<br>- Si el estudiante tiene sanciones o retrasos activos, el sistema no permite crear la reserva y muestra el motivo.<br>- Si la reserva se crea correctamente, el sistema guarda la información y muestra un mensaje de confirmación. |
| **Mockup**             |  |

---

#### HU005 – Cancelar reserva antes del préstamo

| Campo                  | Detalle |
|------------------------|---------|
| **Identificador**      | HU005 |
| **Nombre**             | Cancelación de reserva |
| **Descripción**        | Como **estudiante**, quiero cancelar una reserva antes de la fecha de préstamo para liberar el equipo si ya no lo voy a utilizar. |
| **Criterios de aceptación** | - El estudiante puede ver el listado de sus reservas activas.<br>- Solo se permite cancelar reservas cuya fecha y hora de inicio aún no han pasado.<br>- Al cancelar, el sistema actualiza la disponibilidad del equipo.<br>- El sistema muestra un mensaje de confirmación de cancelación exitosa. |
| **Mockup**             |  |

---

#### HU006 – Recibir confirmación de reserva

| Campo                  | Detalle |
|------------------------|---------|
| **Identificador**      | HU006 |
| **Nombre**             | Confirmación de reserva |
| **Descripción**        | Como **estudiante**, quiero recibir una confirmación cuando mi reserva sea aceptada o rechazada para saber si podré contar con el equipo en el horario seleccionado. |
| **Criterios de aceptación** | - Cuando la reserva cambia a estado **aprobada** o **rechazada**, el sistema envía una notificación al estudiante.<br>- La notificación indica el estado de la reserva y los datos principales (equipo, fecha y hora).<br>- El estudiante puede consultar el estado de cada reserva desde su panel. |
| **Mockup**             |  |

---

#### HU007 – Recordatorio antes del día de préstamo

| Campo                  | Detalle |
|------------------------|---------|
| **Identificador**      | HU007 |
| **Nombre**             | Recordatorio de reserva próxima |
| **Descripción**        | Como **estudiante**, quiero recibir recordatorios automáticos antes del día y hora de mi préstamo para no olvidar recoger o devolver el equipo. |
| **Criterios de aceptación** | - El sistema envía una notificación de recordatorio antes del inicio del préstamo (por ejemplo, 24 horas o 1 hora antes, según se defina).<br>- El recordatorio incluye equipo, fecha, hora y lugar de recogida.<br>- Las reservas canceladas no generan recordatorios. |
| **Mockup**             |  |

---

#### HU008 – Notificación de retraso y sanción

| Campo                  | Detalle |
|------------------------|---------|
| **Identificador**      | HU008 |
| **Nombre**             | Notificación de retraso en la devolución |
| **Descripción**        | Como **estudiante**, quiero ser notificado cuando tenga un retraso en la devolución de un equipo para conocer las posibles sanciones y regularizar mi situación. |
| **Criterios de aceptación** | - Al registrar la devolución, el sistema calcula si existe retraso comparando la fecha y hora real con la fecha y hora esperada.<br>- Si hay retraso, el sistema genera una notificación al estudiante indicando el tiempo de retraso y el tipo de sanción aplicada (si corresponde).<br>- Mientras exista una sanción activa, el sistema impide al estudiante crear nuevas reservas.<br>- El estudiante puede visualizar su historial de sanciones y el estado (activa / inactiva). |
| **Mockup**             |  |
