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
| | | |
| | | |
| | | |
 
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

Tras la entrega exitosa del Sprint 1, el equipo inició la fase de refinamiento del backlog para el Sprint 2. Se priorizó la configuración de los modelos de datos necesarios para el cálculo de elegibilidad y la gestión extendida de usuarios. Se establecieron los lineamientos técnicos para las tareas de **Recuperación de contraseña (RF 03)** y **Actualización de perfil (RF 04)**, asegurando que los nuevos flujos no comprometan la seguridad basada en JWT establecida previamente. Asimismo, se realizó la documentación técnica inicial para los servicios de Twilio **(RF 15)**.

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

Se llevó a cabo una sesión de **Code Review** para optimizar las consultas a la base de datos en el **RF 12**. El equipo decidió desacoplar la lógica de cálculo de la vista principal para mejorar el rendimiento. Se coordinó con el área de documentación la actualización de los diagramas de secuencia que explican el flujo desde que un dato es cargado hasta que el cliente es marcado como elegible.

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

La semana final del sprint se dedicó al control de calidad (QA) y la corrección de errores menores identificados en las pruebas integrales. Se verificó que todos los requisitos funcionales (**RF 03, 04, 09, 12, 13, 14 y 15**) cumplieran con los criterios de aceptación definidos en las historias de usuario. Se finalizó la documentación técnica de las API y se actualizaron los manuales de configuración para la entrega final del 21 de abril.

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
 