## Requerimientos Funcionales

| Código | Requisito Funcional                               | Descripción                                                                                           |
|--------|---------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| RF001    | Autenticación de estudiantes                      | Los estudiantes podrán iniciar sesión con su información institucional.                               |
| RF003    | Consulta de inventario                            | Los estudiantes pueden ver el inventario de cualquier equipo deportivo.                               |
| RF003    | Recuperación de contraseña                        | El sistema debe permitir recuperar o cambiar la contraseña del usuario.                               |
| RF004    | Registro del estado de los equipos                | El sistema debe registrar si un equipo está dañado, en mantenimiento o disponible.                    |
| RF005    | Filtro de equipos por categoría                   | El sistema debe permitir que los administradores filtren equipos por categoría (balones, raquetas, uniformes, etc.). |
| RF006    | Reserva anticipada de equipos                     | El sistema debe permitir a los estudiantes reservar equipos con anticipación indicando la fecha y hora deseada. |
| RF007   | Cálculo automático de disponibilidad              | El sistema debe calcular automáticamente la disponibilidad en función del número de equipos y reservas activas. |
| RF008   | Cancelación de reservas                           | El sistema debe permitir cancelar una reserva antes de la fecha de préstamo.                          |
| RF009  | Confirmación de reserva                           | El sistema debe confirmar al usuario cuando la reserva haya sido aceptada o rechazada.                |
| RF010  | Registro de fechas de préstamo y devolución       | El sistema debe registrar la fecha de entrega real y la fecha esperada de devolución.                 |
| RF011   | Bloqueo por retrasos o sanciones                  | El sistema debe impedir nuevas reservas si el estudiante tiene retrasos o sanciones activas.          |
| RF012  | Recordatorios automáticos de préstamo             | El sistema debe enviar recordatorios automáticos antes del día de préstamo (confirmación anticipada). |
| RF013  | Registro de devolución de equipos                 | El sistema debe permitir registrar la devolución de los equipos.                                      |
| RF014  | Cálculo de retraso en la devolución               | El sistema debe calcular automáticamente si existe retraso en la devolución.                          |
| RF015  | Notificación de retrasos                          | El sistema debe notificar tanto al usuario como al administrador cuando hay un retraso.               |
| RF016  | Registro de observaciones en la devolución        | El sistema debe permitir registrar observaciones al devolver el equipo (por ejemplo, daños o pérdidas). |
| RF017  | Gestión manual de sanciones                       | El sistema debe permitir a los administradores eliminar o ajustar sanciones manualmente.              |



## Requerimientos No Funcionales

### Usabilidad

| Código  | Calidad     | Descripción                                                                 |
|--------|-------------|------------------------------------------------------------------------------|
| RQNF01 | Usabilidad  | El sistema debe tener una interfaz clara, intuitiva y fácil de usar.        |
| RQNF02 | Usabilidad  | El sistema debe adaptarse a computadoras, tabletas y celulares.             |
| RQNF03 | Usabilidad  | El sistema debe mostrar mensajes de confirmación y error comprensibles.     |

---

### Rendimiento

| Código  | Calidad      | Descripción                                                                 |
|--------|--------------|------------------------------------------------------------------------------|
| RQNF04 | Rendimiento  | El sistema debe cargar la información en menos de 3 segundos.               |
| RQNF05 | Rendimiento  | Debe permitir varios usuarios simultáneos sin perder velocidad.             |
| RQNF06 | Rendimiento  | Las operaciones deben ejecutarse y actualizarse en tiempo real.             |

---

### Seguridad

| Código  | Calidad   | Descripción                                                                      |
|--------|-----------|----------------------------------------------------------------------------------|
| RQNF07 | Seguridad | El sistema debe requerir inicio de sesión con usuario y contraseña.             |
| RQNF08 | Seguridad | La información personal debe almacenarse de forma segura y protegida.          |
| RQNF09 | Seguridad | Solo los administradores pueden modificar o eliminar registros del sistema.    |

---

### Confiabilidad

| Código  | Calidad       | Descripción                                                                  |
|--------|---------------|------------------------------------------------------------------------------|
| RQNF10 | Confiabilidad | El sistema debe estar disponible al menos el 95% del tiempo.                |
| RQNF11 | Confiabilidad | Debe contar con copias de respaldo para evitar pérdida de datos.            |
| RQNF12 | Confiabilidad | Debe validar los datos antes de guardarlos para garantizar consistencia.    |

---

### Mantenibilidad y escalabilidad

| Código  | Calidad                      | Descripción                                                                 |
|--------|------------------------------|-----------------------------------------------------------------------------|
| RQNF13 | Mantenibilidad y escalabilidad | Debe permitir agregar nuevos equipos o usuarios sin grandes modificaciones. |
| RQNF14 | Mantenibilidad y escalabilidad | El código y la base de datos deben ser fáciles de mantener y actualizar.    |

---

### Portabilidad

| Código  | Calidad     | Descripción                                                                 |
|--------|-------------|-----------------------------------------------------------------------------|
| RQNF15 | Portabilidad| Debe funcionar correctamente en distintos navegadores y dispositivos.      |
| RQNF16 | Portabilidad| No debe requerir instalación; debe funcionar desde un entorno web.         |
