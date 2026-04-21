 # Segunda Versión del Caso de Negocio
 
##  Finanzas
 
## Presupuesto del Proyecto (Demo Estudiantil)

### Consideraciones Generales

- Proyecto en fase **demo / piloto**
- Desarrollo realizado por **estudiantes (sin costo directo)**
- Infraestructura existente de la empresa **no se incluye**
- Se contemplan únicamente **costos reales del proyecto**
- Uso de servicios externos como Twilio y Azure

---

### Presupuesto Pre-Operación

| Rubros | Unidad | Costo Unitario (COP) | Cantidad | Subtotal (COP) |
|---|---|---|---|---|
| **Licencias / Servicios** | | | | |
| Twilio (Gasto de 30 mil mensajes ) | Mes | 1.200.000 | 3 | 3.600.000 |
| Azure (recursos adicionales) | Mes | 300.000 | 3 | 900.000 |
| **Validación / Pruebas** | | | | |
| Incentivos (dulces/snacks) | Unidad | 5.000 | 10 | 50.000 |
| **TOTAL** | | | |4.550.000 COP** |

---

### Presupuesto de la Operación

### Costos Fijos (mensuales)

| Rubro | Valor Mensual (COP) |
|---|---|
| Twilio | 1.200.000 |
| Azure | 300.000 |
| Costos operativos menores | No aplica |
| **Total Fijo** | **1.200.000 COP** |

---

### Costos Variables

| Rubro | Valor por Usuario (COP) |
|---|---|
| Mensajes adicionales (Twilio) | 0,001 x unidad de mensajes |
| Incentivo usuario | 5.000 |
| **Total Variable** | **5.000,001 COP** |

---

### Justificación del Presupuesto

- El proyecto se desarrolla como una **prueba de concepto (demo)**.
- Los **estudiantes no representan un costo**, ya que participan como parte de un proceso académico.
- Se incluyen únicamente los costos necesarios para:
  - Validar el sistema
  - Probar su funcionamiento
  - Mantenerlo operando temporalmente
- Servicios como **Twilio** representan el costo principal al ser esenciales para la comunicación.
- Se incluye un costo estimado de **Azure** debido al consumo adicional requerido para el despliegue, pero no agrega como tal un costo agregado debido  a que la empresa se dice que tiene como espacio extra.

---

###  Nota Final

Este presupuesto está diseñado bajo un enfoque **lean**, priorizando la validación del sistema con la menor inversión posible.  
En caso de escalar el proyecto a producción, los costos de personal, infraestructura y propiedad intelectual deberán ser reevaluados.
 
## 5. Riesgos

### Inventario de Riesgos

Identificación de los posibles riesgos asociados al desarrollo, despliegue y operación del sistema **SmartMigration**.

| Código | Riesgo | Descripción |
|--------|--------|-------------|
| **R1** | Falla del servidor de despliegue | Interrupción del servicio de la aplicación debido a fallas en el proveedor de alojamiento (hosting), problemas de red o corte de energía (ej. caída de la UPS), dejando el sistema inaccesible para todos los usuarios. |
| **R2** | Caída del servicio SMTP de correo electrónico | Imposibilidad de enviar correos electrónicos transaccionales (recuperación de contraseña — RF03) por fallas en el proveedor SMTP externo configurado en `.env`, bloqueos por spam o límites de cuota excedidos. |
| **R3** | Falla o interrupción en la integración con Twilio | El SDK de Twilio no responde o retorna errores al intentar enviar ofertas automáticas por WhatsApp/SMS (RF15), causando que los clientes elegibles no sean contactados y que la bitácora (RF14) registre fallos en cascada. |
| **R4** | Fuga de credenciales o datos sensibles | Exposición accidental de claves secretas (`SECRET_KEY`, `DATABASE_URL`, credenciales SMTP, tokens de Twilio) mediante una mala gestión del archivo `.env`, commits accidentales al repositorio o vulnerabilidades en el código. |
| **R5** | Pérdida o corrupción de la base de datos | Corrupción irreversible o eliminación accidental de datos en la base de datos (actualmente SQLite, sin backups automatizados visibles), afectando el historial de recargas, los perfiles de clientes y los registros de la bitácora de auditoría. |
| **R6** | Escalado no previsto y cuellos de botella de rendimiento | Lentitud o caída del sistema ante un volumen de consultas superior al esperado, especialmente en las operaciones de filtrado masivo (RF07), el cálculo de gasto promedio (RF12) y la identificación de elegibles (RF13) sobre grandes volúmenes de datos. |
| **R7** | Vulnerabilidades de seguridad web (XSS, CSRF, inyección) | Posibles ataques como Cross-Site Scripting (XSS), Cross-Site Request Forgery (CSRF) o inyección SQL que comprometan la integridad de los datos o el control de acceso basado en roles (RBAC) implementado en RF19. |
| **R8** | Incompatibilidad de versiones del entorno de ejecución | Errores de ejecución derivados de diferencias en la versión de Python o de las librerías entre los entornos de los distintos integrantes del equipo (ya ocurrió con Python 3.14 — Bug 03, Sprint 1), que rompan el servidor o las pruebas automatizadas. |
| **R9** | Fallo en el pipeline de integración continua (CI/CD) | Bloqueo del flujo de integración de ramas por fallos en los hooks de `pre-commit` (formateo Black) o por pruebas automáticas rotas en GitHub Actions, impidiendo que los Pull Requests pasen la validación de calidad y retrasando las entregas. |
| **R10** | Errores de integración entre el Frontend y la API REST | Fallos de conexión entre la interfaz web (Vanilla JS) y los endpoints de Django (problemas de CORS, desajustes en formato JSON o URLs incorrectas) que impidan el funcionamiento de flujos críticos como el login, el perfil de usuario o la gestión de clientes (ya ocurrió — Bug 02, Sprint 1). |
| **R11** | Expiración o invalidación inesperada de tokens JWT | Cierre de sesión abrupto e inesperado para los usuarios operativos del sistema (Asesores, Analistas, Administradores) debido a una configuración incorrecta del tiempo de expiración del token JWT o a una mala gestión del token en el cliente. |
| **R12** | Retrasos por curva de aprendizaje o baja disponibilidad del equipo | Demoras en la entrega de historias de usuario comprometidas en el Sprint debido a dificultades técnicas en la integración de nuevas librerías, ausencia de integrantes del equipo por causas académicas o personales, o subestimación de la complejidad de los requisitos. |

