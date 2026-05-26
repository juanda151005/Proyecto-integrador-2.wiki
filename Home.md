# Sprint 3 — Entrega Final

> **Sprint Goal:** Concluir y pulir la implementación del MVP de SmartMigration, validar la solución con usuarios reales, desplegarla en nube pública y documentarla para su entrega al cliente.

**Período:** [Fecha inicio] – [Fecha fin]  
**Equipo:**
- Santiago Sabogal Lozano — Project Leader & Analista
- Juan David Velásquez Restrepo — Backend Developer
- Esteban Salazar Orozco — UX/UI Designer
- Emmanuel Castañeda Cano — Business Analyst
- Jean Paul Gillot Gallego — Documentation & QA

---

## Tabla de Contenidos

1. [Caso de Negocio — Sección 6: Viabilidad](#caso-de-negocio--sección-6-viabilidad)
2. [Resultados Pruebas de Usabilidad](#resultados-pruebas-de-usabilidad)
3. [Manual de Usuario](#manual-de-usuario)
4. [Despliegue de la Aplicación](#despliegue-de-la-aplicación)
5. [Desarrollo Sprint 3](#desarrollo-sprint-3)
6. [Pruebas Automáticas](#pruebas-automáticas)
7. [Ceremonias Ágiles](#ceremonias-ágiles)

---

# Caso de Negocio — Sección 6: Viabilidad

## 6.1 Análisis de Viabilidad

### Viabilidad Técnica

SmartMigration está construido sobre Django REST Framework, una tecnología madura y ampliamente soportada, con MySQL como motor de base de datos relacional. El sistema implementa autenticación JWT con RBAC, procesamiento de archivos CSV/Excel para carga masiva de clientes, y un motor de evaluación de elegibilidad basado en antigüedad de línea (≥ 60 días). Todos estos componentes fueron implementados, probados e integrados exitosamente durante los tres sprints del proyecto.

El despliegue en [nombre de la nube] demuestra que la arquitectura es compatible con entornos de producción reales y puede escalar según la demanda de [nombre empresa].

| Criterio Técnico | Estado | Observación |
|---|---|---|
| Backend Django REST Framework | ✅ Implementado | Versión estable, documentación completa |
| Base de datos MySQL | ✅ Implementado | Esquema relacional validado |
| Autenticación JWT + RBAC | ✅ Implementado | Roles: Admin, Analista |
| Motor de elegibilidad (≥ 60 días) | ✅ Implementado | RF13 — evaluación masiva |
| Importación CSV/Excel | ✅ Implementado | Carga y validación de clientes |
| Despliegue en nube pública | ✅ Implementado | Accesible en: [URL] |

### Viabilidad Operativa

El sistema está diseñado para ser operado por los analistas comerciales de [nombre empresa] sin requerir conocimientos técnicos avanzados. El manual de usuario guía paso a paso cada flujo de trabajo, y la interfaz reduce el tiempo de análisis manual de elegibilidad de [X horas] a minutos mediante la evaluación masiva automatizada.

| Criterio Operativo | Estado | Observación |
|---|---|---|
| Interfaz accesible para no técnicos | ✅ | Validado en pruebas de usabilidad |
| Evaluación masiva automatizada | ✅ | Comando `evaluar_elegibilidad` |
| Importación de datos existentes | ✅ | Compatible con archivos del cliente |
| Manual de usuario entregado | ✅ | Ver sección [Manual de Usuario](#manual-de-usuario) |

### Análisis Costo-Beneficio

| Concepto | Valor |
|---|---|
| **COSTOS DEL PROYECTO** | |
| Costo total pre-operación (3 meses demo) | $4.550.000 COP |
| Costo fijo mensual de operación (Twilio + Azure) | $1.500.000 COP/mes |
| Costo variable por cliente contactado (mensajes Twilio) | $0,001 COP/mensaje |
| **BENEFICIOS OPERATIVOS** | |
| Tiempo promedio de análisis manual (antes) | 16 horas/semana |
| Tiempo promedio con SmartMigration (después) | 10 minutos/semana |
| Reducción de tiempo operativo | ~98% |
| **BENEFICIOS COMERCIALES (proyección piloto)** | |
| Clientes evaluados en prueba piloto | 1.000 clientes |
| Clientes elegibles identificados (antigüedad ≥ 60 días) | 420 clientes |
| Tasa de conversión estimada prepago → postpago | 8% |
| Conversiones mensuales esperadas | ~34 clientes/mes |
| Ingreso promedio por cliente postpago (ARPU) | $45.000 COP/mes |
| **Ingreso adicional estimado por conversión** | **$1.530.000 COP/mes** |

---

### Cálculo de Retorno

| Indicador | Valor |
|---|---|
| Inversión inicial (3 meses pre-operación) | $4.550.000 COP |
| Costo operativo mensual | $1.500.000 COP |
| Ingreso adicional mensual estimado | $1.530.000 COP |
| Margen operativo mensual neto | ~$30.000 COP/mes |
| **Punto de equilibrio** | A partir de **~34 conversiones/mes** se cubre la operación |
| **Recuperación de inversión inicial** | El proyecto cubre la operación mes a mes; para amortizar los $4.550.000 iniciales se requiere incrementar la tasa de conversión por encima del 8% o reducir el costo variable de Twilio |

---

### Conclusión del Análisis

El análisis costo-beneficio indica que SmartMigration alcanza su punto de equilibrio operativo con aproximadamente 34 conversiones mensuales, cifra alcanzable considerando que la prueba piloto identificó 420 clientes elegibles sobre 1.000 evaluados. El proyecto genera un retorno positivo a partir de una tasa de conversión superior al 8%, y reduce el tiempo de análisis manual en cerca de un 98%, liberando capacidad operativa de los analistas comerciales para tareas de mayor valor.

## 6.2 Conclusión del Caso de Negocio

SmartMigration es viable técnica y operativamente. Técnicamente, el sistema fue construido con herramientas robustas y probadas, desplegado exitosamente en nube pública, y validado mediante pruebas funcionales y de usabilidad. Operativamente, el producto reduce significativamente el tiempo que los analistas de [nombre empresa] dedican a identificar clientes con potencial de migración prepago → postpago.

El análisis costo-beneficio indica que [conclusión específica: el proyecto se amortiza en X meses / genera un retorno positivo a partir de N conversiones mensuales]. En consecuencia, se recomienda la adopción de la herramienta como parte del proceso comercial de la empresa.

---

# Resultados Pruebas de Usabilidad

> Las pruebas fueron ejecutadas siguiendo el [Protocolo de Pruebas de Usabilidad](Sprint-2#protocolo-de-pruebas-de-usabilidad) definido en el Sprint 2.

## Participantes

| # | Perfil | Experiencia con software similar |
|---|---|---|
| P1 | Administrador | Media |
| P2 | Analista | Media |
| P3 | Asesor | Alta |

**Fecha de ejecución:** 22 de mayo de 2026  
**Moderador:** Santiago Sabogal  
**Observador:** Esteban Salazar Orozco

## Resultados por Hipótesis

### Hipótesis 1 — Filtrado de Clientes

_Si los controles de filtrado son visibles y sus etiquetas son descriptivas, entonces los Analistas podrán segmentar la base de clientes por gasto promedio y frecuencia de recarga sin asistencia y en menos de 90 segundos._

**Tarea:** Filtrar la lista de clientes para mostrar únicamente aquellos con un gasto promedio entre $30.000 y $60.000 y con frecuencia de recarga semanal.

| Participante | Tiempo (min) | Errores/Clics incorrectos | Completó | Observaciones |
|---|---|---|---|---|
| Analista | 1:58 | 2 | ✅ | No encontró el filtro de recargas semanales |

**Conclusión:** Hipótesis parcialmente confirmada.

---

### Hipótesis 2 — Eliminación Segura

_Si el modal de confirmación presenta un mensaje claro sobre las consecuencias de la eliminación, entonces los Administradores comprenderán que es un paso de seguridad obligatorio y no intentarán omitirlo._

**Tarea:** Eliminar el registro del cliente "Cliente Prueba 01" del sistema.

| Participante | Tiempo (seg) | Leyó modal | Intentó omitir confirmación | Completó | Observaciones |
|---|---|---|---|---|---|
| Administrador | 17 | ✅ | ❌ | ✅ | Consideró la posibilidad de que los cambios fueran reversibles |

**Conclusión:** Hipótesis confirmada.

---

### Hipótesis 3 — Recuperación de Contraseña

_Si el flujo de recuperación de contraseña es lineal y los mensajes en cada paso son claros, entonces los usuarios podrán completarlo de forma completamente autónoma en menos de 2 minutos._

**Tarea:** Cerrar la sesión actual y recuperar el acceso a la cuenta usando la opción de recuperación de contraseña con el correo usuario.prueba@servimercadeo.com.

| Participante | Tiempo (seg) | Errores | Completó | Observaciones |
|---|---|---|---|---|
| Administrador | 30 | 1 | ❌ | La prueba no funcionó por problemas de conexión privada de la empresa (el problema ya fue corregido) |

**Conclusión:** Hipótesis no evaluable debido a fallos externos de infraestructura.

---

### Hipótesis 4 — Clientes Elegibles

_Si la vista de clientes elegibles presenta de forma clara el estado y el criterio de antigüedad, entonces los Analistas podrán identificar el listado y comprender la razón de elegibilidad sin necesitar navegar por más de 2 secciones._

**Tarea:** Encontrar el listado de clientes marcados como "Elegibles" y verificar cuántos de ellos llevan más de 60 días con la línea activa según su fecha de activación.

| Participante | Tiempo (seg) | Navegó más de 2 secciones | Comprendió criterio | Completó | Observaciones |
|---|---|---|---|---|---|
| Analista | 53 | ✅ | ✅ | ✅ | Ninguna |

**Conclusión:** Hipótesis confirmada.

---

### Hipótesis 5 — Bitácora de Auditoría

_Si la sección de bitácora es accesible desde el menú principal y los registros presentan la información de forma estructurada, entonces los Administradores podrán localizar una operación crítica específica en menos de 60 segundos._

**Tarea:** Encontrar en la bitácora el registro de la eliminación realizada anteriormente y verificar que contiene usuario, acción ejecutada, fecha y estado antes/después del dato.

| Participante | Tiempo (seg) | Clics hasta llegar | Completó | Observaciones |
|---|---|---|---|---|
| Administrador | 53 | 1 | ✅ | Ninguna |

**Conclusión:** Hipótesis confirmada.

---

### Hipótesis 6 — Actualización de Perfil

_Si el formulario de edición de perfil proporciona retroalimentación visual inmediata tras guardar los cambios, entonces los usuarios percibirán que la actualización fue exitosa sin necesitar recargar la página manualmente._

**Tarea:** Actualizar el nombre a "Usuario Prueba Actualizado" y el número de teléfono a 3001234567 en la sección de perfil.

| Participante | Identificó confirmación visual | Recargó manualmente | Completó | Observaciones |
|---|---|---|---|---|
| Administrador | ✅ | ❌ | ✅ | Ninguna |

**Conclusión:** Hipótesis confirmada.

## Cuestionario SUS — Resultados

> Escala del 1 al 5 por pregunta.

| Pregunta | P1 | P2 | P3 | Promedio |
|---|---|---|---|---|
| 1. Creo que me gustaría usar este sistema con frecuencia | 5 | 4 | 4 | 4.3 |
| 2. Encontré el sistema poco complejo | 5 | 4 | 4 | 4.3 |
| 3. Pensé que el sistema era fácil de usar | 4 | 4 | 4 | 4.0 |
| 4. Creo que necesitaría el apoyo de un técnico para usar este sistema | 4 | 4 | 4 | 4.0 |
| 5. Las funciones del sistema estaban bien integradas | 4 | 4 | 4 | 4.0 |
| 6. Había demasiada inconsistencia en el sistema | 5 | 3 | 4 | 4.0 |
| 7. La mayoría de personas aprendería a usar este sistema rápidamente | 4 | 4 | 4 | 4.0 |
| 8. Encontré el sistema muy cómodo de usar | 4 | 5 | 4 | 4.3 |
| 9. Me sentí muy seguro usando el sistema | 4 | 3 | 4 | 3.6 |
| 10. Necesité aprender muchas cosas antes de manejar este sistema | 3 | 3 | 4 | 3.3 |
| **Score SUS** | **4.2** | **3.8** | **4.0** | **4.0** |

**Interpretación:** Bueno (71–84). El resultado general fue de 4 sobre 5, equivalente a un 80%, por lo tanto se concluye que la experiencia de uso fue buena.

## Ajustes Derivados de las Pruebas

| Ajuste | Complejidad | Estado |
|---|---|---|
| Corrección en recuperación de contraseña | Baja — aplicado antes de entrega | ✅ Implementado |

---

# Manual de Usuario

---

## 1.1 Acceso al Sistema

1. Ingresar a la URL de la aplicación en el navegador.
2. Introducir el usuario y contraseña asignados por el administrador.
3. El sistema redirige al dashboard principal según el rol del usuario.

> ℹ️ Solo usuarios registrados y activos pueden autenticarse. Cada intento de login (exitoso o fallido) queda registrado automáticamente en la bitácora del sistema (RF05).

<img width="951" height="995" alt="image" src="https://github.com/user-attachments/assets/64209ffe-8314-4f01-ade0-301a42abce4c" />

---

## 1.2 Módulo de Clientes

### 1.2.1 Registrar un cliente manualmente

1. Ir a **Clientes → Nuevo cliente**.
2. Completar los campos requeridos:
   - **Nombre completo**
   - **Número de línea** — 10 dígitos, debe empezar con `3` (ej: `3001234567`)
   - **Número de documento** — único por cliente
   - **Fecha de activación**
   - **Plan actual** — `PREPAGO_BASIC`, `PREPAGO_PLUS` o `PREPAGO_PREMIUM`
3. Hacer clic en **Guardar**.

> ⚠️ El número de línea y el número de documento son únicos en el sistema y no pueden modificarse después de creado el cliente.

<img width="1920" height="1002" alt="image" src="https://github.com/user-attachments/assets/1b230b0e-483e-4144-9d00-4717cd493977" />

---

### 1.2.2 Importar clientes desde CSV / Excel

1. Ir a **Clientes → Importar**.
2. Seleccionar el archivo `.csv` o `.xlsx` con el formato requerido.
3. Revisar la previsualización y confirmar la importación.

**Formato del archivo**

Las columnas del archivo deben tener exactamente los siguientes encabezados (tal como los genera la exportación del sistema):

| Columna en el archivo | ¿Obligatoria? | Valores válidos / Ejemplo |
|---|---|---|
| `Teléfono` | ✅ Sí | `3001234567` (10 dígitos, inicia en 3) |
| `Nombre` | ✅ Sí | `Juan Pérez` |
| `Documento` | ✅ Sí | `1234567890` |
| `Email` | No | `juan@ejemplo.com` |
| `Fecha Activación` | ✅ Sí | `2026-01-15` (formato `YYYY-MM-DD` o `DD/MM/YYYY`) |
| `Plan Actual` | No | `PREPAGO_BASIC`, `PREPAGO_PLUS`, `PREPAGO_PREMIUM` |
| `Código Plan Migración` | No | Código de un Plan activo en el sistema (ej: `PLAN_BASICO`) |
| `Elegible` | — | Ignorado (campo calculado automáticamente) |
| `Gasto Promedio` | — | Ignorado (campo calculado automáticamente) |
| `Estado` | No | `ACTIVE`, `INACTIVE`, `MIGRATED` |

> 💡 **Descargar la plantilla oficial:** `GET /api/v1/clients/import/template/`  
> Incluye encabezados correctos y una fila de ejemplo lista para completar.

**Comportamiento de la importación:**
- Clientes nuevos (por número de teléfono) → se **crean**.
- Clientes existentes (mismo teléfono) → se **actualizan**.
- Filas completamente vacías → se omiten.
- Errores por fila → se reportan al final sin detener la importación.

_[Pantalla de importación]_

---

## 1.3 Módulo de Elegibilidad

### 1.3.1 Evaluar elegibilidad de un cliente individual

1. Abrir el perfil del cliente desde el listado.
2. En la sección **Elegibilidad**, hacer clic en **Evaluar**.
3. El sistema muestra el resultado:

| Resultado | Criterio |
|---|---|
| ✅ **Elegible** | Antigüedad ≥ días mínimos configurados en el Plan (por defecto: 60 días) |
| ❌ **No elegible** | Antigüedad insuficiente, o cliente `INACTIVE` / `MIGRATED` |

> ℹ️ El umbral de días mínimos puede configurarse por Plan (campo `min_seniority_days`) o globalmente mediante la regla de negocio `MIN_SENIORITY_DAYS` en **Gestión → Reglas de Negocio**.

---

### 1.3.2 Evaluación masiva de clientes

1. Ir a **Evaluación → Evaluación Masiva**.
2. Seleccionar el rango de clientes o dejar en blanco para evaluar **todos los clientes activos**.
3. Hacer clic en **Ejecutar evaluación**.
4. Descargar el reporte generado en formato CSV.

> ℹ️ La evaluación masiva también puede ejecutarse de forma automática. El intervalo se configura en **Gestión → Configuración Global del Sistema** (campo: *Periodicidad de análisis en minutos*, valor mínimo: 5, máximo: 10080).

_[Pantalla de evaluación masiva]_

---

## 1.4 Módulo de Conversaciones

1. Ir a **Conversaciones** en el menú principal.
2. Seleccionar el cliente elegible a contactar desde la lista de conversaciones abiertas.
3. Registrar el resultado de la conversación:
   - **Interesado** (`YES`) — el cliente acepta la oferta de migración.
   - **No interesado** (`NO`) — el cliente declina la oferta.
   - Sin respuesta — la conversación permanece `OPEN` hasta que el asesor la gestione.
4. Agregar notas adicionales del asesor y hacer clic en **Guardar**.

> ℹ️ Las respuestas **SI / NO** del cliente vía WhatsApp o SMS se capturan automáticamente a través del webhook de Twilio y actualizan el estado de la conversación sin intervención manual. El sistema reconoce palabras como: `si`, `sí`, `me interesa`, `acepto`, `no`, `no gracias`, `rechazar`, entre otras.

_[Módulo de conversaciones]_

---

## 1.5 Roles y Permisos

El sistema implementa control de acceso basado en roles (RBAC — RF01, RF19).

| Acción | Administrador (`ADMIN`) | Analista (`ANALYST`) | Asesor (`AGENT`) |
|---|:---:|:---:|:---:|
| Ver listado de clientes | ✅ | ✅ | ✅ |
| Crear / editar clientes | ✅ | ✅ | ✅ |
| Eliminar clientes | ✅ | ✅ | ✅ |
| Importar / exportar clientes | ✅ | ✅ | ✅ |
| Evaluar elegibilidad | ✅ | ✅ | ✅ |
| Ver y gestionar conversaciones | ✅ | ✅ | ✅ |
| Enviar notificaciones / ofertas | ✅ | ✅ | ✅ |
| Ver logs de notificaciones | ✅ | ✅ | ✅ |
| Ver historial de cambios de cliente | ✅ | ✅ | ✅ |
| Ver reporte de conversión (RF17) | ✅ | ✅ | ❌ |
| Envío masivo de ofertas | ✅ | ❌ | ❌ |
| Gestionar usuarios (crear / editar / eliminar) | ✅ | ❌ | ❌ |
| Ver bitácora de login | ✅ | ❌ | ❌ |
| Ver bitácora de auditoría | ✅ | ❌ | ❌ |
| Configurar reglas de negocio | ✅ | ❌ | ❌ |
| Configurar sistema global | ✅ | ❌ | ❌ |

> ⚠️ Los roles se asignan al crear el usuario y solo el **Administrador** puede crearlos, editarlos o desactivarlos.

---

# Despliegue de la Aplicación

> **Aplicación disponible en:** `http://smartmigration.servimercadeo.com/frontend/login.html`

---

## 2.1 Arquitectura de Despliegue

| Componente | Tecnología | Notas |
|---|---|---|
| Backend API | Django 5.1 + Gunicorn | Python 3.12 (no usar 3.14+) |
| Base de datos | MySQL | `mysqlclient>=2.2` |
| Mensajería | Twilio (WhatsApp / SMS) | Requiere cuenta Twilio activa |
| Documentación API | drf-spectacular / Swagger | Disponible en `/api/docs/` |
| Archivos de media | Sistema de archivos local | Fotos de perfil — RF04 |
| Contenedor | Docker + docker-compose | Listo para producción |

---

## 2.2 Preparación del Entorno

---

## 2.3 Variables de Entorno Requeridas

> 🔒 **Nunca guardar credenciales en el repositorio Git.** Usar un archivo `.env` excluido con `.gitignore` o el gestor de secretos del proveedor de despliegue.

| Variable | Descripción | ¿Requerida? |
|---|---|---|
| `SECRET_KEY` | Clave secreta de Django (mínimo 50 chars, aleatoria) | ✅ Producción |
| `DEBUG` | `False` en producción, `True` en desarrollo | ✅ Siempre |
| `DATABASE_URL` | URL de conexión MySQL: `mysql://user:pass@host/db` | ✅ Producción |
| `ALLOWED_HOSTS` | Dominio(s) permitidos separados por coma | ✅ Producción |
| `TWILIO_ACCOUNT_SID` | Account SID de la cuenta Twilio | Para RF15 |
| `TWILIO_AUTH_TOKEN` | Auth Token de la cuenta Twilio | Para RF15 |
| `TWILIO_PHONE_NUMBER` | Número Twilio para envío de SMS (formato E.164) | Para RF15 |
| `TWILIO_WHATSAPP_NUMBER` | Número Twilio para envío de WhatsApp | Para RF15 |
| `EMAIL_HOST_USER` | Correo Gmail para envío de emails de recuperación | Para RF06 |
| `EMAIL_HOST_PASSWORD` | App Password de Gmail (no la contraseña normal) | Para RF06 |
| `FRONTEND_URL` | URL base del frontend (para links en emails de recuperación) | Recomendada |
| `EXTERNAL_API_BASE_URL` | URL de la API CRM externa | Para RF20 |
| `EXTERNAL_API_KEY` | API key del CRM externo | Para RF20 |
| `JWT_ACCESS_TOKEN_LIFETIME_MINUTES` | Duración del access token en minutos (default: `60`) | No |
| `JWT_REFRESH_TOKEN_LIFETIME_DAYS` | Duración del refresh token en días (default: `7`) | No |

---

## 2.4 Pasos de Despliegue

1. **Crear el servicio / conectar el repositorio** al proveedor de despliegue.
2. **Configurar todas las variables de entorno** de la sección anterior desde el panel del proveedor.
3. **Ejecutar el build / deploy** — el proveedor ejecuta `pip install` y arranca `gunicorn` automáticamente.
4. **Verificar** que la app responde en la URL pública (ver checklist en la sección 2.6).

_[Captura del panel de despliegue]_

---

## 2.5 Despliegue con Docker (alternativa)

El proyecto incluye `Dockerfile` y `docker-compose.yml` listos para usar.

# Sprint 3 — Entrega Final

> **Sprint Goal:** Concluir y pulir la implementación del MVP de SmartMigration, validar la solución con usuarios reales, desplegarla en nube pública y documentarla para su entrega al cliente.

**Período:** [Fecha inicio] – [Fecha fin]  
**Equipo:**
- Santiago Sabogal Lozano — Project Leader & Analista
- Juan David Velásquez Restrepo — Backend Developer
- Esteban Salazar Orozco — UX/UI Designer
- Emmanuel Castañeda Cano — Business Analyst
- Jean Paul Gillot Gallego — Documentation & QA

---

## Tabla de Contenidos

1. [Caso de Negocio — Sección 6: Viabilidad](#caso-de-negocio--sección-6-viabilidad)
2. [Resultados Pruebas de Usabilidad](#resultados-pruebas-de-usabilidad)
3. [Manual de Usuario](#manual-de-usuario)
4. [Despliegue de la Aplicación](#despliegue-de-la-aplicación)
5. [Desarrollo Sprint 3](#desarrollo-sprint-3)
6. [Pruebas Automáticas](#pruebas-automáticas)
7. [Ceremonias Ágiles](#ceremonias-ágiles)

---

# Caso de Negocio — Sección 6: Viabilidad

## 6.1 Análisis de Viabilidad

### Viabilidad Técnica

SmartMigration está construido sobre Django REST Framework, una tecnología madura y ampliamente soportada, con MySQL como motor de base de datos relacional. El sistema implementa autenticación JWT con RBAC, procesamiento de archivos CSV/Excel para carga masiva de clientes, y un motor de evaluación de elegibilidad basado en antigüedad de línea (≥ 60 días). Todos estos componentes fueron implementados, probados e integrados exitosamente durante los tres sprints del proyecto.

El despliegue en [nombre de la nube] demuestra que la arquitectura es compatible con entornos de producción reales y puede escalar según la demanda de [nombre empresa].

| Criterio Técnico | Estado | Observación |
|---|---|---|
| Backend Django REST Framework | ✅ Implementado | Versión estable, documentación completa |
| Base de datos MySQL | ✅ Implementado | Esquema relacional validado |
| Autenticación JWT + RBAC | ✅ Implementado | Roles: Admin, Analista |
| Motor de elegibilidad (≥ 60 días) | ✅ Implementado | RF13 — evaluación masiva |
| Importación CSV/Excel | ✅ Implementado | Carga y validación de clientes |
| Despliegue en nube pública | ✅ Implementado | Accesible en: [URL] |

### Viabilidad Operativa

El sistema está diseñado para ser operado por los analistas comerciales de [nombre empresa] sin requerir conocimientos técnicos avanzados. El manual de usuario guía paso a paso cada flujo de trabajo, y la interfaz reduce el tiempo de análisis manual de elegibilidad de [X horas] a minutos mediante la evaluación masiva automatizada.

| Criterio Operativo | Estado | Observación |
|---|---|---|
| Interfaz accesible para no técnicos | ✅ | Validado en pruebas de usabilidad |
| Evaluación masiva automatizada | ✅ | Comando `evaluar_elegibilidad` |
| Importación de datos existentes | ✅ | Compatible con archivos del cliente |
| Manual de usuario entregado | ✅ | Ver sección [Manual de Usuario](#manual-de-usuario) |

### Análisis Costo-Beneficio

| Concepto | Valor |
|---|---|
| **COSTOS DEL PROYECTO** | |
| Costo total pre-operación (3 meses demo) | $4.550.000 COP |
| Costo fijo mensual de operación (Twilio + Azure) | $1.500.000 COP/mes |
| Costo variable por cliente contactado (mensajes Twilio) | $0,001 COP/mensaje |
| **BENEFICIOS OPERATIVOS** | |
| Tiempo promedio de análisis manual (antes) | 16 horas/semana |
| Tiempo promedio con SmartMigration (después) | 10 minutos/semana |
| Reducción de tiempo operativo | ~98% |
| **BENEFICIOS COMERCIALES (proyección piloto)** | |
| Clientes evaluados en prueba piloto | 1.000 clientes |
| Clientes elegibles identificados (antigüedad ≥ 60 días) | 420 clientes |
| Tasa de conversión estimada prepago → postpago | 8% |
| Conversiones mensuales esperadas | ~34 clientes/mes |
| Ingreso promedio por cliente postpago (ARPU) | $45.000 COP/mes |
| **Ingreso adicional estimado por conversión** | **$1.530.000 COP/mes** |

---

### Cálculo de Retorno

| Indicador | Valor |
|---|---|
| Inversión inicial (3 meses pre-operación) | $4.550.000 COP |
| Costo operativo mensual | $1.500.000 COP |
| Ingreso adicional mensual estimado | $1.530.000 COP |
| Margen operativo mensual neto | ~$30.000 COP/mes |
| **Punto de equilibrio** | A partir de **~34 conversiones/mes** se cubre la operación |
| **Recuperación de inversión inicial** | El proyecto cubre la operación mes a mes; para amortizar los $4.550.000 iniciales se requiere incrementar la tasa de conversión por encima del 8% o reducir el costo variable de Twilio |

---

### Conclusión del Análisis

El análisis costo-beneficio indica que SmartMigration alcanza su punto de equilibrio operativo con aproximadamente 34 conversiones mensuales, cifra alcanzable considerando que la prueba piloto identificó 420 clientes elegibles sobre 1.000 evaluados. El proyecto genera un retorno positivo a partir de una tasa de conversión superior al 8%, y reduce el tiempo de análisis manual en cerca de un 98%, liberando capacidad operativa de los analistas comerciales para tareas de mayor valor.

## 6.2 Conclusión del Caso de Negocio

SmartMigration es viable técnica y operativamente. Técnicamente, el sistema fue construido con herramientas robustas y probadas, desplegado exitosamente en nube pública, y validado mediante pruebas funcionales y de usabilidad. Operativamente, el producto reduce significativamente el tiempo que los analistas de [nombre empresa] dedican a identificar clientes con potencial de migración prepago → postpago.

El análisis costo-beneficio indica que [conclusión específica: el proyecto se amortiza en X meses / genera un retorno positivo a partir de N conversiones mensuales]. En consecuencia, se recomienda la adopción de la herramienta como parte del proceso comercial de la empresa.

---

# Resultados Pruebas de Usabilidad

> Las pruebas fueron ejecutadas siguiendo el [Protocolo de Pruebas de Usabilidad](Sprint-2#protocolo-de-pruebas-de-usabilidad) definido en el Sprint 2.

## Participantes

| # | Perfil | Experiencia con software similar |
|---|---|---|
| P1 | Administrador | Media |
| P2 | Analista | Media |
| P3 | Asesor | Alta |

**Fecha de ejecución:** 22 de mayo de 2026  
**Moderador:** Santiago Sabogal  
**Observador:** Esteban Salazar Orozco

## Resultados por Hipótesis

### Hipótesis 1 — Filtrado de Clientes

_Si los controles de filtrado son visibles y sus etiquetas son descriptivas, entonces los Analistas podrán segmentar la base de clientes por gasto promedio y frecuencia de recarga sin asistencia y en menos de 90 segundos._

**Tarea:** Filtrar la lista de clientes para mostrar únicamente aquellos con un gasto promedio entre $30.000 y $60.000 y con frecuencia de recarga semanal.

| Participante | Tiempo (min) | Errores/Clics incorrectos | Completó | Observaciones |
|---|---|---|---|---|
| Analista | 1:58 | 2 | ✅ | No encontró el filtro de recargas semanales |

**Conclusión:** Hipótesis parcialmente confirmada.

---

### Hipótesis 2 — Eliminación Segura

_Si el modal de confirmación presenta un mensaje claro sobre las consecuencias de la eliminación, entonces los Administradores comprenderán que es un paso de seguridad obligatorio y no intentarán omitirlo._

**Tarea:** Eliminar el registro del cliente "Cliente Prueba 01" del sistema.

| Participante | Tiempo (seg) | Leyó modal | Intentó omitir confirmación | Completó | Observaciones |
|---|---|---|---|---|---|
| Administrador | 17 | ✅ | ❌ | ✅ | Consideró la posibilidad de que los cambios fueran reversibles |

**Conclusión:** Hipótesis confirmada.

---

### Hipótesis 3 — Recuperación de Contraseña

_Si el flujo de recuperación de contraseña es lineal y los mensajes en cada paso son claros, entonces los usuarios podrán completarlo de forma completamente autónoma en menos de 2 minutos._

**Tarea:** Cerrar la sesión actual y recuperar el acceso a la cuenta usando la opción de recuperación de contraseña con el correo usuario.prueba@servimercadeo.com.

| Participante | Tiempo (seg) | Errores | Completó | Observaciones |
|---|---|---|---|---|
| Administrador | 30 | 1 | ❌ | La prueba no funcionó por problemas de conexión privada de la empresa (el problema ya fue corregido) |

**Conclusión:** Hipótesis no evaluable debido a fallos externos de infraestructura.

---

### Hipótesis 4 — Clientes Elegibles

_Si la vista de clientes elegibles presenta de forma clara el estado y el criterio de antigüedad, entonces los Analistas podrán identificar el listado y comprender la razón de elegibilidad sin necesitar navegar por más de 2 secciones._

**Tarea:** Encontrar el listado de clientes marcados como "Elegibles" y verificar cuántos de ellos llevan más de 60 días con la línea activa según su fecha de activación.

| Participante | Tiempo (seg) | Navegó más de 2 secciones | Comprendió criterio | Completó | Observaciones |
|---|---|---|---|---|---|
| Analista | 53 | ✅ | ✅ | ✅ | Ninguna |

**Conclusión:** Hipótesis confirmada.

---

### Hipótesis 5 — Bitácora de Auditoría

_Si la sección de bitácora es accesible desde el menú principal y los registros presentan la información de forma estructurada, entonces los Administradores podrán localizar una operación crítica específica en menos de 60 segundos._

**Tarea:** Encontrar en la bitácora el registro de la eliminación realizada anteriormente y verificar que contiene usuario, acción ejecutada, fecha y estado antes/después del dato.

| Participante | Tiempo (seg) | Clics hasta llegar | Completó | Observaciones |
|---|---|---|---|---|
| Administrador | 53 | 1 | ✅ | Ninguna |

**Conclusión:** Hipótesis confirmada.

---

### Hipótesis 6 — Actualización de Perfil

_Si el formulario de edición de perfil proporciona retroalimentación visual inmediata tras guardar los cambios, entonces los usuarios percibirán que la actualización fue exitosa sin necesitar recargar la página manualmente._

**Tarea:** Actualizar el nombre a "Usuario Prueba Actualizado" y el número de teléfono a 3001234567 en la sección de perfil.

| Participante | Identificó confirmación visual | Recargó manualmente | Completó | Observaciones |
|---|---|---|---|---|
| Administrador | ✅ | ❌ | ✅ | Ninguna |

**Conclusión:** Hipótesis confirmada.

## Cuestionario SUS — Resultados

> Escala del 1 al 5 por pregunta.

| Pregunta | P1 | P2 | P3 | Promedio |
|---|---|---|---|---|
| 1. Creo que me gustaría usar este sistema con frecuencia | 5 | 4 | 4 | 4.3 |
| 2. Encontré el sistema poco complejo | 5 | 4 | 4 | 4.3 |
| 3. Pensé que el sistema era fácil de usar | 4 | 4 | 4 | 4.0 |
| 4. Creo que necesitaría el apoyo de un técnico para usar este sistema | 4 | 4 | 4 | 4.0 |
| 5. Las funciones del sistema estaban bien integradas | 4 | 4 | 4 | 4.0 |
| 6. Había demasiada inconsistencia en el sistema | 5 | 3 | 4 | 4.0 |
| 7. La mayoría de personas aprendería a usar este sistema rápidamente | 4 | 4 | 4 | 4.0 |
| 8. Encontré el sistema muy cómodo de usar | 4 | 5 | 4 | 4.3 |
| 9. Me sentí muy seguro usando el sistema | 4 | 3 | 4 | 3.6 |
| 10. Necesité aprender muchas cosas antes de manejar este sistema | 3 | 3 | 4 | 3.3 |
| **Score SUS** | **4.2** | **3.8** | **4.0** | **4.0** |

**Interpretación:** Bueno (71–84). El resultado general fue de 4 sobre 5, equivalente a un 80%, por lo tanto se concluye que la experiencia de uso fue buena.

## Ajustes Derivados de las Pruebas

| Ajuste | Complejidad | Estado |
|---|---|---|
| Corrección en recuperación de contraseña | Baja — aplicado antes de entrega | ✅ Implementado |

---

# Manual de Usuario

> El manual completo está disponible en: **[enlace al video / documento / sección de la app]**

A continuación se presenta un resumen de los flujos principales.

---

## 1.1 Acceso al Sistema

1. Ingresar a la URL de la aplicación en el navegador.
2. Introducir el usuario y contraseña asignados por el administrador.
3. El sistema redirige al dashboard principal según el rol del usuario.

> ℹ️ Solo usuarios registrados y activos pueden autenticarse. Cada intento de login (exitoso o fallido) queda registrado automáticamente en la bitácora del sistema (RF05).

_[Pantalla de login]_

---

## 1.2 Módulo de Clientes

### 1.2.1 Registrar un cliente manualmente

1. Ir a **Clientes → Nuevo cliente**.
2. Completar los campos requeridos:
   - **Nombre completo**
   - **Número de línea** — 10 dígitos, debe empezar con `3` (ej: `3001234567`)
   - **Número de documento** — único por cliente
   - **Fecha de activación**
   - **Plan actual** — `PREPAGO_BASIC`, `PREPAGO_PLUS` o `PREPAGO_PREMIUM`
3. Hacer clic en **Guardar**.

> ⚠️ El número de línea y el número de documento son únicos en el sistema y no pueden modificarse después de creado el cliente.

_[Formulario nuevo cliente]_

---

### 1.2.2 Importar clientes desde CSV / Excel

1. Ir a **Clientes → Importar**.
2. Seleccionar el archivo `.csv` o `.xlsx` con el formato requerido.
3. Revisar la previsualización y confirmar la importación.

**Formato del archivo**

Las columnas del archivo deben tener exactamente los siguientes encabezados (tal como los genera la exportación del sistema):

| Columna en el archivo | ¿Obligatoria? | Valores válidos / Ejemplo |
|---|---|---|
| `Teléfono` | ✅ Sí | `3001234567` (10 dígitos, inicia en 3) |
| `Nombre` | ✅ Sí | `Juan Pérez` |
| `Documento` | ✅ Sí | `1234567890` |
| `Email` | No | `juan@ejemplo.com` |
| `Fecha Activación` | ✅ Sí | `2026-01-15` (formato `YYYY-MM-DD` o `DD/MM/YYYY`) |
| `Plan Actual` | No | `PREPAGO_BASIC`, `PREPAGO_PLUS`, `PREPAGO_PREMIUM` |
| `Código Plan Migración` | No | Código de un Plan activo en el sistema (ej: `PLAN_BASICO`) |
| `Elegible` | — | Ignorado (campo calculado automáticamente) |
| `Gasto Promedio` | — | Ignorado (campo calculado automáticamente) |
| `Estado` | No | `ACTIVE`, `INACTIVE`, `MIGRATED` |

> 💡 **Descargar la plantilla oficial:** `GET /api/v1/clients/import/template/`  
> Incluye encabezados correctos y una fila de ejemplo lista para completar.

**Comportamiento de la importación:**
- Clientes nuevos (por número de teléfono) → se **crean**.
- Clientes existentes (mismo teléfono) → se **actualizan**.
- Filas completamente vacías → se omiten.
- Errores por fila → se reportan al final sin detener la importación.

_[Pantalla de importación]_

---

## 1.3 Módulo de Elegibilidad

### 1.3.1 Evaluar elegibilidad de un cliente individual

1. Abrir el perfil del cliente desde el listado.
2. En la sección **Elegibilidad**, hacer clic en **Evaluar**.
3. El sistema muestra el resultado:

| Resultado | Criterio |
|---|---|
| ✅ **Elegible** | Antigüedad ≥ días mínimos configurados en el Plan (por defecto: 60 días) |
| ❌ **No elegible** | Antigüedad insuficiente, o cliente `INACTIVE` / `MIGRATED` |

> ℹ️ El umbral de días mínimos puede configurarse por Plan (campo `min_seniority_days`) o globalmente mediante la regla de negocio `MIN_SENIORITY_DAYS` en **Gestión → Reglas de Negocio**.

---

### 1.3.2 Evaluación masiva de clientes

1. Ir a **Evaluación → Evaluación Masiva**.
2. Seleccionar el rango de clientes o dejar en blanco para evaluar **todos los clientes activos**.
3. Hacer clic en **Ejecutar evaluación**.
4. Descargar el reporte generado en formato CSV.

> ℹ️ La evaluación masiva también puede ejecutarse de forma automática. El intervalo se configura en **Gestión → Configuración Global del Sistema** (campo: *Periodicidad de análisis en minutos*, valor mínimo: 5, máximo: 10080).

_[Pantalla de evaluación masiva]_

---

## 1.4 Módulo de Conversaciones

1. Ir a **Conversaciones** en el menú principal.
2. Seleccionar el cliente elegible a contactar desde la lista de conversaciones abiertas.
3. Registrar el resultado de la conversación:
   - **Interesado** (`YES`) — el cliente acepta la oferta de migración.
   - **No interesado** (`NO`) — el cliente declina la oferta.
   - Sin respuesta — la conversación permanece `OPEN` hasta que el asesor la gestione.
4. Agregar notas adicionales del asesor y hacer clic en **Guardar**.

> ℹ️ Las respuestas **SI / NO** del cliente vía WhatsApp o SMS se capturan automáticamente a través del webhook de Twilio y actualizan el estado de la conversación sin intervención manual. El sistema reconoce palabras como: `si`, `sí`, `me interesa`, `acepto`, `no`, `no gracias`, `rechazar`, entre otras.

_[Módulo de conversaciones]_

---

## 1.5 Roles y Permisos

El sistema implementa control de acceso basado en roles (RBAC — RF01, RF19).

| Acción | Administrador (`ADMIN`) | Analista (`ANALYST`) | Asesor (`AGENT`) |
|---|:---:|:---:|:---:|
| Ver listado de clientes | ✅ | ✅ | ✅ |
| Crear / editar clientes | ✅ | ✅ | ✅ |
| Eliminar clientes | ✅ | ✅ | ✅ |
| Importar / exportar clientes | ✅ | ✅ | ✅ |
| Evaluar elegibilidad | ✅ | ✅ | ✅ |
| Ver y gestionar conversaciones | ✅ | ✅ | ✅ |
| Enviar notificaciones / ofertas | ✅ | ✅ | ✅ |
| Ver logs de notificaciones | ✅ | ✅ | ✅ |
| Ver historial de cambios de cliente | ✅ | ✅ | ✅ |
| Ver reporte de conversión (RF17) | ✅ | ✅ | ❌ |
| Envío masivo de ofertas | ✅ | ❌ | ❌ |
| Gestionar usuarios (crear / editar / eliminar) | ✅ | ❌ | ❌ |
| Ver bitácora de login | ✅ | ❌ | ❌ |
| Ver bitácora de auditoría | ✅ | ❌ | ❌ |
| Configurar reglas de negocio | ✅ | ❌ | ❌ |
| Configurar sistema global | ✅ | ❌ | ❌ |

> ⚠️ Los roles se asignan al crear el usuario y solo el **Administrador** puede crearlos, editarlos o desactivarlos.

---

# Despliegue de la Aplicación

> **Aplicación disponible en:** `https://URL-de-la-app`

---

## 2.1 Arquitectura de Despliegue

| Componente | Tecnología | Notas |
|---|---|---|
| Backend API | Django 5.1 + Gunicorn | Python 3.12 (no usar 3.14+) |
| Base de datos | MySQL | `mysqlclient>=2.2` |
| Mensajería | Twilio (WhatsApp / SMS) | Requiere cuenta Twilio activa |
| Documentación API | drf-spectacular / Swagger | Disponible en `/api/docs/` |
| Archivos de media | Sistema de archivos local | Fotos de perfil — RF04 |
| Contenedor | Docker + docker-compose | Listo para producción |

---

## 2.2 Preparación del Entorno

```bash
# Instalar dependencias
pip install -r requirements.txt

# Aplicar migraciones de base de datos
python manage.py migrate

# Recolectar archivos estáticos
python manage.py collectstatic --noinput
```

> ⚠️ Este proyecto requiere **Python ≤ 3.13** (recomendado: 3.12). Python 3.14+ tiene un bug de compatibilidad con el Admin de Django 5.1.x.

---

## 2.3 Variables de Entorno Requeridas

> 🔒 **Nunca guardar credenciales en el repositorio Git.** Usar un archivo `.env` excluido con `.gitignore` o el gestor de secretos del proveedor de despliegue.

| Variable | Descripción | ¿Requerida? |
|---|---|---|
| `SECRET_KEY` | Clave secreta de Django (mínimo 50 chars, aleatoria) | ✅ Producción |
| `DEBUG` | `False` en producción, `True` en desarrollo | ✅ Siempre |
| `DATABASE_URL` | URL de conexión MySQL: `mysql://user:pass@host/db` | ✅ Producción |
| `ALLOWED_HOSTS` | Dominio(s) permitidos separados por coma | ✅ Producción |
| `TWILIO_ACCOUNT_SID` | Account SID de la cuenta Twilio | Para RF15 |
| `TWILIO_AUTH_TOKEN` | Auth Token de la cuenta Twilio | Para RF15 |
| `TWILIO_PHONE_NUMBER` | Número Twilio para envío de SMS (formato E.164) | Para RF15 |
| `TWILIO_WHATSAPP_NUMBER` | Número Twilio para envío de WhatsApp | Para RF15 |
| `EMAIL_HOST_USER` | Correo Gmail para envío de emails de recuperación | Para RF06 |
| `EMAIL_HOST_PASSWORD` | App Password de Gmail (no la contraseña normal) | Para RF06 |
| `FRONTEND_URL` | URL base del frontend (para links en emails de recuperación) | Recomendada |
| `EXTERNAL_API_BASE_URL` | URL de la API CRM externa | Para RF20 |
| `EXTERNAL_API_KEY` | API key del CRM externo | Para RF20 |
| `JWT_ACCESS_TOKEN_LIFETIME_MINUTES` | Duración del access token en minutos (default: `60`) | No |
| `JWT_REFRESH_TOKEN_LIFETIME_DAYS` | Duración del refresh token en días (default: `7`) | No |

---

## 2.4 Pasos de Despliegue

1. **Crear el servicio / conectar el repositorio** al proveedor de despliegue.
2. **Configurar todas las variables de entorno** de la sección anterior desde el panel del proveedor.
3. **Ejecutar el build / deploy** — el proveedor ejecuta `pip install` y arranca `gunicorn` automáticamente.
4. **Verificar** que la app responde en la URL pública (ver checklist en la sección 2.6).

_[Captura del panel de despliegue]_

---

## 2.5 Despliegue con Docker (alternativa)

El proyecto incluye `Dockerfile` y `docker-compose.yml` listos para usar.

```bash
# Construir y levantar todos los servicios
docker-compose up --build -d

# Aplicar migraciones dentro del contenedor
docker-compose exec web python manage.py migrate

# Crear superusuario administrador inicial
docker-compose exec web python manage.py create_dev_admin
```

> ℹ️ El contenedor expone el puerto `8000`. En producción configurar un proxy inverso (Nginx, Caddy, etc.) para manejar HTTPS.

---

## 2.6 Verificación Post-Despliegue

Completar la siguiente lista antes de dar el sistema por desplegado:

- [ ] La URL pública responde con **HTTP 200**.
- [ ] `GET /api/v1/external/status/` retorna `{"status": "ok", "version": "1.0.0"}`.
- [ ] El login funciona correctamente desde la URL pública y redirige al dashboard.
- [ ] La importación CSV funciona en el entorno de producción.
- [ ] `GET /api/docs/` carga la interfaz Swagger sin errores.
- [ ] `GET /admin/` redirige al panel de administración de Django.
- [ ] El webhook de Twilio (`POST /api/v1/communications/webhook/twilio/`) es accesible públicamente.

> ⚠️ Si alguna verificación falla, revisar logs con `docker-compose logs web` o consultar los logs del proveedor de despliegue.

---

# Desarrollo Sprint 3

## Historias de Usuario

| ID | Historia de Usuario | Estado |
|---|---|---|
| RF-05 | Bitácora de intentos de inicio de sesión | ✅ Completada |
| RF-10 | Exportación de registros a CSV | ✅ Completada |
| RF-17 | Reportes de conversión | ✅ Completada |
| RF-18 | Consulta de historial de cambios | ✅ Completada |
| RF-20 | API REST para consulta externa | ✅ Completada |

---

# Pruebas Automáticas

## Estrategia de Pruebas

| RF | Tipo de Prueba | Herramienta | Justificación |
|---|---|---|---|
| RF-05 | Integración | `django.test` + `APIClient` | Verificar registro automático de intentos de login y control de acceso al endpoint |
| RF-10 | Integración | `django.test` + `APIClient` | Verificar exportación CSV: estructura, columnas, contenido y filtros |
| RF-17 | Integración | `django.test` + `APIClient` | Verificar dashboard de métricas de conversión y correctitud de cálculos |
| RF-18 | Integración | `django.test` + `APIClient` | Verificar registro automático de historial de cambios y filtrado |
| RF-20 | Integración | `django.test` + `APIClient` | Verificar API externa con autenticación por API Key y listado de prospectos |

Los 5 archivos de prueba se encuentran en `tests/sprint3/` del repositorio, rama `feature/Persona-5`.

| Archivo | RF | Clases de prueba | Tests |
|---|---|---|---|
| `test_rf05_login_attempts.py` | RF-05 | `RF05CP1RegistroIntentosTest`, `RF05CP2ListadoYPermisosTest` | 13 |
| `test_rf10_csv_export.py` | RF-10 | `RF10CP1EstructuraCSVTest`, `RF10CP2FiltrosEnExportacionTest` | 10 |
| `test_rf17_conversion_report.py` | RF-17 | `RF17CP1AccesoYEstructuraTest`, `RF17CP2ContadoresClientesTest`, `RF17CP3MetricasNotificacionesTest` | 22 |
| `test_rf18_change_history.py` | RF-18 | `RF18CP1RegistroAutomaticoTest`, `RF18CP2ListadoHistorialTest` | 14 |
| `test_rf20_external_api.py` | RF-20 | `RF20CP1HealthCheckTest`, `RF20CP2AutenticacionApiKeyTest`, `RF20CP3ContenidoProspectosTest`, `RF20CP4FiltrosYDetalleTest` | 20 |
| **Total** | | | **79** |

## Casos de Prueba por RF

### RF-05 — Bitácora de intentos de inicio de sesión (13 tests)

| CP | Descripción | Resultado |
|---|---|---|
| CP 1 | Login con contraseña incorrecta registra LoginAttempt(was_successful=False) | ✅ PASS |
| CP 1 | Login exitoso registra LoginAttempt(was_successful=True) | ✅ PASS |
| CP 1 | El campo username_attempted guarda el username enviado | ✅ PASS |
| CP 1 | Login con usuario inexistente también queda registrado | ✅ PASS |
| CP 1 | Login exitoso vincula el campo user al CustomUser autenticado | ✅ PASS |
| CP 2 | Admin GET /login-attempts/ → 200 OK | ✅ PASS |
| CP 2 | Listado contiene al menos los registros de setUp | ✅ PASS |
| CP 2 | Cada registro incluye: id, username_attempted, ip_address, was_successful, timestamp | ✅ PASS |
| CP 2 | Analista GET /login-attempts/ → 403 Forbidden | ✅ PASS |
| CP 2 | Asesor GET /login-attempts/ → 403 Forbidden | ✅ PASS |
| CP 2 | Sin autenticación → 401 Unauthorized | ✅ PASS |
| CP 2 | Filtro was_successful=true devuelve solo exitosos | ✅ PASS |
| CP 2 | Filtro was_successful=false devuelve solo fallidos | ✅ PASS |

### RF-10 — Exportación de registros a CSV (10 tests)

| CP | Descripción | Resultado |
|---|---|---|
| CP 1 | GET /clients/export/csv/ → 200 OK | ✅ PASS |
| CP 1 | Content-Type de la respuesta es text/csv | ✅ PASS |
| CP 1 | Content-Disposition incluye attachment y filename=clientes.csv | ✅ PASS |
| CP 1 | Primera fila del CSV contiene las columnas esperadas | ✅ PASS |
| CP 1 | CSV incluye una fila de datos por cada cliente | ✅ PASS |
| CP 1 | Número de filas coincide con total de clientes en BD | ✅ PASS |
| CP 1 | Sin autenticación → 401 Unauthorized | ✅ PASS |
| CP 2 | Filtro status=ACTIVE incluye activos y excluye inactivos | ✅ PASS |
| CP 2 | Filtro status=INACTIVE incluye solo inactivos | ✅ PASS |
| CP 2 | Filtro is_eligible=true incluye solo elegibles | ✅ PASS |

### RF-17 — Reportes de conversión (22 tests)

| CP | Descripción | Resultado |
|---|---|---|
| CP 1 | Admin GET /reports/conversion/ → 200 OK | ✅ PASS |
| CP 1 | Analista GET /reports/conversion/ → 200 OK | ✅ PASS |
| CP 1 | Sin autenticación → 401 Unauthorized | ✅ PASS |
| CP 1 | Respuesta incluye campos de resumen de clientes | ✅ PASS |
| CP 1 | Respuesta incluye métricas de conversión (conversion_rate, customers_contacted...) | ✅ PASS |
| CP 1 | Respuesta incluye contadores de notificaciones | ✅ PASS |
| CP 1 | Respuesta incluye métricas de conversaciones Si/No | ✅ PASS |
| CP 2 | total_clients = suma de todos los clientes | ✅ PASS |
| CP 2 | active_clients = clientes con status=ACTIVE | ✅ PASS |
| CP 2 | inactive_clients = clientes con status=INACTIVE | ✅ PASS |
| CP 2 | migrated_clients = clientes con status=MIGRATED | ✅ PASS |
| CP 2 | eligible_clients = clientes con is_eligible=True | ✅ PASS |
| CP 3 | total_notifications = total de NotificationLog creados | ✅ PASS |
| CP 3 | accepted = notificaciones con status=ACCEPTED | ✅ PASS |
| CP 3 | rejected = notificaciones con status=REJECTED | ✅ PASS |
| CP 3 | failed = notificaciones con status=FAILED | ✅ PASS |
| CP 3 | customers_contacted cuenta clientes únicos (excluye FAILED) | ✅ PASS |
| CP 3 | offers_sent excluye notificaciones con status=FAILED | ✅ PASS |
| CP 3 | interested = conversaciones con client_response=YES | ✅ PASS |
| CP 3 | not_interested = conversaciones con client_response=NO | ✅ PASS |
| CP 3 | acceptance_rate = 50% en escenario 1 SI / 1 NO | ✅ PASS |
| CP 3 | conversion_rate = 0 cuando ningún contactado tiene status=MIGRATED | ✅ PASS |

### RF-18 — Consulta de historial de cambios (14 tests)

| CP | Descripción | Resultado |
|---|---|---|
| CP 1 | PATCH de un campo genera al menos 1 entrada en ClientChangeLog | ✅ PASS |
| CP 1 | El log registra el valor anterior (old_value) del campo modificado | ✅ PASS |
| CP 1 | El log registra el nuevo valor (new_value) del campo modificado | ✅ PASS |
| CP 1 | field_name almacena la etiqueta legible (no el nombre de BD) | ✅ PASS |
| CP 1 | changed_by apunta al usuario que ejecutó el PATCH | ✅ PASS |
| CP 1 | PATCH sin cambios reales no genera entradas en ClientChangeLog | ✅ PASS |
| CP 1 | Modificar 2 campos genera al menos 2 entradas en ClientChangeLog | ✅ PASS |
| CP 2 | GET /change-logs/ → 200 OK | ✅ PASS |
| CP 2 | Listado contiene todos los logs creados | ✅ PASS |
| CP 2 | Cada entrada incluye: id, client, field_name, old_value, new_value, changed_at | ✅ PASS |
| CP 2 | Filtro client_id devuelve solo cambios del cliente indicado | ✅ PASS |
| CP 2 | Filtro client_id excluye registros de otros clientes | ✅ PASS |
| CP 2 | Filtro field_name filtra por coincidencia parcial | ✅ PASS |
| CP 2 | Sin autenticación → 401 Unauthorized | ✅ PASS |

### RF-20 — API REST para consulta externa (20 tests)

| CP | Descripción | Resultado |
|---|---|---|
| CP 1 | GET /external/status/ sin API Key → 200 OK (endpoint público) | ✅ PASS |
| CP 1 | Respuesta de status contiene {"status": "ok"} | ✅ PASS |
| CP 1 | Respuesta de status contiene campo version | ✅ PASS |
| CP 2 | X-API-Key válida → 200 OK | ✅ PASS |
| CP 2 | Sin header X-API-Key → 401 Unauthorized | ✅ PASS |
| CP 2 | X-API-Key con valor incorrecto → 401 Unauthorized | ✅ PASS |
| CP 2 | API Key inactiva (is_active=False) → 401 Unauthorized | ✅ PASS |
| CP 2 | last_used_at de la API Key se actualiza tras cada uso | ✅ PASS |
| CP 3 | Solo clientes con is_eligible=True aparecen en el listado | ✅ PASS |
| CP 3 | count refleja exactamente el número de clientes elegibles | ✅ PASS |
| CP 3 | Cada prospecto incluye campos para el CRM (phone_number, seniority_days...) | ✅ PASS |
| CP 3 | Todos los prospectos en la respuesta tienen is_eligible=True | ✅ PASS |
| CP 3 | seniority_days es mayor a cero para clientes con historial | ✅ PASS |
| CP 4 | Filtro status=ACTIVE incluye activos y excluye migrados | ✅ PASS |
| CP 4 | Filtro status=MIGRATED incluye migrados y excluye activos | ✅ PASS |
| CP 4 | GET /prospects/pk/ de cliente elegible → 200 con datos | ✅ PASS |
| CP 4 | GET /prospects/pk/ de cliente no elegible → 404 Not Found | ✅ PASS |
| CP 4 | GET /prospects/pk/ sin X-API-Key → 401 Unauthorized | ✅ PASS |

## Resultados de Ejecución