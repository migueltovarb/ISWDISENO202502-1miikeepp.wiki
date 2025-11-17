## Escenarios de calidad

### Escenario RQNF001 – Latencia en navegación

| Campo              | Descripción                                                                                              |
|--------------------|----------------------------------------------------------------------------------------------------------|
| **ID**             | RQNF001                                                                                                  |
| **Fuente**         | Usuario / Tester                                                                                         |
| **Estímulo**       | El usuario inicia sesión y navega entre los módulos de reserva, devolución e inventario.                |
| **Artefacto**      | Sistema                                                                                                  |
| **Ambiente**       | En operación normal                                                                                      |
| **Respuesta**      | El sistema responde sin retrasos perceptibles en las transiciones de pantalla.                          |
| **Medida de resp.**| Las transiciones deben completarse en menos de 3 segundos en el 95 % de los casos.                      |

---

### Escenario RQNF002 – Adaptación a distintos dispositivos

| Campo              | Descripción                                                                                              |
|--------------------|----------------------------------------------------------------------------------------------------------|
| **ID**             | RQNF002                                                                                                  |
| **Fuente**         | Usuario / Tester                                                                                         |
| **Estímulo**       | Prueba de funcionamiento en dispositivos con diferentes tamaños de pantalla y resoluciones.             |
| **Artefacto**      | Sistema                                                                                                  |
| **Ambiente**       | En operación normal                                                                                      |
| **Respuesta**      | La interfaz se ajusta correctamente al dispositivo probado, mostrando todos los elementos sin distorsión.|
| **Medida de resp.**| Compatible con al menos el 95 % de los dispositivos más utilizados.                                     |

---

### Escenario RQNF003 – Tiempo de respuesta en consulta y reserva

| Campo              | Descripción                                                                                              |
|--------------------|----------------------------------------------------------------------------------------------------------|
| **ID**             | RQNF003                                                                                                  |
| **Fuente**         | Usuario / Tester                                                                                         |
| **Estímulo**       | El usuario consulta el inventario o realiza una reserva de equipo.                                      |
| **Artefacto**      | Sistema                                                                                                  |
| **Ambiente**       | En operación normal                                                                                      |
| **Respuesta**      | El sistema carga la información y confirma la acción sin retraso perceptible.                           |
| **Medida de resp.**| Tiempo de respuesta menor a 3 segundos en el 95 % de los casos.                                         |

---

### Escenario RQNF004 – Acceso con credenciales inválidas

| Campo              | Descripción                                                                                              |
|--------------------|----------------------------------------------------------------------------------------------------------|
| **ID**             | RQNF004                                                                                                  |
| **Fuente**         | Usuario / Tester                                                                                         |
| **Estímulo**       | El usuario intenta acceder a la plataforma sin credenciales válidas.                                    |
| **Artefacto**      | Sistema                                                                                                  |
| **Ambiente**       | En operación normal                                                                                      |
| **Respuesta**      | El sistema bloquea el acceso y muestra un mensaje de error indicando **“Credenciales inválidas”**.      |
| **Medida de resp.**| El 100 % de los accesos no autorizados son rechazados.                                                  |

---

### Escenario RQNF005 – Protección de datos personales

| Campo              | Descripción                                                                                              |
|--------------------|----------------------------------------------------------------------------------------------------------|
| **ID**             | RQNF005                                                                                                  |
| **Fuente**         | Administrador                                                                                            |
| **Estímulo**       | Se realizan pruebas de acceso a datos personales almacenados.                                           |
| **Artefacto**      | Base de datos del sistema                                                                               |
| **Ambiente**       | En operación normal                                                                                      |
| **Respuesta**      | La información personal solo es visible para usuarios autorizados.                                      |
| **Medida de resp.**| No se producen filtraciones de datos en el 100 % de los casos probados.                                 |

---

### Escenario RQNF006 – Disponibilidad del sistema

| Campo              | Descripción                                                                                              |
|--------------------|----------------------------------------------------------------------------------------------------------|
| **ID**             | RQNF006                                                                                                  |
| **Fuente**         | Administrador                                                                                            |
| **Estímulo**       | El sistema es monitoreado durante un mes de uso continuo.                                               |
| **Artefacto**      | Servidor de la aplicación                                                                               |
| **Ambiente**       | En operación                                                                                             |
| **Respuesta**      | El sistema se mantiene disponible sin interrupciones prolongadas.                                       |
| **Medida de resp.**| El 95 % del tiempo el sistema está disponible.                                                           |

---

### Escenario RQNF007 – Continuidad del servicio

| Campo              | Descripción                                                                                              |
|--------------------|----------------------------------------------------------------------------------------------------------|
| **ID**             | RQNF007                                                                                                  |
| **Fuente**         | Administrador                                                                                            |
| **Estímulo**       | El sistema es monitoreado durante un mes de uso continuo.                                               |
| **Artefacto**      | Servidor de la aplicación                                                                               |
| **Ambiente**       | En operación                                                                                             |
| **Respuesta**      | El sistema se mantiene disponible sin interrupciones prolongadas.                                       |
| **Medida de resp.**| El 95 % del tiempo el sistema está disponible.                                                           |

*(Si tu profe quiere que 006 y 007 sean distintos, luego podemos diferenciar uno como “monitorización de servidor” y otro como “monitorización de base de datos”, por ejemplo.)*

---

### Escenario RQNF008 – Recuperación ante fallos

| Campo              | Descripción                                                                                              |
|--------------------|----------------------------------------------------------------------------------------------------------|
| **ID**             | RQNF008                                                                                                  |
| **Fuente**         | Administrador / Tester                                                                                   |
| **Estímulo**       | Se provoca un fallo en el servidor o una pérdida temporal de conexión.                                  |
| **Artefacto**      | Sistema / Base de datos                                                                                  |
| **Ambiente**       | En simulación de fallo                                                                                   |
| **Respuesta**      | El sistema recupera los datos desde la copia de respaldo más reciente.                                  |
| **Medida de resp.**| Recuperación exitosa en el 100 % de los casos probados.                                                 |