---

### Matriz RACI

> **R** = Responsable de ejecución | **A** = Aprobador/Accountable | **C** = Consultado | **I** = Informado

| Actividad de Gestión de Riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder |
|---------------------------------|--------------------|--------------------|----------------|-------------|
| 1. Identificar y documentar riesgos (R1–R12) | A | R | C | I |
| 2. Evaluar probabilidad e impacto de cada riesgo | C | A | R | I |
| 3. Priorizar riesgos en la Matriz de Impacto | A | C | R | I |
| 4. Definir estrategias de mitigación | A | C | R | I |
| 5. Asignar responsables de monitoreo por riesgo | A | R | C | I |
| 6. Monitorear riesgos activos en cada Sprint | I | R | C | A |
| 7. Activar plan de contingencia ante materialización | A | R | C | I |
| 8. Reportar estado de riesgos al cierre de cada Sprint | I | A | R | C |

---

### Estrategias de Mitigación

| Código Riesgo | Estrategia de Mitigación |
|---------------|--------------------------|
| **R1** | Documentar el procedimiento de reinicio del servidor. Configurar monitoreo de uptime (ej. UptimeRobot) con alertas automáticas al equipo. Establecer un proceso de despliegue en contenedores (Docker Compose ya configurado en el repositorio) para facilitar la restauración rápida del servicio. |
| **R2** | Implementar un mecanismo de reintento (`retry`) en el servicio de correo electrónico. Configurar un proveedor SMTP de respaldo alternativo en las variables de entorno. Añadir manejo de excepciones en el servicio de envío de correo para registrar errores en log sin interrumpir el flujo general de la aplicación. |
| **R3** | Utilizar el entorno Sandbox de Twilio para todas las pruebas de desarrollo, evitando consumo de cuota real. Implementar manejo de excepciones robusto en el servicio de Twilio que registre cada fallo en la bitácora (RF14) y alerte al administrador. Diseñar el motor de elegibilidad para encolar los envíos pendientes y reintentarlos de forma controlada. |
| **R4** | Garantizar que el archivo `.env` esté incluido en `.gitignore` (ya configurado). Realizar auditorías periódicas del historial de commits con herramientas como `git-secrets` o `truffleHog`. Usar variables de entorno gestionadas por el servidor de despliegue en producción, nunca archivos planos. Habilitar las alertas de seguridad de Dependabot en GitHub (ya activo desde Sprint 1). |
| **R5** | Implementar una rutina automatizada de backups de la base de datos antes del cierre de cada Sprint. Migrar a PostgreSQL en el entorno de producción (mayor resiliencia que SQLite). Prohibir la ejecución directa de comandos `DELETE` o `DROP` sin respaldo previo documentado. |
| **R6** | Optimizar las consultas ORM del motor de elegibilidad (RF12, RF13) mediante indexación de campos clave (`client_id`, `date`, `amount`). Revisar el plan de ejecución de las consultas con `EXPLAIN ANALYZE`. Implementar paginación en todos los endpoints de listado (RF07) para evitar la carga total de datos en una sola respuesta. |
| **R7** | Verificar que Django `CsrfViewMiddleware` esté habilitado en todos los formularios. Sanitizar y escapar todas las entradas del usuario en el backend antes de persistirlas. Aplicar los encabezados de seguridad HTTP recomendados (`Content-Security-Policy`, `X-Frame-Options`). Ejecutar análisis de seguridad periódico con `bandit` sobre el código Python. |
| **R8** | Mantener el archivo `.python-version` (Python 3.12) y el `requirements.txt` con versiones fijadas (`==`) en el repositorio (ya implementado desde Sprint 1). Documentar en el README el proceso obligatorio de activación del entorno virtual (`venv`) antes de cualquier ejecución. Estandarizar el entorno de ejecución mediante Docker para todos los miembros del equipo. |
| **R9** | Mantener las dependencias del hook de `pre-commit` actualizadas y sincronizadas entre todos los miembros. Documentar el comando de instalación del hook (`pre-commit install`) en el `README.md`. Ante un fallo del pipeline, designar al Tech Lead como responsable de diagnosticar y resolver el bloqueo en un plazo máximo de 24 horas. |
| **R10** | Centralizar todas las URLs base de la API en un único archivo de configuración del frontend (`config.js` o equivalente) para evitar URLs hardcodeadas dispersas. Activar y documentar la configuración de CORS en Django (`django-cors-headers`). Establecer un contrato de API (documentación de endpoints) al inicio de cada Sprint para alinear al equipo de Frontend y Backend antes del desarrollo. |
| **R11** | Revisar y documentar la configuración de expiración del token JWT (`ACCESS_TOKEN_LIFETIME`) en el archivo de settings. Implementar un mecanismo de `refresh token` con rotación automática en el frontend para renovar la sesión de forma transparente antes de la expiración. Añadir un manejador global de errores 401 en el frontend que redirija al login con un mensaje claro. |
| **R12** | Mantener un seguimiento semanal del avance de cada historia de usuario en el tablero del Sprint (GitHub Projects o equivalente). Establecer una política de alerta temprana: si una tarea supera el 70% del tiempo estimado sin completarse, se notifica al Scrum Master para ajustar el alcance o reasignar. Desglosar las historias de usuario complejas en subtareas accionables durante el Sprint Planning. |

 
---
 
