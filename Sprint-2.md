 ## Segunda Versión del Caso de Negocio
 
### 4. Finanzas
 
#### Presupuesto Pre-Operación
 
| Rubros | Unidad | Costo Unitario | Cantidad | Subtotal |
|---|---|---|---|---|
| Personal | | | | |
| Equipos | | | | |
| Licencias | | | | |
| Activos Digitales | | | | |
| Transporte | | | | |
| Registro de Propiedad Intelectual | | | | |
| Publicidad | | | | |
| **TOTAL** | | | | |
 
---
 
#### Presupuesto de la Operación
 
##### Costos Fijos
> Costos que se mantienen independientes del número de productos o clientes. Valor aproximado mensual.
 
| Rubro | Valor Mensual |
|---|---|
| | |
| | |
 
##### Costos Variables
> Costos asociados a la cantidad de productos o clientes.
 
| Rubro | Valor por Unidad o Cliente |
|---|---|
| | |
| | |
 
---
 
### 5. Riesgos
 
#### Inventario de Riesgos
 
| Código | Riesgo | Descripción |
|---|---|---|
| R1 | | |
| R2 | | |
| R3 | | |
 
---
 
#### Matriz de Probabilidad e Impacto
 
| Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | Riesgo Bajo | Riesgo Moderado | Riesgo Alto | Riesgo Extremo | Riesgo Extremo |
| **Muy Probable** | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Moderado | Riesgo Extremo |
| **Posible** | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Moderado | Riesgo Alto |
| **Poco Probable** | Riesgo Mínimo | Riesgo Bajo | Riesgo Bajo | Riesgo Moderado | Riesgo Alto |
| **Raro** | Riesgo Mínimo | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Alto |
 
> Ubicar cada riesgo del inventario en la celda correspondiente según su probabilidad e impacto estimados.
 
---
 
#### Matriz RACI
 
| Actividad de Gestión de Riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder |
|---|---|---|---|---|
| 1. Identificar riesgos | A | R | C | I |
| 2. | | | | |
| 3. | | | | |
 
---
 
#### Estrategias de Mitigación
 
| Código Riesgo | Estrategia de Mitigación |
|---|---|
| R1 | |
| R2 | |
| R3 | |
 
---
 
## Protocolo de Pruebas de Usabilidad
 
> ⚠️ Solo se planean las pruebas en este Sprint. La ejecución se realizará en el Sprint 3.
 
### Tareas
 
| # | Tarea | ¿Es comprensible? | ¿Representa un objetivo real del usuario? |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
 
### Hipótesis y Preguntas de Investigación
 
| # | Hipótesis | Pregunta de Investigación | Criterio de Evaluación |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
 
---
 
## Pruebas Automáticas de Software
 
### Estrategia de Pruebas
 
