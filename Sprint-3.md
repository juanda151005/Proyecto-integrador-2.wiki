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

* * *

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

**Tarea:** Eliminar el registro del cliente “Cliente Prueba 01” del sistema.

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

**Tarea:** Encontrar el listado de clientes marcados como “Elegibles” y verificar cuántos de ellos llevan más de 60 días con la línea activa según su fecha de activación.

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

**Tarea:** Actualizar el nombre a “Usuario Prueba Actualizado” y el número de teléfono a 3001234567 en la sección de perfil.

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

* * *

# Manual de Usuario

> El manual completo está disponible en: **[enlace al video / documento / sección de la app]**

A continuación se presenta un resumen de los flujos principales.

## Acceso al Sistema

1. Ingresar a [URL de la aplicación].
2. Introducir usuario y contraseña asignados por el administrador.
3. El sistema redirige al dashboard principal según el rol del usuario.

![Pantalla de login](URL_captura_login)

## Módulo de Clientes

### Registrar un cliente manualmente
1. Ir a **Clientes → Nuevo cliente**.
2. Completar los campos: nombre, número de línea, fecha de activación, plan.
3. Hacer clic en **Guardar**.

![Formulario nuevo cliente](URL_captura_cliente)

### Importar clientes desde CSV/Excel
1. Ir a **Clientes → Importar**.
2. Seleccionar el archivo `.csv` o `.xlsx` con el formato requerido.
3. Revisar la previsualización y confirmar la importación.

> **Formato del archivo:** Las columnas requeridas son: `nombre`, `numero_linea`, `fecha_activacion`, `plan`. [Descargar plantilla aquí](URL_plantilla)

![Pantalla de importación](URL_captura_importacion)

## Módulo de Elegibilidad

### Evaluar elegibilidad de un cliente individual
1. Abrir el perfil del cliente.
2. En la sección **Elegibilidad**, hacer clic en **Evaluar**.
3. El sistema muestra el resultado: ✅ Elegible (antigüedad ≥ 60 días) o ❌ No elegible.

### Evaluación masiva de clientes
1. Ir a **Evaluación → Evaluación Masiva**.
2. Seleccionar el rango de clientes o dejar en blanco para evaluar todos.
3. Hacer clic en **Ejecutar evaluación**.
4. Descargar el reporte generado en formato CSV.

![Evaluación masiva](URL_captura_evaluacion_masiva)

## Módulo de Conversaciones

1. Ir a **Conversaciones**.
2. Seleccionar el cliente elegible a contactar.
3. Registrar el resultado de la conversación: **Interesado / No interesado / Pendiente**.
4. Agregar notas adicionales y guardar.

![Módulo de conversaciones](URL_captura_conversaciones)

## Roles y Permisos

| Rol | Puede ver clientes | Puede evaluar | Puede gestionar usuarios | Puede importar |
|---|---|---|---|---|
| Administrador | ✅ | ✅ | ✅ | ✅ |
| Analista | ✅ | ✅ | ❌ | ✅ |

* * *

# Despliegue de la Aplicación

> **Aplicación disponible en:** [https://URL-de-la-app](https://URL-de-la-app)

## Arquitectura de Despliegue

| Componente | Tecnología | Proveedor |
|---|---|---|


## Proceso de Despliegue

### Preparación

```bash
# Instalar dependencias
pip install -r requirements.txt

# Aplicar migraciones
python manage.py migrate

# Recolectar archivos estáticos
python manage.py collectstatic --noinput
```

### Variables de Entorno Requeridas

| Variable | Descripción |
|---|---|
| `SECRET_KEY` | Clave secreta de Django |
| `DEBUG` | `False` en producción |
| `DATABASE_URL` | URL de conexión a MySQL |
| `ALLOWED_HOSTS` | Dominio(s) permitidos |

### Pasos de Despliegue en [Nombre del Proveedor]

1. [Paso 1: Crear el servicio / conectar el repositorio]
2. [Paso 2: Configurar las variables de entorno]
3. [Paso 3: Ejecutar el build / deploy]
4. [Paso 4: Verificar que la app responde en la URL pública]

![Captura del panel de despliegue](URL_captura_deploy)

## Verificación de Accesibilidad

- [ ] La URL pública responde con HTTP 200.
- [ ] El endpoint `/api/health/` retorna `{"status": "ok"}`.
- [ ] El login funciona correctamente desde la URL pública.
- [ ] La importación CSV funciona en el entorno de producción.

* * *

# Desarrollo Sprint 3

## Historias de Usuario

| ID | Historia de Usuario | Estado |
|---|---|---|
| RF-05 | Bitácora de intentos de inicio de sesión | ✅ Completada |
| RF-10 | Exportación de registros a CSV | ✅ Completada |
| RF-17 | Reportes de conversión | ✅ Completada |
| RF-18 | Consulta de historial de cambios| ✅ Completada |
| RF-20 | API REST para consulta externa | ✅ Completada |


* * *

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

```
$ python manage.py test tests/sprint3 --settings=config.settings.dev

Found 79 tests.
...............................................................................
----------------------------------------------------------------------
Ran 79 tests in 43.048s

OK
```

**Total: 79 pruebas ejecutadas — 0 fallos — 0 errores**

## Reporte de Errores Encontrados Durante el Desarrollo

| ID | RF | Tipo | Descripción | Severidad | Estado |
|---|---|---|---|---|---|
| ERR-01 | RF-10 | Bug de prueba | Clientes con ≥60 días eran marcados elegibles por el signal de RF15 durante setUp, rompiendo el filtro is_eligible en el CSV. Se corrigió usando days_ago=30 para clientes no elegibles en los tests. | Baja | ✅ Resuelto |
| ERR-02 | RF-17 | Bug de prueba | El contador eligible_clients retornaba 4 en lugar de 1 por la misma causa que ERR-01. Se ajustó days_ago en el setUp de RF17. | Baja | ✅ Resuelto |
| ERR-03 | RF-18 | Bug de prueba | El log más reciente (por -changed_at) era el del signal (changed_by=None) en lugar del del PATCH (changed_by=analyst). Se corrigió filtrando por field_name y changed_by en los asserts. | Baja | ✅ Resuelto |
| ERR-04 | RF-20 | Bug de prueba | Clientes marcados como no elegibles con days_ago=90 eran convertidos a elegibles por el signal, causando 200 en lugar de 404 en el endpoint de detalle. Se corrigió usando days_ago=30. | Baja | ✅ Resuelto |

* * *

# Ceremonias Ágiles

## Reportes Semanales

### Semana 1 — [DD al DD de mes]

[Resumen de avances, reuniones y decisiones tomadas durante la semana]

### Semana 2 — [DD al DD de mes]

[Resumen de avances, reuniones y decisiones tomadas durante la semana]

### Semana 3 — [DD al DD de mes]

[Resumen de avances, reuniones y decisiones tomadas durante la semana]

### Semana 4 — [DD al DD de mes]

[Resumen de avances, reuniones y decisiones tomadas durante la semana]