### Matriz de Probabilidad e Impacto

| PROBABILIDAD \ IMPACTO | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | 🟩 | 🟨 | 🟧 | 🔴 | 🔴 |
| **Muy Probable** | 🟩 | 🟩 | 🟨 R8, R10, R12 | 🟨 | 🔴 |
| **Posible** | 🟩 | 🟩 R11 | 🟨 R2, R9 | 🟨 R3, R6 | 🟧 |
| **Poco Probable** | 🟩 | 🟩 | 🟩 | 🟨 R7 | 🟧 R1, R4 |
| **Raro** | 🟩 | 🟩 | 🟩 | 🟨 | 🟧 R5 |

| Emoji | Nivel |
|---|---|
| 🔴 | Riesgo Extremo |
| 🟧 | Riesgo Alto |
| 🟨 | Riesgo Moderado |
| 🟩 | Riesgo Bajo / Mínimo |
 
---
 
# Protocolo de Pruebas de Usabilidad
  ## Servimercadeo — Sistema de Gestión de Migración Prepago a Postpago
                                                                                                                   
  ## 1. Objetivo Principal                                                                                              
  Evaluar la usabilidad de la aplicación web de gestión de migración de clientes prepago a postpago para Servimercadeo,
  con el fin de garantizar una experiencia eficaz, eficiente y satisfactoria para los usuarios finales.

  ---

  ## 2. Metodología

  Se llevará a cabo una prueba con tres usuarios en la Universidad EAFIT. A cada participante se le asignarán tareas
  específicas dentro de la aplicación y se registrarán métricas de eficiencia y eficacia mediante cronómetro y software
  de grabación de pantalla.

  ### Equipos y Herramientas

  - Equipos con el sistema desplegado en entorno de pruebas (staging)
  - Teléfono móvil con WhatsApp activo (verificación de notificaciones automáticas)
  - Cronómetro
  - Software de grabación de pantalla (OBS Studio)
  - Formularios de consentimiento informado

  ---

  ## 3. Logística de la Prueba

  - **Lugar:** Universidad EAFIT
  - **Fecha:** Por definir
  - **Duración:** Por definir

  ### Roles y Responsabilidades

  - **Por definir**

  ---

  ## 4. Muestra

  - **1 Administrador:** Responsable de la gestión global del sistema (usuarios, bitácora, configuración de reglas).
  - **1 Analista:** Usuario operativo encargado de consultar, segmentar y gestionar registros de clientes.
  - **1 Asesor:** Usuario con acceso limitado a la consulta de información de clientes.

  ---

  ## 5. Flujo de Actividades de una Sesión

  1. **Preparación del equipo y revisión técnica.**
  2. **Contextualización del usuario:**
     - Explicación del propósito del estudio.
     - Instrucciones generales sobre la prueba.
  3. **Firma del consentimiento informado.**
  4. **Ejecución de la sesión:**
     - Asignación de tareas.
     - Observación y registro de métricas.
     - Aplicación de preguntas durante y después de la prueba.
  5. **Aplicación del cuestionario SUS.**
  6. **Agradecimiento y cierre.**

  ---

  ## 6. Hipótesis, Tareas y Preguntas


  ### Hipótesis #1: Filtrado de clientes por criterios de negocio (RF 07 — Analista)

  *Si los controles de filtrado son visibles y sus etiquetas son descriptivas, los Analistas podrán segmentar la base de
   clientes por gasto promedio y frecuencia de recarga sin asistencia y en menos de 90 segundos.*

  #### Preguntas Previas

  1. ¿Cómo identifica actualmente qué clientes tienen mayor potencial de migración a postpago?
  2. ¿Qué criterios considera más relevantes para segmentar un cliente?

  #### Tarea #1

  **Escenario:** Debes preparar una lista de clientes con potencial de migración para la campaña de esta semana.

  **Instrucción:** Filtra la lista de clientes para mostrar únicamente aquellos con un gasto promedio entre $30.000 y
  $60.000 y con frecuencia de recarga semanal.

  #### Preguntas Posteriores

  1. ¿Encontró fácilmente los controles de filtrado?
  2. ¿Los resultados mostrados coincidían con lo que esperaba obtener?

  #### Criterios de Evaluación

  - *2 de 3 usuarios completan la tarea correctamente.*
  - *2 de 3 usuarios la completan en menos de 90 segundos.*

  ---

  ### Hipótesis #2: Eliminación segura de registros con confirmación (RF 09 — Administrador)

  *Si el modal de confirmación presenta un mensaje claro sobre las consecuencias de la eliminación, los Administradores
  comprenderán que es un paso de seguridad obligatorio y no intentarán omitirlo.*

  #### Preguntas Previas

  1. ¿Con qué frecuencia necesita eliminar registros en sistemas que usa habitualmente?
  2. ¿Qué información esperaría ver antes de confirmar la eliminación de un registro?

  #### Tarea #2

  **Escenario:** El cliente de prueba ya fue migrado exitosamente y su registro debe depurarse del sistema.

  **Instrucción:** Elimina el registro del cliente "Cliente Prueba 01" del sistema.

  #### Preguntas Posteriores

  1. ¿El mensaje de confirmación fue claro sobre lo que iba a ocurrir?
  2. ¿Consideró el paso de confirmación necesario o un obstáculo?

  #### Criterios de Evaluación

  - *3 de 3 usuarios leen el modal antes de confirmar la eliminación.*
  - *0 de 3 usuarios intentan omitir el paso de confirmación.*

  ---

  ### Hipótesis #3: Recuperación autónoma de contraseña (RF 03 — Todos los roles)

  *Si el flujo de recuperación de contraseña es lineal y los mensajes en cada paso son claros, los usuarios podrán
  completarlo de forma completamente autónoma en menos de 2 minutos.*

  #### Preguntas Previas

  1. ¿Ha tenido que recuperar una contraseña en alguna aplicación anteriormente?
  2. ¿Cómo fue esa experiencia? ¿Qué dificultades encontró?

  #### Tarea #3

  **Escenario:** Olvidaste tu contraseña y necesitas recuperar el acceso al sistema antes de una reunión importante.

  **Instrucción:** Cierra la sesión actual y recupera el acceso a tu cuenta usando la opción de recuperación de
  contraseña con el correo `usuario.prueba@servimercadeo.com`.

  #### Preguntas Posteriores

  1. ¿En algún momento no supo qué hacer a continuación?
  2. ¿Los mensajes del sistema fueron suficientemente claros en cada paso del proceso?

  #### Criterios de Evaluación

  - *2 de 3 usuarios completan el flujo sin asistencia del moderador.*
  - *2 de 3 usuarios lo completan en menos de 2 minutos.*

  ---

  ### Hipótesis #4: Comprensión del listado de clientes elegibles (RF 13 — Analista)

  > **Actualización (reunión con cliente - Sprint 2):** El criterio de elegibilidad fue ajustado. Un cliente es elegible **exclusivamente** si lleva **más de 60 días** con la línea activa (antigüedad desde `activation_date`). El gasto mensual y la frecuencia de recargas ya no determinan la elegibilidad.

  *Si la vista de clientes elegibles presenta de forma clara el estado y el criterio de antigüedad, los Analistas
  podrán identificar el listado y comprender la razón de elegibilidad sin necesitar navegar por más de 2 secciones.*

  #### Preguntas Previas

  1. ¿Qué información necesitaría ver para decidir si un cliente es candidato a migración?
  2. ¿Cómo tomaría esa decisión hoy sin el apoyo del sistema?

  #### Tarea #4

  **Escenario:** Debes contactar esta semana a los clientes que el sistema ha identificado automáticamente como
  candidatos a migración.

  **Instrucción:** Encuentra el listado de clientes marcados como "Elegibles" y verifica cuántos de ellos llevan más de 60 días con la línea activa según su fecha de activación.

  #### Preguntas Posteriores

  1. ¿La información presentada fue suficiente para tomar una decisión comercial?
  2. ¿Fue claro por qué cada cliente aparece como elegible?

  #### Criterios de Evaluación

  - *2 de 3 usuarios encuentran la sección sin asistencia.*
  - *2 de 3 usuarios comprenden el criterio de elegibilidad sin explicación adicional del moderador.*

  ---

  ### Hipótesis #5: Localización de registros en la bitácora de auditoría (RF 14 — Administrador)

  *Si la sección de bitácora es accesible desde el menú principal y los registros presentan la información de forma
  estructurada, los Administradores podrán localizar una operación crítica específica en menos de 60 segundos.*

  #### Preguntas Previas

  1. ¿Ha necesitado alguna vez rastrear quién realizó un cambio en un sistema?
  2. ¿Qué información esperaría encontrar en un registro de auditoría?

  #### Tarea #5

  **Escenario:** Tu supervisor te pide verificar que la eliminación del cliente realizada en la tarea anterior quedó
  correctamente registrada en el sistema.

  **Instrucción:** Encuentra en la bitácora el registro de la eliminación que realizaste y verifica que contiene:
  usuario, acción ejecutada, fecha y estado antes/después del dato.

  #### Preguntas Posteriores

  1. ¿Fue intuitivo encontrar la sección de bitácora desde el menú?
  2. ¿La información del registro fue comprensible sin necesitar explicación previa?

  #### Criterios de Evaluación

  - *2 de 3 usuarios encuentran la bitácora en máximo 2 clics desde el menú principal.*
  - *2 de 3 usuarios localizan el registro específico en menos de 60 segundos.*

  ---

  ### Hipótesis #6: Retroalimentación visual al actualizar el perfil (RF 04 — Todos los roles)

  *Si el formulario de edición de perfil proporciona retroalimentación visual inmediata tras guardar los cambios, los
  usuarios percibirán que la actualización fue exitosa sin necesitar recargar la página manualmente.*

  #### Preguntas Previas

  1. ¿Qué esperaría ver en una aplicación después de guardar cambios en su perfil?

  #### Tarea #6

  **Escenario:** Cambiaste recientemente de número de teléfono y necesitas actualizar tu información de contacto en el
  sistema.

  **Instrucción:** Actualiza tu nombre a "Usuario Prueba Actualizado" y tu número de teléfono a `3001234567` en la
  sección de perfil.

  #### Preguntas Posteriores

  1. ¿Fue evidente que los cambios se guardaron correctamente?
  2. ¿Recibiste alguna confirmación visual clara de que la operación fue exitosa?

  #### Criterios de Evaluación

  - *3 de 3 usuarios identifican la confirmación visual sin necesidad de recargar la página.*
  - *0 de 3 usuarios recargan la página manualmente para verificar el cambio.*

  ---

  ## 7. Cuestionario SUS *(System Usability Scale)* — Posterior a la prueba

  Los participantes calificarán cada afirmación en una escala de **1** (Totalmente en desacuerdo) a **5** (Totalmente de
   acuerdo):

  1. Me gustaría usar esta aplicación con frecuencia.
  2. Encontré la aplicación innecesariamente compleja. *(Inversa)*
  3. Consideré que la aplicación era fácil de usar.
  4. Necesité ayuda de alguien para usar la aplicación. *(Inversa)*
  5. Las funciones de la aplicación estaban bien integradas.
  6. Me pareció que la aplicación tenía demasiada inconsistencia. *(Inversa)*
  7. Aprendí a usar la aplicación rápidamente.
  8. Encontré la aplicación engorrosa de usar. *(Inversa)*
  9. Me sentí seguro usando la aplicación.
  10. Necesité aprender muchas cosas nuevas antes de poder usar la aplicación. *(Inversa)*
 