| Funcionalidad | Tipo de Prueba | Justificación |
  |---|---|---|
  | RF 03 – Recuperación de contraseña: CP 1.1 (Envío de enlace exitoso) | Prueba de Integración | Verifica el flujo
  completo de generación del token temporal y envío del correo de recuperación ante un correo válido registrado |
  | RF 03 – Recuperación de contraseña: CP 1.2 (Correo no registrado) | Prueba Unitaria | Valida que el sistema no
  revela si el correo existe o no, protegiendo información sensible ante usuarios no registrados |
  | RF 03 – Recuperación de contraseña: CP 2.1 (Enlace invalidado tras uso) | Prueba de Integración | Comprueba que el
  token de recuperación queda inutilizable una vez fue empleado para cambiar la contraseña |
  | RF 04 – Actualización de perfil: CP 1.1 (Actualización exitosa) | Prueba de Integración | Verifica que el endpoint
  `PATCH /api/users/profile` procesa y persiste correctamente los nuevos datos del usuario autenticado |
  | RF 04 – Actualización de perfil: CP 1.2 (Formato de campo inválido) | Prueba Unitaria | Valida que las reglas de
  validación rechazan correctamente campos con formato erróneo (ej. teléfono con letras o menos de 10 dígitos) |
  | RF 04 – Actualización de perfil: CP 2.1 (Reflejo inmediato en la UI) | Prueba E2E | Verifica que los cambios del
  perfil se actualizan en tiempo real en la interfaz sin necesidad de recargar la página manualmente |
  | RF 07 – Consulta de clientes con filtros: CP 1.1 (Filtrado estricto por gasto y frecuencia) | Prueba de Integración
  | Comprueba que el sistema retorna únicamente los clientes que cumplen simultáneamente todos los parámetros de filtro
  aplicados |
  | RF 07 – Consulta de clientes con filtros: CP 1.2 (Sin resultados coincidentes) | Prueba Unitaria | Verifica que ante
   filtros sin coincidencias, el sistema devuelve una lista vacía o mensaje adecuado sin retornar registros parciales |
  | RF 09 – Eliminación de registros: CP 1.1 (Modal de confirmación antes de eliminar) | Prueba E2E | Verifica que el
  sistema siempre presenta el diálogo de confirmación antes de ejecutar cualquier eliminación de registro |
  | RF 09 – Eliminación de registros: CP 1.2 (Cancelación desde modal) | Prueba E2E | Valida que al cancelar el modal de
   confirmación, el registro permanece completamente intacto en la base de datos |
  | RF 09 – Eliminación de registros: CP 2.1 (Bloqueo por dependencias activas) | Prueba de Integración | Comprueba que
  el backend rechaza la eliminación de un cliente que tiene procesos de migración pendientes activos |
  | RF 12 – Cálculo de gasto promedio: CP 1.1 (Recálculo tras nueva recarga) | Prueba Unitaria | Verifica que la lógica
  matemática del promedio se actualiza correctamente al incorporar una nueva recarga al historial existente |
  | RF 12 – Cálculo de gasto promedio: CP 1.2 (Primera recarga – historial vacío) | Prueba Unitaria | Valida que el
  sistema calcula el gasto promedio sin errores cuando el cliente tiene un único registro, evitando divisiones por cero
  |
  | RF 13 – Identificación de clientes elegibles: CP 1.1 (Cliente marcado como elegible) | Prueba Unitaria | Comprueba
  que el motor de reglas asigna el estado "Elegible" únicamente a clientes que superan todos los umbrales configurados |
  | RF 13 – Identificación de clientes elegibles: CP 1.2 (Cliente no elegible por criterio parcial) | Prueba Unitaria |
  Verifica que el motor de reglas no marca como elegible a un cliente que cumple solo uno de los criterios configurados
  (ej. supera gasto pero no frecuencia) |
  | RF 14 – Bitácora de operaciones críticas: CP 1.1 (Registro generado tras operación crítica) | Prueba de Integración
  | Verifica que al ejecutar una operación crítica (eliminación o modificación de regla), se genera automáticamente un
  registro completo en la bitácora |
  | RF 14 – Bitácora de operaciones críticas: CP 1.2 (Intento de modificar registro de auditoría) | Prueba Unitaria |
  Valida que la API rechaza con error cualquier intento de edición o borrado sobre un registro existente en la bitácora,
   garantizando su inmutabilidad |
  | RF 15 – Envío automático de ofertas: CP 1.1 (Envío al marcarse cliente como elegible) | Prueba de Integración |
  Verifica que el disparador automático invoca el SDK de Twilio y envía la oferta al número del cliente en formato E.164
   al pasar a estado "Elegible" |
  | RF 15 – Envío automático de ofertas: CP 1.2 (Número con formato inválido) | Prueba Unitaria | Comprueba que el
  sistema omite el envío y registra el error cuando el número del cliente no puede formatearse a E.164, sin interrumpir
  los demás envíos |
  | RF 15 – Envío automático de ofertas: CP 2.1 (Registro en bitácora tras envío exitoso) | Prueba de Integración |
  Valida que tras la confirmación de Twilio, se genera el registro en la bitácora con el canal, cliente, fecha y estado
  "Enviado exitosamente" |
 
> - Cada funcionalidad entregada debe estar cubierta por **al menos dos pruebas automáticas**: una para el *happy path* y otra para un flujo alternativo.
> - Las pruebas automáticas complementan (no reemplazan) las pruebas manuales.
 
### Extras
- [ ] Corregir elementos detectados en el Sprint 1 por herramientas de análisis estático de código.
- [ ] Ejecutar pruebas automáticas en cada Pull Request (bloquear merge si fallan).
- [ ] Llevar control sobre el coverage del código.
 
---
## Reportes de trabajo y reuniones semanales — Sprint 2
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

El enfoque de la semana fue el desarrollo del "cerebro" del sistema: el **RF 12 (Cálculo de gasto promedio)** y el **RF 13 (Identificación de clientes elegibles)**. Se desarrollaron las funciones de agregación para procesar el historial de recargas y determinar patrones de consumo. Este avance es fundamental, ya que habilita la lógica necesaria para que el sistema identifique automáticamente a quién se le deben dirigir las comunicaciones comerciales.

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
| HU-01 | | ⬜ Pendiente / ✅ Completada |
| HU-02 | | |
 
### Repositorio
 
- **URL del repositorio:** `[enlace aquí]`
- **Branch principal del Sprint:** `[nombre del branch]`
 