## 1.1 Módulo de Administración
| ID  | Requerimiento               | Descripción                                                                                 | Prioridad |
|-----|------------------------------|---------------------------------------------------------------------------------------------|-----------|
| RF1 | Inicio de sesión             | El sistema debe permitir al administrador iniciar sesión de forma segura.                  | Alta      |
| RF2 | Registro de usuarios         | El sistema debe permitir registrar nuevos usuarios (profesores, estudiantes, admins).      | Alta      |
| RF3 | Gestión de usuarios          | El sistema debe permitir editar o eliminar usuarios existentes.                            | Alta      |
| RF4 | Asignación de roles          | El sistema debe permitir asignar roles y permisos a cada usuario.                          | Alta      |
| RF5 | Gestión de materias          | El sistema debe permitir crear, editar y eliminar cursos o materias.                       | Alta      |
| RF6 | Asignación de profesores     | El sistema debe permitir asignar profesores a cursos o materias.                           | Alta      |
| RF7 | Matrícula de estudiantes     | El sistema debe permitir matricular estudiantes en cursos.                                  | Alta      |
| RF8 | Registro de periodos         | El sistema debe permitir el registro de periodos académicos.                               | Media     |
| RF9 | Gestión de grupos            | El sistema debe permitir crear y modificar grupos o clases.                                | Media     |
| RF10| Bloqueo de cuentas           | El sistema debe permitir bloquear o desbloquear cuentas de usuario.                         | Alta      |
| RF11| Generación de reportes       | El sistema debe permitir generar reportes consolidados por curso, materia, etc.            | Media     |
| RF12| Exportar reportes            | El sistema debe permitir exportar reportes a PDF o Excel.                                  | Media     |
| RF13| Copias de respaldo           | El sistema debe permitir realizar respaldos y restauraciones de la base de datos.          | Media     |
## 1.2 Módulo de Profesores
| ID   | Requerimiento               | Descripción                                                                 | Prioridad |
|------|------------------------------|-----------------------------------------------------------------------------|-----------|
| RF14 | Inicio de sesión             | El sistema debe permitir al profesor iniciar sesión con sus credenciales.  | Alta      |
| RF15 | Consulta de cursos           | El sistema debe permitir ver las materias asignadas.                       | Alta      |
| RF16 | Registro de calificaciones   | El sistema debe permitir registrar calificaciones de los estudiantes.      | Alta      |
| RF17 | Edición de calificaciones    | El sistema debe permitir editar o eliminar calificaciones registradas.     | Alta      |
| RF18 | Observaciones                | El sistema debe permitir registrar comentarios sobre el desempeño.         | Media     |
| RF19 | Subida de tareas             | El sistema debe permitir subir tareas o actividades evaluativas.           | Media     |
| RF20 | Consulta de promedios        | El sistema debe permitir consultar promedios del grupo.                    | Alta      |
| RF21 | Filtros de notas             | El sistema debe permitir filtrar notas por periodo o tipo de evaluación.   | Media     |
| RF22 | Descarga de notas            | El sistema debe permitir descargar notas en PDF o Excel.                   | Baja      |
| RF23 | Historial académico          | El sistema debe permitir ver el historial académico del estudiante.        | Baja      |
| RF24 | Enviar notificaciones        | El sistema debe permitir enviar notificaciones a los estudiantes.          | Media     |
## 1.3 Módulo de Estudiantes
| ID   | Requerimiento               | Descripción                                                                  | Prioridad |
|------|------------------------------|------------------------------------------------------------------------------|-----------|
| RF25 | Inicio de sesión             | El sistema debe permitir al estudiante iniciar sesión con sus credenciales. | Alta      |
| RF26 | Consulta de calificaciones   | El sistema debe permitir consultar notas por materia y periodo.             | Alta      |
| RF27 | Promedio general             | El sistema debe mostrar el promedio general del estudiante.                 | Media     |
| RF28 | Descarga de boletín          | El sistema debe permitir descargar el boletín académico.                    | Baja      |
| RF29 | Ver comentarios              | El sistema debe permitir ver comentarios del profesor.                      | Media     |
| RF30 | Historial académico          | El sistema debe permitir visualizar el historial académico completo.        | Media     |
| RF31 | Notificaciones               | El sistema debe permitir recibir alertas sobre nuevas notas.                | Media     |
| RF32 | Actualización de datos       | El sistema debe permitir actualizar datos personales.                       | Baja      |
## 1.4 Módulo del Sistema (General)
| ID   | Requerimiento                   | Descripción                                                                                  | Prioridad |
|------|---------------------------------|----------------------------------------------------------------------------------------------|-----------|
| RF33 | Validación de credenciales      | El sistema debe validar credenciales antes del acceso.                                      | Alta      |
| RF34 | Registro de acciones (logs)     | El sistema debe registrar acciones importantes del sistema y usuarios.                      | Alta      |
| RF35 | Prevención de duplicados        | El sistema debe verificar que no existan notas duplicadas.                                  | Alta      |
| RF36 | Cálculo de promedios            | El sistema debe calcular automáticamente promedios académicos.                              | Media     |
| RF37 | Alertas de notas faltantes      | El sistema debe mostrar alertas cuando falten notas por registrar.                          | Media     |
| RF38 | Recuperación de contraseña      | El sistema debe permitir recuperar credenciales vía correo.                                 | Alta      |
| RF39 | Cierre de sesión seguro         | El sistema debe permitir cerrar sesión de forma segura.                                     | Alta      |
| RF40 | Validación de datos             | El sistema debe validar que los campos obligatorios estén completos.                        | Alta      |
| RF41 | Control de accesos              | El sistema debe controlar accesos según rol del usuario.                                     | Alta      |
| RF42 | Búsqueda rápida                 | El sistema debe permitir búsqueda rápida por nombre, ID o curso.                            | Media     |
| RF43 | Gráficos de rendimiento         | El sistema debe generar gráficos estadísticos.                                              | Baja      |
| RF44 | Filtros avanzados               | El sistema debe permitir filtrar por curso, año o grupo.                                    | Media     |
| RF45 | Guardado automático             | El sistema debe guardar información automáticamente.                                        | Media     |
| RF46 | Mensajes del sistema            | El sistema debe mostrar mensajes de confirmación o error.                                   | Media     |
| RF47 | Tiempo de sesión                | El sistema debe mantener sesiones activas durante un tiempo determinado.                    | Media     |
| RF48 | Configuración institucional     | El sistema debe permitir configurar nombre del colegio, logo y año lectivo.                 | Baja      |