---
 
## Pruebas Automáticas de Software
 
### Estrategia de Pruebas
 
| Funcionalidad | Tipo de Prueba | Justificación |
  |---|---|---|
  | RF 03 – Recuperación de contraseña: CP 1.1 (Envío de enlace exitoso) | Prueba de Integración | Verifica el flujo completo de generación del token temporal y envío del correo de recuperación ante un correo válido registrado |
  | RF 03 – Recuperación de contraseña: CP 1.2 (Correo no registrado) | Prueba Unitaria | Valida que el sistema no revela si el correo existe o no, protegiendo información sensible ante usuarios no registrados |
  | RF 03 – Recuperación de contraseña: CP 2.1 (Enlace invalidado tras uso) | Prueba de Integración | Comprueba que el token de recuperación queda inutilizable una vez fue empleado para cambiar la contraseña |
  | RF 04 – Actualización de perfil: CP 1.1 (Actualización exitosa) | Prueba de Integración | Verifica que el endpoint `PATCH /api/users/profile` procesa y persiste correctamente los nuevos datos del usuario autenticado |
  | RF 04 – Actualización de perfil: CP 1.2 (Formato de campo inválido) | Prueba Unitaria | Valida que las reglas de validación rechazan correctamente campos con formato erróneo (ej. teléfono con letras o menos de 10 dígitos) |
  | RF 04 – Actualización de perfil: CP 2.1 (Reflejo inmediato en la UI) | Prueba E2E | Verifica que los cambios del perfil se actualizan en tiempo real en la interfaz sin necesidad de recargar la página manualmente |
  | RF 07 – Consulta de clientes con filtros: CP 1.1 (Filtrado estricto por gasto y frecuencia) | Prueba de Integración | Comprueba que el sistema retorna únicamente los clientes que cumplen simultáneamente todos los parámetros de filtro aplicados |
  | RF 07 – Consulta de clientes con filtros: CP 1.2 (Sin resultados coincidentes) | Prueba Unitaria | Verifica que ante filtros sin coincidencias, el sistema devuelve una lista vacía o mensaje adecuado sin retornar registros parciales |
  | RF 09 – Eliminación de registros: CP 1.1 (Modal de confirmación antes de eliminar) | Prueba E2E | Verifica que el sistema siempre presenta el diálogo de confirmación antes de ejecutar cualquier eliminación de registro |
  | RF 09 – Eliminación de registros: CP 1.2 (Cancelación desde modal) | Prueba E2E | Valida que al cancelar el modal de confirmación, el registro permanece completamente intacto en la base de datos |
  | RF 09 – Eliminación de registros: CP 2.1 (Bloqueo por dependencias activas) | Prueba de Integración | Comprueba que el backend rechaza la eliminación de un cliente que tiene procesos de migración pendientes activos |
  | RF 12 – Cálculo de gasto promedio: CP 1.1 (Recálculo tras nueva recarga) | Prueba Unitaria | Verifica que la lógica matemática del promedio se actualiza correctamente al incorporar una nueva recarga al historial existente |
  | RF 12 – Cálculo de gasto promedio: CP 1.2 (Primera recarga – historial vacío) | Prueba Unitaria | Valida que el sistema calcula el gasto promedio sin errores cuando el cliente tiene un único registro, evitando divisiones por cero |
  | RF 13 – Identificación de clientes elegibles: CP 1.1 (Cliente marcado como elegible) | Prueba Unitaria | Comprueba que el motor de reglas asigna el estado "Elegible" únicamente a clientes con antigüedad >= 60 días desde su activation_date |
  | RF 13 – Identificación de clientes elegibles: CP 1.2 (Cliente no elegible por antigüedad insuficiente) | Prueba Unitaria | Verifica que el motor de reglas no marca como elegible a un cliente cuya antigüedad es menor a 60 días desde su activation_date |
  | RF 14 – Bitácora de operaciones críticas: CP 1.1 (Registro generado tras operación crítica) | Prueba de Integración | Verifica que al ejecutar una operación crítica (eliminación o modificación de regla), se genera automáticamente un registro completo en la bitácora |
  | RF 14 – Bitácora de operaciones críticas: CP 1.2 (Intento de modificar registro de auditoría) | Prueba Unitaria | Valida que la API rechaza con error cualquier intento de edición o borrado sobre un registro existente en la bitácora, garantizando su inmutabilidad |
  | RF 15 – Envío automático de ofertas: CP 1.1 (Envío al marcarse cliente como elegible) | Prueba de Integración | Verifica que el disparador automático invoca el SDK de Twilio y envía la oferta al número del cliente en formato E.164 al pasar a estado "Elegible" |
  | RF 15 – Envío automático de ofertas: CP 1.2 (Número con formato inválido) | Prueba Unitaria | Comprueba que el sistema omite el envío y registra el error cuando el número del cliente no puede formatearse a E.164, sin interrumpir los demás envíos |
  | RF 15 – Envío automático de ofertas: CP 2.1 (Registro en bitácora tras envío exitoso) | Prueba de Integración | Valida que tras la confirmación de Twilio, se genera el registro en la bitácora con el canal, cliente, fecha y estado "Enviado exitosamente" |
 
 ---
  ## Reporte de Errores

  > Esta sección documenta los errores encontrados durante la ejecución de las pruebas automatizadas del Sprint 2,
  incluyendo su clasificación, estado y resolución.

  > **Ejecución:** 2026-04-20 — `python manage.py test tests.sprint2 --verbosity=2`
  > **Resultado global:** 85 pruebas ejecutadas ✅ | 1 error de importación ❌ | 25 pruebas bloqueadas ⛔

  ---

  ### Resumen Ejecutivo

  | Métrica | Valor |
  |---|---|
  | Total de errores encontrados | 1 |
  | Errores críticos | 0 |
  | Errores mayores | 1 |
  | Errores menores | 0 |
  | Errores resueltos | 0 |
  | Errores pendientes | 1 |
  | Fecha de último reporte | 2026-04-20 |

  ---

  ### Clasificación de Errores

  | ID | RF Relacionado | Tipo de Prueba | Descripción | Severidad | Estado | Responsable | Fecha Detección | Fecha Resolución |
  |---|---|---|---|---|---|---|---|---|
  | ERR-001 | RF-15 | Integración / Unitaria | `SyntaxError` en línea 397 de `test_rf15_automatic_offers.py` — comillas escapadas inválidas fuera de string. Bloquea la importación del módulo completo (25 pruebas sin ejecutar). | Mayor | Abierto | @juanda151005 | 2026-04-20 | — |

  ---

  ### Detalle de Errores

  #### ERR-001 — SyntaxError: comillas escapadas inválidas en `test_rf15_automatic_offers.py`

  **RF Relacionado:** RF-15 — Envío automático de ofertas por WhatsApp/SMS
  **Tipo de Prueba:** Integración (y Unitaria — el error bloquea todo el módulo)
  **Severidad:** Mayor
  **Estado:** Abierto
  **Responsable:** @juanda151005
  **Fecha de Detección:** 2026-04-20
  **Fecha de Resolución:** —

  **Descripción del Error:**
  El archivo `tests/sprint2/test_rf15_automatic_offers.py` no puede ser importado por el runner de Django debido a un `SyntaxError` en la línea 397. El uso de `resultado[\"success\"]` (comillas escapadas con `\"`) fuera de un literal de cadena es sintaxis inválida en Python, lo que impide que las 25 pruebas del módulo RF-15 sean descubiertas y ejecutadas.

  **Comportamiento Esperado:**
  El módulo `test_rf15_automatic_offers` debe importarse correctamente y las 25 pruebas definidas en él deben ejecutarse. La aserción en cuestión debe verificar que el campo `"success"` del diccionario `resultado` sea `True`.

  **Comportamiento Actual:**
  El runner de Django lanza un `ImportError` al intentar cargar el módulo. Ninguna de las 25 pruebas de RF-15 es ejecutada. El resumen final reporta `FAILED (errors=1)` aunque las 85 pruebas de los demás módulos (RF-03 a RF-14) pasan exitosamente.

  **Evidencia / Log de Error:**
  ```
  ERROR: tests.sprint2.test_rf15_automatic_offers (unittest.loader._FailedTest.tests.sprint2.test_rf15_automatic_offers)
  ----------------------------------------------------------------------
  ImportError: Failed to import test module: tests.sprint2.test_rf15_automatic_offers
  Traceback (most recent call last):
    File "...\unittest\loader.py", line 396, in _find_test_path
      module = self._get_module_from_name(name)
    File "...\unittest\loader.py", line 339, in _get_module_from_name
      __import__(name)
    File "...\tests\sprint2\test_rf15_automatic_offers.py", line 397
      self.assertTrue(resultado[\"success\"])
                                 ^
  SyntaxError: unexpected character after line continuation character

  ----------------------------------------------------------------------
  Ran 85 tests in 19.762s

  FAILED (errors=1)
  ```

  **Causa Raíz:**
  En la línea 397 se escribió `resultado[\"success\"]` usando barras invertidas de escape, que son válidas dentro de un string Python pero no en código fuente directo. Python interpreta el `\` como operador de continuación de línea dentro de corchetes y al encontrar `"` a continuación lanza `SyntaxError: unexpected character after line continuation character`. La corrección es eliminar las barras: `resultado["success"]`.

  **Línea afectada:**
  ```python
  # ANTES (línea 397 — incorrecto):
  self.assertTrue(resultado[\"success\"])

  # DESPUÉS (correcto):
  self.assertTrue(resultado["success"])
  ```

  **Solución Aplicada:**
  *(Pendiente)* Reemplazar `resultado[\"success\"]` por `resultado["success"]` en la línea 397 de `tests/sprint2/test_rf15_automatic_offers.py`.

  **Prueba de Regresión:**
  - [ ] Se ejecutó la prueba nuevamente tras el fix y pasó correctamente.
