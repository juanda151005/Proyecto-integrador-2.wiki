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
| Costo total del proyecto (demo estudiantil) | $[X] COP |
| Tiempo promedio de análisis manual (antes) | [X] horas/semana |
| Tiempo promedio con SmartMigration (después) | [X] minutos/semana |
| Clientes elegibles identificados en prueba piloto | [X] clientes |
| Tasa de conversión estimada | [X]% |
| Ingreso adicional estimado por conversión | $[X] COP/mes |

## 6.2 Conclusión del Caso de Negocio

SmartMigration es viable técnica y operativamente. Técnicamente, el sistema fue construido con herramientas robustas y probadas, desplegado exitosamente en nube pública, y validado mediante pruebas funcionales y de usabilidad. Operativamente, el producto reduce significativamente el tiempo que los analistas de [nombre empresa] dedican a identificar clientes con potencial de migración prepago → postpago.

El análisis costo-beneficio indica que [conclusión específica: el proyecto se amortiza en X meses / genera un retorno positivo a partir de N conversiones mensuales]. En consecuencia, se recomienda la adopción de la herramienta como parte del proceso comercial de la empresa.

* * *

# Resultados Pruebas de Usabilidad

> Las pruebas fueron ejecutadas siguiendo el [Protocolo de Pruebas de Usabilidad](Sprint-2#protocolo-de-pruebas-de-usabilidad) definido en el Sprint 2.

## Participantes

| # | Perfil | Edad | Experiencia con software similar |
|---|---|---|---|
| P1 | [Perfil del usuario 1] | [X] | [Baja / Media / Alta] |
| P2 | [Perfil del usuario 2] | [X] | [Baja / Media / Alta] |
| P3 | [Perfil del usuario 3] | [X] | [Baja / Media / Alta] |

**Fecha de ejecución:** [DD de mes, YYYY]  
**Moderador:** [Nombre]  
**Observador:** [Nombre]

## Resultados por Hipótesis

### Hipótesis 1 — [Título]

_Si [descripción de la hipótesis], entonces [resultado esperado]._

**Tarea:** [Descripción de la tarea pedida al usuario]

| Participante | Tiempo (seg) | Errores | Completó | Observaciones |
|---|---|---|---|---|
| P1 | [X] | [X] | ✅ / ❌ | [Nota] |
| P2 | [X] | [X] | ✅ / ❌ | [Nota] |
| P3 | [X] | [X] | ✅ / ❌ | [Nota] |

**Conclusión:** [Hipótesis confirmada / refutada / parcialmente confirmada. Explicación.]

---

### Hipótesis 2 — [Título]

_Si [descripción de la hipótesis], entonces [resultado esperado]._

**Tarea:** [Descripción de la tarea pedida al usuario]

| Participante | Tiempo (seg) | Errores | Completó | Observaciones |
|---|---|---|---|---|
| P1 | [X] | [X] | ✅ / ❌ | [Nota] |
| P2 | [X] | [X] | ✅ / ❌ | [Nota] |
| P3 | [X] | [X] | ✅ / ❌ | [Nota] |

**Conclusión:** [Hipótesis confirmada / refutada / parcialmente confirmada. Explicación.]

---

### Hipótesis 3 — [Título]

_Si [descripción de la hipótesis], entonces [resultado esperado]._

**Tarea:** [Descripción de la tarea pedida al usuario]

| Participante | Tiempo (seg) | Errores | Completó | Observaciones |
|---|---|---|---|---|
| P1 | [X] | [X] | ✅ / ❌ | [Nota] |
| P2 | [X] | [X] | ✅ / ❌ | [Nota] |
| P3 | [X] | [X] | ✅ / ❌ | [Nota] |

**Conclusión:** [Hipótesis confirmada / refutada / parcialmente confirmada. Explicación.]

## Cuestionario SUS — Resultados

> Escala del 1 al 5 por pregunta. Preguntas impares suman directo (valor − 1), pares se invierten (5 − valor). Resultado × 2.5 = score sobre 100.

| Pregunta | P1 | P2 | P3 | Promedio |
|---|---|---|---|---|
| 1. Creo que me gustaría usar este sistema con frecuencia | [X] | [X] | [X] | [X] |
| 2. Encontré el sistema innecesariamente complejo | [X] | [X] | [X] | [X] |
| 3. Pensé que el sistema era fácil de usar | [X] | [X] | [X] | [X] |
| 4. Creo que necesitaría el apoyo de un técnico para usar este sistema | [X] | [X] | [X] | [X] |
| 5. Las funciones del sistema estaban bien integradas | [X] | [X] | [X] | [X] |
| 6. Había demasiada inconsistencia en el sistema | [X] | [X] | [X] | [X] |
| 7. La mayoría de personas aprendería a usar este sistema rápidamente | [X] | [X] | [X] | [X] |
| 8. Encontré el sistema muy incómodo de usar | [X] | [X] | [X] | [X] |
| 9. Me sentí muy seguro usando el sistema | [X] | [X] | [X] | [X] |
| 10. Necesité aprender muchas cosas antes de manejar este sistema | [X] | [X] | [X] | [X] |
| **Score SUS** | **[X]** | **[X]** | **[X]** | **[X] / 100** |

**Interpretación:** [Excelente (≥85) / Bueno (71–84) / Regular (50–70) / Pobre (<50)] — [Breve análisis del resultado]

## Ajustes Derivados de las Pruebas

| Ajuste | Complejidad | Estado |
|---|---|---|
| [Descripción del ajuste 1] | Baja — aplicado antes de entrega | ✅ Implementado |
| [Descripción del ajuste 2] | Alta — requeriría Sprint 4 | 📋 Historia de usuario planeada |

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
| RF-[X] | [Descripción HU 1] | ✅ Completada |
| RF-[X] | [Descripción HU 2] | ✅ Completada |
| RF-[X] | [Descripción HU 3] | ✅ Completada |
| RF-13 | Evaluación masiva de elegibilidad (antigüedad ≥ 60 días) | ✅ Completada |
| RF-[X] | Importación de clientes desde CSV/Excel | ✅ Completada |
| RF-[X] | Gestión de conversaciones por cliente | ✅ Completada |
| RF-[X] | Selector de plan en perfil de cliente | ✅ Completada |

## Gestión Técnica

**Rama principal del sprint:** `feature/Persona-5`  
**Repositorio:** [https://github.com/juanda151005/Proyecto-integrador-2](https://github.com/juanda151005/Proyecto-integrador-2)

### Commits Representativos

| Commit | Descripción |
|---|---|
| `feat` | Implementar conversaciones, importación CSV/Excel y selector de plan en clientes |
| `feat` | Implementar comando de evaluación masiva y señales para elegibilidad (RF13) |
| `fix(RF13)` | Cambiar criterio de elegibilidad a antigüedad ≥ 60 días |

### Pull Requests del Sprint

| PR | Título | Estado |
|---|---|---|
| #[X] | [Título del PR] | ✅ Merged |
| #[X] | [Título del PR] | ✅ Merged |

* * *

# Pruebas Automáticas

## Estrategia de Pruebas

| RF | Tipo de Prueba | Herramienta | Justificación |
|---|---|---|---|
| RF-02 | Funcional | `django.test` + `APIClient` | Verificar ciclo completo de autenticación JWT y RBAC |
| RF-06 | Integración | `django.test` + `APIClient` | Verificar importación masiva CSV: upsert, validaciones y permisos |
| RF-13 | Integración | `django.test` + `APIClient` | Verificar motor de elegibilidad individual y masiva (≥ 60 días) |
| RF-15 | Integración | `django.test` + `APIClient` | Verificar gestión de conversaciones y webhook Twilio |

Los 4 archivos de prueba se encuentran en `tests/sprint3/` del repositorio, rama `feature/Persona-5`.

| Archivo | RF | Clases de prueba | Tests |
|---|---|---|---|
| `test_rf02_jwt_auth.py` | RF-02 | `RF02CP11LoginExitosoTest`, `RF02CP12CredencialesInvalidasTest`, `RF02AccesoEndpointsProtegidosTest` | 13 |
| `test_rf06_csv_import.py` | RF-06 | `RF06CP1ImportacionExitosaTest`, `RF06CP2UpsertClientesExistentesTest`, `RF06CP3FilasInvalidasTest`, `RF06CP4ValidacionesArchivoYPermisosTest` | 13 |
| `test_rf13_bulk_eligibility.py` | RF-13 | `RF13CP11EvaluacionIndividualElegibleTest`, `RF13CP12EvaluacionIndividualNoElegibleTest`, `RF13CP2EvaluacionMasivaTest` | 14 |
| `test_rf15_conversations.py` | RF-15 | `RF15CP1CreacionConversacionTest`, `RF15CP2ListadoConversacionesTest`, `RF15CP3ActualizacionConversacionTest`, `RF15CP4WebhookTwilioTest` | 17 |
| **Total** | | | **57** |

## Casos de Prueba por RF

### RF-02 — Autenticación JWT con RBAC (13 tests)

| CP | Descripción | Resultado |
|---|---|---|
| CP 1.1 | Login con credenciales válidas retorna access + refresh tokens | ✅ PASS |
| CP 1.1 | Access token no es vacío | ✅ PASS |
| CP 1.1 | Refresh token no es vacío | ✅ PASS |
| CP 1.1 | Access token permite acceder a endpoint protegido | ✅ PASS |
| CP 1.1 | Refresh token emite nuevo access token | ✅ PASS |
| CP 1.2 | Contraseña incorrecta → 401 Unauthorized | ✅ PASS |
| CP 1.2 | Usuario inexistente → 401 Unauthorized | ✅ PASS |
| CP 1.2 | Credenciales vacías → 400/401 | ✅ PASS |
| CP 1.2 | Respuesta de error no contiene tokens | ✅ PASS |
| CP 2 | Sin token → 401 | ✅ PASS |
| CP 2 | Token malformado → 401 | ✅ PASS |
| CP 2 | Token válido permite acceso a endpoint protegido | ✅ PASS |
| CP 2 | Respuesta de login incluye campo access | ✅ PASS |

### RF-06 — Importación masiva CSV (13 tests)

| CP | Descripción | Resultado |
|---|---|---|
| CP 1 | CSV válido retorna 200 OK | ✅ PASS |
| CP 1 | CSV crea clientes en la base de datos | ✅ PASS |
| CP 1 | Respuesta incluye created, updated, error_count, errors | ✅ PASS |
| CP 1 | CSV con codigo_plan válido asigna el plan al cliente | ✅ PASS |
| CP 2 | Cliente existente (mismo phone_number) se actualiza, no se duplica | ✅ PASS |
| CP 2 | Mezcla de clientes nuevos y existentes: created=1, updated=1 | ✅ PASS |
| CP 3 | Fila con teléfono inválido (menos de 10 dígitos) reporta error sin abortar | ✅ PASS |
| CP 3 | Fila con codigo_plan inexistente reporta error sin abortar | ✅ PASS |
| CP 4 | POST sin campo file → 400 Bad Request | ✅ PASS |
| CP 4 | Archivo .txt (formato no soportado) → 400 Bad Request | ✅ PASS |
| CP 4 | Sin autenticación → 401 Unauthorized | ✅ PASS |
| CP 4 | Rol Asesor (AGENT) tiene permiso para importar → 200 OK | ✅ PASS |
| CP 4 | Rol Admin tiene permiso para importar → 200 OK | ✅ PASS |

### RF-13 — Evaluación masiva de elegibilidad (14 tests)

| CP | Descripción | Resultado |
|---|---|---|
| CP 1.1 | Evaluación individual de cliente elegible (≥ 60 días) → 200 | ✅ PASS |
| CP 1.1 | Cliente con 65 días → is_eligible=True en respuesta | ✅ PASS |
| CP 1.1 | Resultado se persiste en BD (is_eligible=True) | ✅ PASS |
| CP 1.1 | Respuesta contiene client_id, phone_number, is_eligible, reason | ✅ PASS |
| CP 1.1 | Cliente con exactamente 60 días → elegible | ✅ PASS |
| CP 1.2 | Cliente con 59 días → is_eligible=False | ✅ PASS |
| CP 1.2 | is_eligible=False se persiste en BD | ✅ PASS |
| CP 1.2 | client_id inexistente → 404 Not Found | ✅ PASS |
| CP 2 | evaluate_all=true → 200 OK | ✅ PASS |
| CP 2 | Respuesta es una lista de resultados | ✅ PASS |
| CP 2 | Solo clientes ACTIVE son evaluados (INACTIVE y MIGRATED excluidos) | ✅ PASS |
| CP 2 | Clientes ≥ 60 días marcados elegibles; menores de 60, no | ✅ PASS |
| CP 2 | evaluate_all actualiza is_eligible en BD para todos | ✅ PASS |
| CP 2 | Sin autenticación → 401 Unauthorized | ✅ PASS |

### RF-15 — Gestión de conversaciones (17 tests)

| CP | Descripción | Resultado |
|---|---|---|
| CP 1 | Conversación se crea en BD con estado OPEN | ✅ PASS |
| CP 1 | Nueva conversación inicia con had_response=False y client_response vacío | ✅ PASS |
| CP 1 | Conversación con respuesta YES se persiste correctamente | ✅ PASS |
| CP 1 | Conversación con respuesta NO y estado CLOSED | ✅ PASS |
| CP 1 | Relación OneToOne impide dos conversaciones para la misma notificación | ✅ PASS |
| CP 2 | Analista puede listar conversaciones → 200 | ✅ PASS |
| CP 2 | Admin puede listar conversaciones → 200 | ✅ PASS |
| CP 2 | Listado contiene la conversación creada | ✅ PASS |
| CP 2 | Sin autenticación → 401 Unauthorized | ✅ PASS |
| CP 3 | PATCH con notes → 200 y notas guardadas en BD | ✅ PASS |
| CP 3 | PATCH status=CLOSED → conversación cerrada en BD | ✅ PASS |
| CP 3 | GET /conversations/pk/ → 200 con datos de la conversación | ✅ PASS |
| CP 4 | Webhook: "si me interesa" → Conversation(YES, OPEN) + ACCEPTED | ✅ PASS |
| CP 4 | Webhook: "no gracias" → Conversation(NO, CLOSED) + REJECTED | ✅ PASS |
| CP 4 | Webhook de número desconocido → 200 (ignorado sin error) | ✅ PASS |
| CP 4 | Webhook con texto no reconocido → 200, sin cambios en notificación | ✅ PASS |
| CP 4 | Webhook es público (AllowAny) — no requiere autenticación | ✅ PASS |

## Resultados de Ejecución

```
$ python manage.py test tests/sprint3 --settings=config.settings.dev

Found 57 tests.
.........................................................
----------------------------------------------------------------------
Ran 57 tests in 45.075s

OK
```

**Total: 57 pruebas ejecutadas — 0 fallos — 0 errores**

## Reporte de Errores Encontrados Durante el Desarrollo

| ID | RF | Tipo | Descripción | Severidad | Estado |
|---|---|---|---|---|---|
| ERR-01 | RF-06 | Bug | io.BytesIO no tiene atributo .name; ClientImportView lo requería para detectar el formato del archivo. Se corrigió asignando byte_buffer.name = filename en el helper _build_csv(). | Media | ✅ Resuelto |
| ERR-02 | RF-06 | Corrección de supuesto | La prueba asumía que el rol AGENT (Asesor) recibiría 403 en importación. La clase IsAdminOrAnalyst permite también el rol AGENT, por lo que el comportamiento correcto es 200. Se ajustó la expectativa del test. | Baja | ✅ Resuelto |

* * *

# Ceremonias Ágiles

## Sprint Planning

**Fecha:** [DD de mes, YYYY]  
**Duración:** [X horas]  
**Sprint Goal definido:** _[Enunciado del sprint goal]_

| Historia de Usuario | Puntos de historia | Asignado a |
|---|---|---|
| [HU 1] | [X] | [Nombre] |
| [HU 2] | [X] | [Nombre] |
| [HU 3] | [X] | [Nombre] |

[Evidencia — foto / captura de pantalla]  
![Sprint Planning](URL_evidencia_planning)

* * *

## Daily Scrums

| Semana | Fecha | ¿Qué hice? | ¿Qué haré? | ¿Impedimentos? |
|---|---|---|---|---|
| 1 | [DD/MM] | [Resumen] | [Resumen] | [Ninguno / Descripción] |
| 2 | [DD/MM] | [Resumen] | [Resumen] | [Ninguno / Descripción] |
| 3 | [DD/MM] | [Resumen] | [Resumen] | [Ninguno / Descripción] |
| 4 | [DD/MM] | [Resumen] | [Resumen] | [Ninguno / Descripción] |

[Evidencias de grabaciones / actas]  
- [Semana 1 — Grabación](URL)
- [Semana 2 — Grabación](URL)

* * *

## Sprint Review

**Fecha:** [DD de mes, YYYY]  
**Asistentes:** Equipo + [nombre cliente / stakeholder]

### Demo realizada

| Funcionalidad demostrada | Aceptada por el cliente |
|---|---|
| Evaluación masiva de elegibilidad | ✅ / ❌ |
| Importación CSV/Excel | ✅ / ❌ |
| Gestión de conversaciones | ✅ / ❌ |
| Aplicación desplegada en nube | ✅ / ❌ |

**Feedback del cliente:** [Resumen de los comentarios recibidos]

[Evidencia — foto / captura de pantalla]  
![Sprint Review](URL_evidencia_review)

* * *

## Sprint Retrospective

**Fecha:** [DD de mes, YYYY]

| Categoría | Observación |
|---|---|
| ✅ ¿Qué salió bien? | [Elemento 1] |
| ✅ ¿Qué salió bien? | [Elemento 2] |
| ⚠️ ¿Qué mejorar? | [Elemento 1] |
| ⚠️ ¿Qué mejorar? | [Elemento 2] |
| 🔧 Acción de mejora | [Acción concreta para un hipotético Sprint 4] |

[Evidencia — foto / captura de pantalla]  
![Sprint Retrospective](URL_evidencia_retro)

* * *

## Reportes Semanales

### Semana 1 — [DD al DD de mes]

[Resumen de avances, reuniones y decisiones tomadas durante la semana]

### Semana 2 — [DD al DD de mes]

[Resumen de avances, reuniones y decisiones tomadas durante la semana]

### Semana 3 — [DD al DD de mes]

[Resumen de avances, reuniones y decisiones tomadas durante la semana]

### Semana 4 — [DD al DD de mes]

[Resumen de avances, reuniones y decisiones tomadas durante la semana]