---
## Reportes de trabajo y reuniones semanales — Sprint 2
---
<img width="1600" height="783" alt="image" src="https://github.com/user-attachments/assets/a4ef9d00-dbfa-40b1-85f1-9c5371b5123b" />
---
<img width="1600" height="810" alt="image" src="https://github.com/user-attachments/assets/dca96262-41a3-484a-821f-65bc64014029" />
---
<img width="1257" height="772" alt="image" src="https://github.com/user-attachments/assets/009f3d49-777e-4061-9b07-517b56ca49aa" />
---
<img width="614" height="488" alt="image" src="https://github.com/user-attachments/assets/409f1543-5a42-424d-b6c3-d0046eb2bc32" />

---
**Período:** 17 de marzo – 21 de abril de 2026

---

### Semana 1: Planificación y Definición de Estructuras
*17 de marzo – 24 de marzo*

### Progreso General

Tras la entrega del Sprint 1, el equipo inició la fase de refinamiento del backlog para el Sprint 2. Se priorizó la configuración de los modelos de datos necesarios para el cálculo de elegibilidad y la gestión extendida de usuarios. Se establecieron los lineamientos técnicos para las tareas de **Recuperación de contraseña (RF 03)** y **Actualización de perfil (RF 04)**, asegurando que los nuevos flujos no comprometan la seguridad basada en JWT establecida previamente. Asimismo, se empezó con la revisión inicial para los servicios de Twilio **(RF 15)**.

### Resumen de Reunión Grupal

En la sesión de sincronización semanal, el equipo definió la arquitectura de la lógica de negocio para el motor de elegibilidad. Se acordó que el **RF 07 (Consulta de clientes)**, al estar en estado *Done*, servirá como punto de partida para las pruebas de los nuevos desarrollos. Se asignaron las responsabilidades de los modelos de bitácora **(RF 14)** para asegurar que cada acción en los nuevos módulos sea trazable desde su implementación.

---

### Semana 2: Gestión de Usuarios e Integridad de Datos
*24 de marzo – 31 de marzo*

### Progreso General

Durante esta semana, el desarrollo se concentró en los módulos de administración de usuarios. Se implementaron los servicios para el **RF 03** y **RF 04**, permitiendo la gestión autónoma de cuentas por parte de los operadores del sistema. Paralelamente, se inició el desarrollo del **RF 09**, estableciendo las validaciones necesarias para la eliminación segura de registros de clientes, garantizando que no existan inconsistencias en la base de datos antes de proceder con borrados críticos.

### Resumen de Reunión Grupal

La reunión se centró en la validación de seguridad de los nuevos endpoints. Se discutió la importancia de las reglas de negocio para el **RF 09**, decidiendo que ninguna eliminación podrá realizarse si el cliente tiene registros activos en procesos de migración pendientes. Se establecieron los parámetros de configuración para el entorno de desarrollo con las variables de Twilio.

---

### Semana 3: Implementación del Motor de Inteligencia
*31 de marzo – 7 de abril*

### Progreso General

El enfoque de la semana fue el desarrollo del "cerebro" del sistema: el **RF 12 (Cálculo de gasto promedio)** y el **RF 13 (Identificación de clientes elegibles)**. Se implementó el motor de elegibilidad basado en **antigüedad del cliente**: un cliente es elegible únicamente si lleva **60 días o más** con la línea activa (calculado desde `activation_date`). También se desarrollaron las funciones de agregación de RF 12 para calcular el gasto promedio mensual como métrica informativa. Este avance habilita la lógica necesaria para que el sistema identifique automáticamente a quién se le deben dirigir las comunicaciones comerciales.

### Resumen de Reunión Grupal

Se llevó a cabo una sesión de **Code Review** para optimizar las consultas a la base de datos en el **RF 12**. 

---

### Semana 4: Automatización de Comunicaciones y Auditoría
*7 de abril – 14 de abril*

### Progreso General

Con el motor de elegibilidad en fase de pruebas, se procedió a la implementación del **RF 15** utilizando el SDK de Twilio. Se desarrollaron los servicios para el envío de mensajes vía WhatsApp y SMS, integrando plantillas dinámicas que capturan el nombre del cliente y el plan sugerido. Simultáneamente, se avanzó en el **RF 14**, creando la estructura de la bitácora para registrar automáticamente el éxito o fracaso de cada notificación enviada.

### Resumen de Reunión Grupal

La reunión semanal se enfocó en la integración del **RF 15** con el **RF 14**. Se definió qué eventos específicos deben disparar un registro en la bitácora para cumplir con los estándares de auditoría exigidos. El equipo realizó pruebas de integración exitosas en el **Sandbox de Twilio**, validando la recepción de ofertas en dispositivos de prueba con base en los perfiles elegibles identificados en la semana anterior.

---

### Semana 5: Aseguramiento de Calidad y Cierre de Sprint
*14 de abril – 21 de abril*

### Progreso General

La semana final del sprint se dedicó al control de calidad (QA) y la corrección de errores menores identificados en las pruebas integrales. Se verificó que todos los requisitos funcionales (**RF 03, 04, 09, 12, 13, 14 y 15**) cumplieran con los criterios de aceptación definidos en las historias de usuario.

### Resumen de Reunión Grupal

En la última sesión presencial antes de la entrega, el equipo realizó un simulacro de sustentación. Se revisó que la Wiki estuviera completamente actualizada con los reportes de pruebas y las evidencias de cumplimiento de cada RF. Se dio por cerrado el ciclo de desarrollo del Sprint 2, confirmando que la plataforma ya es capaz de gestionar usuarios, analizar datos de consumo y contactar clientes automáticamente de manera segura.

--- 

## Desarrollo de Código – MVP v2
 
### Historias de Usuario Comprometidas para el Sprint 2
 
  | ID | Historia de Usuario | Estado |
  |---|---|---|
  | RF-03 | Recuperación de contraseña | ✅ Completada |
  | RF-04 | Actualización de perfil de usuario | ✅ Completada |
  | RF-07 | Consulta de clientes con filtros de negocio | ✅ Completada |
  | RF-09 | Eliminación de registros con validación previa | ✅ Completada |
  | RF-12 | Cálculo de gasto promedio | ✅ Completada |
  | RF-13 | Identificación de clientes elegibles | ✅ Completada |
  | RF-14 | Bitácora de operaciones críticas | ✅ Completada |
  | RF-15 | Envío automático de ofertas (WhatsApp/SMS) | ✅ Completada |
 
### Repositorio
 
  - **URL del repositorio:** `https://github.com/juanda151005/Proyecto-integrador-2`
  - **Branch principal del Sprint:** `main`
 