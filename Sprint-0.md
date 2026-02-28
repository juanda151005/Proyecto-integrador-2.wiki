# Sección 1. Contexto del Proyecto

## Descripción del problema y su solución software

### Problema

# Proyecto: Sistema Inteligente de Migración de Clientes Prepago a Postpago

## 🧩 Descripción del Proyecto

El proyecto consiste en el desarrollo de un sistema inteligente de análisis y notificación automática cuyo objetivo es identificar clientes de planes prepago con alto potencial de migración a planes postpago, contactarlos de manera automatizada y registrar su intención de cambio.

El sistema analizará periódicamente el comportamiento de los clientes (frecuencia de recargas, gasto mensual promedio, consumo de servicios y antigüedad) mediante un motor de reglas de negocio configurable. Con base en este análisis, determinará cuáles usuarios son elegibles para recibir una oferta de migración.

Una vez identificado un cliente potencial, el sistema enviará una notificación automática vía WhatsApp o SMS utilizando un proveedor como Twilio, invitándolo a cambiar a un plan postpago.

El flujo de interacción será simple y controlado:

- ✅ **Si el cliente responde “Sí”**, el sistema registrará su información como prospecto y almacenará sus datos en la base de datos para que un asesor comercial pueda contactarlo posteriormente y finalizar el proceso de migración.

- ❌ **Si el cliente responde “No”**, el sistema registrará la respuesta y actualizará su estado como “No interesado” en el período actual. Sin embargo, el cliente podrá ser reevaluado automáticamente el mes siguiente y, si continúa cumpliendo los criterios de elegibilidad, recibirá nuevamente la oferta, brindándole una nueva oportunidad de migración en futuras campañas.

Este enfoque permite una estrategia de contacto periódica, no invasiva y basada en comportamiento real del cliente.

El sistema también incluirá un panel administrativo que permitirá visualizar métricas como:

- Número de clientes evaluados  
- Número de ofertas enviadas  
- Tasa de aceptación  
- Tasa de rechazo  
- Total de prospectos generados  
- Reintentos realizados por cliente  

---

## 🎯 Objetivo Principal

Incrementar la tasa de migración de clientes prepago a postpago mediante un sistema automatizado que identifique oportunidades de negocio, envíe ofertas personalizadas, gestione reintentos mensuales y registre prospectos estructurados para su posterior gestión comercial.

## Personas y roles del proyecto


| Nombre       | Correo institucional                                          | Rol en el proyecto            |
|--------------|---------------------------------------------------------------|-------------------------------|
| Santiago Sabogal Lozano | ssabogall@eafit.edu.co                                          | Líder del proyecto / Analista |
| Juan David Velásquez Restrepo | jdvelasqu2@eafit.edu.co                                          | Desarrollador backend                 |
| Esteban Salazar Orozco | esalazaro@eafit.edu.co                                          | Diseñador / UX                |
| Emmanuel Castañeda Cano | ecastanedc@eafit.edu.co                                          | Analista de negocio           |
| Integrante 5 | correo5@eafit.edu.co                                          | Documentador / Tester         |



## Público objetivo y contexto

## 👥 Público Objetivo

### 🏢 Público Interno (Empresa)

El sistema está dirigido principalmente al área comercial y de marketing de la empresa de telecomunicaciones. 

Incluye:

- Gerentes comerciales
- Analistas de negocio
- Equipo de marketing
- Asesores de ventas

Este grupo utilizará el sistema para:

- Identificar clientes con alto potencial de migración.
- Monitorear métricas de desempeño (tasa de aceptación, rechazos, prospectos generados).
- Gestionar prospectos interesados.
- Optimizar campañas de conversión de prepago a postpago.

El sistema les permitirá tomar decisiones basadas en datos y automatizar procesos que actualmente podrían ser manuales.

---

### 📱 Público Externo (Clientes Finales)

El público externo está conformado por clientes de planes prepago que:

- Tienen alta frecuencia de recargas.
- Presentan un gasto mensual constante o creciente.
- Tienen cierta antigüedad como clientes.
- Utilizan activamente los servicios móviles.

Estos usuarios representan oportunidades reales de migración a planes postpago debido a su comportamiento de consumo.

El sistema busca ofrecerles una alternativa más conveniente y personalizada, sin ser invasivo, brindándoles la posibilidad de aceptar o rechazar la oferta de manera simple y directa.

## Sistemas y hardware que interactúan con el sistema

- **WhatsApp y página web del agente:** Canales digitales mediante los cuales el cliente interactúa con el Agente de Ventas en Línea, recibe información y envía sus datos.  
- **Sistema interno de CRM de la empresa:** Plataforma donde se registran los datos del cliente, su interés en el servicio y el estado del proceso comercial (generación de leads).  
- **Agenda de asesores comerciales humanos:** Sistema utilizado para gestionar la disponibilidad de los asesores y programar llamadas de seguimiento con los clientes interesados.

## Usuario
<img width="1024" height="768" alt="Black and White Simple Empathy Map Brainstorm" src="https://github.com/user-attachments/assets/3767150d-6fa2-4cc7-b5e7-d4757e85117d" />

### Administrador
<img width="1024" height="768" alt="Diagrama de empatia desde el punto de vista del administrador" src="https://github.com/user-attachments/assets/f6250fbe-acaf-4ad6-a3b7-531280d19481" />



### Descripción del proceso de interacción
<img width="1920" height="1080" alt="Texto del párrafo" src="https://github.com/user-attachments/assets/0ea48137-ff44-4439-b73b-7e2c2eaedce4" />


## Glosario de términos

- **Agente Virtual:** Software con inteligencia artificial diseñado para interactuar con clientes.  
- **Código QR:** Imagen escaneable que redirige a una página web o chat.  
- **CRM (Customer Relationship Management):** Sistema para gestionar información de clientes y ventas.  
- **Asesor Comercial:** Persona encargada de cerrar ventas.  
- **Proceso comercial:** Conjunto de pasos para convertir a un interesado en cliente.  
- **Automatización:** Uso de tecnología para realizar tareas sin intervención humana.  
- **Atención 24/7:** Servicio disponible las 24 horas del día, los 7 días de la semana.  
- **Lead:** Cliente potencial interesado en un servicio.  
- **Canal digital:** Medio de comunicación como WhatsApp o página web.



---

# Sección 2. Determinación de necesidades

## Requisitos funcionales
Los requisitos, se determinaron, a parti de la reunion hecho con el product owner y luego una reunion entre todos los integrantes del equipo que podian estar en ese momento, ademas utilizamos una pagina llamada [planing poker](https://planningpokeronline.com/nmCkYyaPPYJP0msuFBSd/), la cual permite determinar que tan importantes son los requisitos.

<img width="1173" height="642" alt="image" src="https://github.com/user-attachments/assets/6b0351de-0d8c-47e9-b13d-ad9bbdbf2080" />

## Análisis de la competencia

| Aplicación | Empresa    | Costo típico                    | Enfoque                      | Diferencia principal con la solución propuesta                                  |
| ---------- | ---------- | ------------------------------- | ---------------------------- | -------------------------------------------------------------------------------- |
| Wati.io    | Wati       | Planes mensuales (decenas USD+) | Automatización WhatsApp      | Solución comercial general; la solución propuesta ofrece IA generativa contextualizada |
| Tidio      | Tidio      | ~$24–749+/mes                   | Chat + bots / automatización | Menor control profundo de IA y reglas del negocio                                |
| Respond.io | Respond.io | Planes mensuales escalables     | Omnicanal + automatización   | Mayor enfoque en multicanal que en IA avanzada contextual                         |

**Diferenciador**

Las tres aplicaciones tienen funcionalidades similares al proyecto — como chat automatizado, gestión de mensajes y automatización de conversaciones — pero ninguna ofrece exactamente el mismo nivel de control con IA generativa integrada directamente (Azure OpenAI) y la gestión interna de datos y métricas que proponemos.

---

# Sección 3. User Story Mapping y Backlog del Producto

## Story Mapping

<img width="1200" height="600" alt="user story mapping" src="https://github.com/user-attachments/assets/1b62b745-98f3-4a27-bdbe-afbe0b83666c" />

## Backlog del Producto
- [Backlog](https://github.com/users/juanda151005/projects/7)

## Sprint 1 – Fundamentos del Sistema de Evaluación y Notificación

### FR-01 – Diseño e implementación de base de datos

| Campo | Descripción |
|------|------------|
| **Historia de Usuario** | Como empresa, quiero almacenar información estructurada de clientes prepago para poder analizarlos y evaluar su elegibilidad de migración. |
| **Sprint** | Sprint 1 |
| **Lista de tareas** | - Diseñar modelo entidad-relación.<br>- Crear tablas: clientes, recargas, evaluaciones, estados y prospectos.<br>- Implementar relaciones y llaves foráneas.<br>- Validar integridad de datos. |
| **Criterios de Aceptación** | - Las tablas están creadas correctamente.<br>- Se pueden insertar y consultar registros.<br>- Las relaciones entre tablas funcionan sin errores. |
| **Estimación de esfuerzo** | 5 puntos |
| **Responsable** | (Asignar responsable) |

---

### FR-02 – Motor de reglas de negocio para elegibilidad

| Campo | Descripción |
|------|------------|
| **Historia de Usuario** | Como empresa, quiero evaluar automáticamente el comportamiento de los clientes para identificar cuáles pueden migrar a postpago. |
| **Sprint** | Sprint 1 |
| **Lista de tareas** | - Definir criterios de evaluación (recargas, gasto promedio, antigüedad, consumo).<br>- Implementar servicio de evaluación.<br>- Permitir configuración básica de parámetros.<br>- Manejar resultados elegible / no elegible. |
| **Criterios de Aceptación** | - El sistema evalúa clientes correctamente.<br>- Se clasifica cada cliente como elegible o no elegible.<br>- Los criterios pueden modificarse sin alterar toda la lógica. |
| **Estimación de esfuerzo** | 5 puntos |
| **Responsable** | (Asignar responsable) |

---

### FR-03 – Ejecución automática periódica de evaluación

| Campo | Descripción |
|------|------------|
| **Historia de Usuario** | Como empresa, quiero que el sistema evalúe clientes automáticamente cada mes sin intervención manual. |
| **Sprint** | Sprint 1 |
| **Lista de tareas** | - Implementar tarea programada (cron job o scheduler).<br>- Configurar periodicidad mensual.<br>- Registrar ejecución en logs.<br>- Manejar errores de ejecución. |
| **Criterios de Aceptación** | - La evaluación se ejecuta automáticamente en la fecha programada.<br>- Se generan logs de ejecución.<br>- En caso de error, se registra y notifica. |
| **Estimación de esfuerzo** | 3 puntos |
| **Responsable** | (Asignar responsable) |

---

### FR-04 – Envío automático de oferta vía WhatsApp/SMS

| Campo | Descripción |
|------|------------|
| **Historia de Usuario** | Como empresa, quiero enviar automáticamente una oferta de migración a los clientes elegibles. |
| **Sprint** | Sprint 1 |
| **Lista de tareas** | - Configurar cuenta en Twilio.<br>- Implementar envío de mensajes vía API.<br>- Crear plantilla de mensaje de oferta.<br>- Validar confirmación de entrega. |
| **Criterios de Aceptación** | - El sistema envía mensajes solo a clientes elegibles.<br>- El cliente recibe la oferta vía WhatsApp o SMS.<br>- Se registra el estado del envío. |
| **Estimación de esfuerzo** | 4 puntos |
| **Responsable** | (Asignar responsable) |

---

### FR-05 – Registro de respuestas del cliente

| Campo | Descripción |
|------|------------|
| **Historia de Usuario** | Como empresa, quiero registrar si el cliente acepta o rechaza la oferta para hacer seguimiento comercial. |
| **Sprint** | Sprint 1 |
| **Lista de tareas** | - Crear endpoint webhook para recibir respuestas.<br>- Validar respuesta (“Sí” / “No”).<br>- Actualizar estado del cliente.<br>- Guardar histórico de respuestas. |
| **Criterios de Aceptación** | - El sistema recibe respuestas correctamente.<br>- Se actualiza el estado del cliente según su decisión.<br>- Las respuestas quedan almacenadas con fecha y hora. |
| **Estimación de esfuerzo** | 4 puntos |
| **Responsable** | (Asignar responsable) |

---

### FR-06 – Gestión de prospectos interesados

| Campo | Descripción |
|------|------------|
| **Historia de Usuario** | Como asesor comercial, quiero acceder a la lista de clientes que aceptaron la oferta para contactarlos. |
| **Sprint** | Sprint 1 |
| **Lista de tareas** | - Crear tabla de prospectos.<br>- Registrar automáticamente clientes que respondan “Sí”.<br>- Crear consulta/listado básico de prospectos. |
| **Criterios de Aceptación** | - Los clientes que aceptan se almacenan como prospectos.<br>- Se puede consultar el listado de interesados.<br>- Cada registro incluye datos de contacto y fecha de aceptación. |
| **Estimación de esfuerzo** | 3 puntos |
| **Responsable** | (Asignar responsable) |

### Evidencias del plannig poker
<img width="1200" height="450" alt="image" src="https://github.com/user-attachments/assets/381c4a39-1ca3-4be2-a27a-b2033cedbdf9" />

---

# Diseño de la Arquitectura

## Alcance del MVP
# 🚀 MVP – Sistema Inteligente de Migración de Clientes Prepago a Postpago

---

## 1. Contexto del MVP

El sistema está diseñado para una empresa de telecomunicaciones con una base activa de clientes en modalidad prepago.

Se ha identificado que un segmento de estos clientes presenta patrones de consumo estables (recargas frecuentes, gasto mensual constante y antigüedad significativa) que los convierten en candidatos potenciales para migrar a planes postpago.

Actualmente, la empresa no cuenta con un mecanismo automatizado para:

- Identificar sistemáticamente estos clientes.
- Contactarlos de forma proactiva.
- Medir su intención de migración.

El MVP busca validar que un sistema automatizado puede generar prospectos reales y medibles para el área comercial.

---

# 2. Funcionalidades Incluidas en el MVP

## 2.1 Evaluación Automatizada de Clientes

- Base de datos estructurada de clientes prepago.
- Motor básico de reglas de negocio (hardcodeado en esta fase).
- Clasificación automática:
  - Elegible
  - No elegible
- Ejecución periódica mediante proceso programado (mensual o manual).

---

## 2.2 Envío Automático de Oferta

- Integración con proveedor de mensajería (WhatsApp o SMS).
- Envío automático únicamente a clientes elegibles.
- Registro de estado del mensaje:
  - Enviado
  - Entregado
  - Fallido

Mensaje tipo:

> "Hemos notado que puedes beneficiarte de un plan postpago. ¿Te interesa cambiar? Responde SI o NO."

---

## 2.3 Recepción y Registro de Respuestas

- Webhook para recepción de mensajes entrantes.
- Validación de respuestas:
  - “SI” → Prospecto interesado
  - “NO” → No interesado
- Actualización automática del estado del cliente.
- Registro con fecha y hora.

---

## 2.4 Generación de Prospectos

- Creación automática de registro en tabla de prospectos.
- Consulta básica de clientes interesados.
- Exportación simple (consulta o archivo).

---

# 3. Roles del Sistema

## 📱 Cliente Prepago
Recibe la oferta automática y decide aceptar o rechazar la migración.

## 👨‍💼 Asesor Comercial
Accede al listado de prospectos generados y realiza contacto manual para cerrar la migración.

## 👨‍💻 Administrador del Sistema
Supervisa la ejecución del proceso de evaluación y consulta resultados generales.

---

# 4. Flujo General del MVP

1. El sistema evalúa la base de clientes prepago.
2. Clasifica clientes elegibles.
3. Envía oferta automática vía WhatsApp o SMS.
4. Recibe respuesta del cliente.
5. Registra aceptación o rechazo.
6. Genera listado de prospectos.
7. El asesor comercial contacta y gestiona el cierre.

---

# 5. Arquitectura Mínima del MVP

- Base de datos relacional.
- Backend con:
  - Endpoint de evaluación.
  - Endpoint webhook de respuesta.
- Integración con API de mensajería.
- Proceso programado (cron o scheduler).
- Sistema básico de logs.

---

# 6. Capacidad Inicial del MVP

- Clientes evaluados por ciclo: Hasta 10,000.
- Mensajes enviados por campaña: Hasta 2,000.
- Procesamiento por lote: Ejecución mensual.
- Tiempo máximo de evaluación: 30 minutos por ciclo.
- Concurrencia estimada: Baja (procesamiento batch).
- Throughput requerido: Bajo (envío progresivo de mensajes).

---

# 7. Métricas de Validación del MVP

## 7.1 Métricas Operativas

- Tasa de entrega de mensajes (% enviados correctamente).
- Tiempo promedio de procesamiento por campaña.
- Tasa de respuesta (% clientes que responden).

## 7.2 Métricas de Negocio

- Tasa de aceptación (% clientes que responden “SI”).
- Número de prospectos generados por campaña.
- Costo por prospecto generado.
- Conversión final a postpago (seguimiento manual).

---

# 8. Criterios de Éxito del MVP

El MVP se considera validado si:

- La tasa de aceptación supera el X% definido por negocio.
- El costo por prospecto es menor que el costo de adquisición tradicional.
- Se generan prospectos reales y contactables para el equipo comercial.
- El sistema ejecuta campañas sin fallos críticos.

---

# 9. Alcance Fuera del MVP (Fase Posterior)

- Panel administrativo avanzado.
- Métricas gráficas en tiempo real.
- Reintentos automáticos mensuales.
- Segmentación avanzada.
- Modelos predictivos con IA.
- Integración directa con CRM.
- Automatización con herramientas externas.
- Motor de reglas configurable dinámicamente.

---

# 🎯 Definición Estratégica del MVP

Este MVP no busca optimización avanzada ni automatización total.

Busca validar el modelo de negocio:

> ¿Es rentable automatizar la identificación y contacto de clientes prepago para migrarlos a postpago?

Si la respuesta es positiva, el sistema puede escalarse técnica y comercialmente para luego automatizar mas de este mismo proceso y solo sea una conversacion con el chatbot de alguna forma quitando todo lo manual de este proceso.
## Dimensiones del sistema y requisitos no funcionales

## Modelado del dominio
[Diagrama modelado del dominio](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22P%C3%A1gina-1%22%20id%3D%22_CZDCQsZXoi9ec72b6ad%22%3E7V1rc6O4tv01qUrfqnQBNn58xI%2F0%2BFTspOwk03O%2F3FKMYqsbkA%2BPPObXX0kgDELGBIPtpDlnKm2EECAtLZb2lrYuWkP77YcLNuspNqF1oSnm20VrdKFpra6ikH9oynuYovVavTBl5SIzTFO3CQv0L4wSowtXATKhl8roY2z5aJNOXGLHgUs%2FlQZcF7%2Bmsz1jK33XDVjBTMJiCaxs6t%2FI9Ndhak%2FrbtP%2Fgmi15ndWO%2F3wjA145uhNvDUw8WsiqTW%2BaA1djP3wl%2F02hBatPV4v4XXXO87GD%2BZCxy9ywfNb9%2Ff49Ze1uNICI0C%2FlPnk4UpSSpTk%2Be%2B8Dnz4Rs4N1r5tkQSV%2FPR8F%2F%2BGQ2xhl6Q42CE5B8%2FIsoQkYKGVQw6XpHRI0gcv0PURqV0jOmEj06S3GbyukQ8XG7Ck93wlYCJpLg4cE9LHV2jx2PEjfGjxcfSQ0TO%2FACuInnk0MX7MjalBUkdj8md4YyzGC%2FLjiqbcTiezyS07d0P%2BzsY%2Fbof0uHOhtVRauLGiT0yBS%2F88kgPg0R%2FI9QNAa3VCTpN3CHOxe5M3g2%2BJKoxa4QfENvTdd5JlnQBKJ0LF6xZUHd5ZolL6%2FDjqO%2B3oEESQXsUlb1ud%2FIga%2FgMg0IqAwHtFtgXChk7VfIFW9jFtzuUaWeYNeMcBvYnng%2BVvfjRYYxf9S4oFW4QBlzd3W0nlWNArI1C40CN57viTq0LSFLylMt4Az48SltiywMZDT%2FFr2MBdIWeAfR%2FbHHMJSBNojNVr%2Ffo6g38Kmn63MyJtPsgAkYDK8tmJ8N%2Bx4yOftFlnFaXyfzn0hoFHHoDUYxlYtSS40nppXOlpWKl6XbhqZXGVh78s43yUZiz47O%2BEn0fIBTmrG5Zn1N6mzKPqo0mYXPtsMZpeE2qCDqMhH%2FggxAltoA1Gjs%2FqSh%2BQ%2F0jtDZXv%2BoVOHnxIjtXtMfmPZnf9IXbIuwDEqgESEL5Cz5eh5SqqUyOkmAQs6BkH208uDM8ufJc8u5CBcBIkvRPnZIE2QFbOeRO5cLlE2Mm7DdrgBXRfEMlHidClX%2BjddyR92cx7pOeA0WhOBrhcgzlcIQqIMN8I%2BPAe2VDIGRBlYAP2TCDxFjtyO5jSeuq%2BJfqc2svpc3Vzd7t0H7MQ6zthH%2BPaRi3VweKveNSj7mmHG12pmV7Xyva6lqSHWeAJWnfYQz5rwZEb5hV63r7O9SGSLtHuvb2tHmu%2Fyptdb6j1o9R6oQ1oSyypgEP%2FAnfMaOnyW9j%2FXzCp7y07RJlXLlwBd0ae8pJyRZIq8q6D3iyAL3HZAzJggcDJZPMRtDd4BD0TPoi8xa%2BlSauSYkBtaQUg2qsJop1GVZ6TqsQOqT8PMEYtpSwlX7mWIirLY0nLbhZceSBs%2BG%2BftFxGo45JlANlcnjQ8wh4eAapUFsCB1i7CmAqbuJQ0Ziryli%2Ba5Qv3faKShf%2BN0BEmS7gKkA2IjDBU%2BAE%2FPGynHzFcAo97BoeaVxSelwXppCNYBiYgH8P%2FrO4nZXjZ8lgrXWsQX%2BvdA9qhGPlwlFsdU2pq9n7DXGWFI6hFpxCxwO%2F4KXtrcLePyW0CFYwTw4SCbAELtEOIEFG%2BcKTMRAhIkpHl8B8QR6tW5rfCA%2FyribVvAws4I4CIiZlWlLI%2F4ycUBJzkZC8KLxDGXbrZtVnFud1qU%2FuP2jk51nIz6iXlAKSJrOvdARbuSYAq7bvpipxmeQisKHQvdozMTbJlZfU7pg8LSnIhw7K1YVknE21o73JlZcyhZcu5hVZCEewXiDzcCuiloPyusWgKnEBFQV1IwertyMK7R4PFKpv%2BKI%2BmobNREEIvRF88ALgor2GPi7IbrCzQn5gVmLc4302Fze1ySuJ36GRVyeTVzcQlBPpMn%2BxaNVTBdHeqW1wqhZ1a3D4NWz0Ubue3GxXVIAlrW6eLIPcgDYRDWjMxDcEG5%2BMUPfbAkPniME9N2XcuqnzG0LZLjJB3ptuXGwGS1%2Fu3v5stj5V4osp2q8aefeJrX1qUT9JQ6gZe9%2BBJjj7CcU%2B5iRthkn0g13EhHfPXMRjJ%2B2s3mXIg96QNANVVBlFWoay9JMa8CQOikZhnkxhRpgvJzIlpo04bYfruEaRWdQFwhHYcKIgMkU1t3da4r45h0WmLb750PHypyWCpY9ecJ5%2Fl3RXOl4fIW%2BDHfSErK0KLO%2FFzUN37VO3JW6OomBulF31yk47luFOtv6jYbFCyg4%2FESqBLpVgHh%2BpelwwMUtKCK6suvIBZw4LXlIuSQ9D91gBybAUPZOac9nkQHqjSwty%2BskIwqoEWwaRdQk23okawXYWgi2cnw%2FvrJLqX2oZbKdFm%2Bh1rU%2B0aYXXkmgN3VUj2kRnq3D6BVp4SeXT9Gnj7RqWxnMCYW6WjQu3kwLJT5susUuvSoHe0kWbPetS9gtA7JJmeESeaEk8yBOj5%2FSU2gVg4QUg2Y7RCMDqBaDQ7mq%2FtoYvvASkYcTsGhD0AtzcGXiEcIpkAxuLKro7F9uYzZrb0F%2FhBSyR4vfbLmZL6dE7RoLkVUaE64LkFMH4wlJ%2BB4kmzIC0Nk3YLAI5J00YI7I6RSiY8dRW52iSsKhvg4OwIcB9zmICn8DKE30ZGZYtw%2BTsdYdd2mvBL7hP2LHsU9IBcyWgbPkI8AssH5FlCrk9dykIY3bSKgYdQnH9Wt5KKBOJR7MSFl3sIekqjUis30pYn0gs6utoODI7vc8Hj2GAl33T%2ByIRaFxuqLElZM%2Bt9WWP%2BosXa8SqTzIarksIZoBYlxBsNcsxzkkIGqaNnAevbJAZmcdLMA2KkwZVpb4wM0VdIRyEDcntsQ0GBBkOsA9x6W6A571i1%2FwLeOu8Vbo4r5D99jwW7wUbyyX0MouKq%2FLlHsuUx6M1lMFxo9LqN%2BXV5sttFXVuNASWMeUFPqkyqr4uOeNIgrTsEm4rancD7j2puni9a4aI4lgtDryDro08otDCfz9wp23YmYcEYx2%2Bxlbm8c3gtjZR1ywCOSdRt3j3fGiTDvSMys1Rjyd35oV4EYcMNeq6oh6OVjN5uehqEAu85Kk6UhCf5CyzDuY6hIu5aG1sskkwpDbusMvGIRXMVM4Dbu2yrejiCglMG9lW%2B%2BIKtb6GL%2BqAaPhpxxS8R0o3XAQZznuObAqzJviJZM9zzJKcyNw6b%2BteB6G2axNZzTqIcxJZU9KoaFlOXski6Ikz6o5oNivqG2g1M4gLyivmesz1O9ph%2BCjvzsVkAEgnHudOnUvEY4Ie830CE%2BReQmcUez%2FYuHZP4T4d9Xq3G%2BgYE%2Fr%2BAVEQ%2Bx7H83F4wdijS3LNXIctf9d7Fipl7Lyg%2Fe9LbhBlL3CDMH7qHHqbgHpr6OwGaCI8Fe9RhvO7JzQE8oLL9MxGUdZuCIz3Jqm%2B4Qt7MhpKFhQld6MOGYWQ21uZ2XOi4xXbpJ5Z0LtLTO50nSJvvpgj%2FN6P0PPzLuvhHNLHjZ3E4WE50ikwV09T6xKabYn7oRGaMqF5fX3dH7ZlXHStd4eKUkxoBjZBTzgZb6faDJd9D8M13SUxJQkrJtj0xLBBV%2FW5OtpFXR0cjQ3DadrsYfyY3JxoMrsfz8cLY5RMHN7O7o3hfSbxcTy%2Fn6QSR%2BPF0JiHOSvykWrHMra1G5fDuZJUYqxSPa6iYjptkal6tSGtqPeh3Vj3YgARApo8GglsXE9mxs3kf41RMtEYGLPR7YwlllHop%2BSfZkHD2fHPkG06UJXfSBUjC2copzaLXLuoQ4GjsKEcTfv7L%2BN%2BYdzdJQDx93hQCg4SqaweKwJvuzHznx2x3KMNjuL9V6ZoVGEzRjUTUas%2BiBU1%2BLcb61KMnIfFgzFPbw27mCzux2QIlpx6Q5OmlckZ9Vi7B%2FJPWcM658M62wCB5UingMFH7Qp7wLbqQ1hRkzZ%2FooZ0Chp8xrP%2FW4x%2FPEymE0JGKaPPeD43vozFh0%2B%2BaCjqfCjqLg6gXJksEkZdBF5HY6iiJmmOxIahNM24uU9adKbj0SR5PDD%2BU50YOtYQTG9sy2fHNHQIVjqEWRGiUVvdNLxUpTbnl17UpKw3JuUYN0z7zMb3SVA8plxc00E5WXNSrmnsyGfHNXNsRfv5lGOb9v6Bl64KZBOzT%2FUIK2pM1htj8lbWjKaT2WRxT8dP86R95%2BFuPH%2BcLFKJxmKcTiAZHkJvF02uyB9xvIFWY4E%2BO0qi8ueABX0ySsr4t8QFfXpt%2Fi29qAFabwzQMXAIGU1mPxKYmD1MB%2BMk7Qxub2%2FGRnKDyvJRqvIconUTEL8PNFcwRT8yRsKBu4Q5hWXH6tAxDddlDRmBZO3bnGfIyYhlVI3TjpA7SUVqmydcI%2FqSDAX0uTkfkhZe4xV2gDXepgqzsjWGpMAxoclLeEP%2BT%2F5E5Pc%2FNP27pkeHo7dEvtE7P3BI5f9MHiQvo8fb69gRvzCsIfISK5jXGTsSLpPhyIUWobOXdNPJcCQDTlTcHe1IW25q9dPQy2AvhEF01RZ%2BmYLa%2BwoKayFTEMNx%2FI4HQDuqjiV2HLjk1EHSis7053WXxDMB1g2dUp9G8t6vcDytn30Ld7LYSEZGamFWkaIhuuRK%2Bd5LN8dHgXGlp66P96%2FlJeDnZw%2FW05La12hJ5fv3%2F6mkMQ9uS2FIdMy2bH2NtmSxSSpqTDUtBgs35glar12hXMiOgUvLBRMBGzumqBh6gmJQv65i4D36FJKhp1YkGfr7CqpbMuiHklPWiNxIhpMQVeeLtGQjGa463a%2FRluT5%2F1DV0KtQNXxqIwO1SG1FAxcQ%2BxTD91gj%2FJOSCIcJhvbpBIMmzO%2BPA5x9VDBkChKjetctGPqHUlPW6vonCwY1LRj0YzEU9wh%2B9nY8HwuD4OG4Ol5THmz2O4%2BmDCMdnFgrCI15hNbTKpQKqkT3fR6tcF7mhd7p1EJbGHp0xI98WY9EpqCa1UL3UNsn7x1f5SvzmS0M3faXacxq1N8ntjB0D7X7nUlbgmhnbVppJ1YOJ2jEToXSQZM06GeVDuWUQ0XCQTvhVAZVE%2BaZd8XIJUWVg9rS95RUt3Q41AbalXjbGulwos9Nr2nMLyMdDrUAnklbhvvp%2FXGigdP4EewNeMPmsZ5YNKgZ0WACb80OuGoIfQ7dpKciVg37PBVaylWhVqMhjichSO2D90SGqOPs5J2WJhisozvs0hF6Nzc%2F%2BRE%2Bwa677fF2FJUzujC9WD%2FyPIveoTZa3m1PTJrYpZuVngtpHs1I29MqJM3cWWCfmTMLe3e7tbh3j2ew%2FShpdj9Iml3Ryfsh0szcrezktMxjHNl63DvUesy77YlJ04OrANk0ujK1U22we2L%2B5N9EoXWPRqZVTqnNtVp9KjJNm7CKcmktJiweFvscVuOovU459lIz63paR6YvvREN%2B3F%2BUlstj6p8FnPIlW5JoIvxqjNbh9QN9Cr9EF8V6NpJcX5Cn0QG51pZQu%2BJhK4cGefdCnGuSgb0DdAPBvoJZ%2B2oagafJZG%2BXSF%2FKkavdP76l9XoJ9Uu%2Bgm1S8bP3OFP82FSF40MPfFp6oZ6v0KotxpSrwPpJ1QvbcFKoqpqWaSLm6ypx2Z1%2FnmqBupfx%2FV3TlA%2FoX7ptTJQLzt5SBeNOEeHeg6yE2HG1mADGf58Cp7XNfLhYgMY7l9dsEkj%2BAksf68YnG4DP9wBlaWbwP19S0M6%2BayxvysUC9lgXnp%2FFANUFsyrWDCpqHd0LiR25vnsSlHUcIPIML47%2BWFC8ife2y8O3vTgkOQlTybd3WK26QCy%2FHSjWzeRm7r8lMCJzvDplopF%2F7zAf7%2Bndq3cxhVzgeOhcFthmvFi2LowVLpjusceMhFsikUiVy7G2kWvc9Gn75WMRp48Id2KLnVlcju6gnb2vaHthQ201b6gf3riULSyeFV97U9FshYiebvlG8XPoOUkgyM%2BAcck3wATyBH44FCELrMlKB6FuQ3cZfLKJbYptJM7hykeIn8cnMi1Dn1%2FS0K%2FYXTy0KWjbCPrKZTtFBuVDCgsC%2FGppQGYCdhYX%2BTyviRy%2BZ8BwFYIwHCTDMUIaKhGRmGkNLwLcBfh7ugcYksXMggGFKhp1mOcpVwYWpKg2YbBFvTpRSbwsZe6D4XVpYPtJxeyA5rkQ4s9Vf8ZU5hGqSZy4TIG%2FLcdt6XUCd82LvTo%2FRDzfbKyvPBEWPKItEeF0WrbIpSFST6d%2BqBcLPb6F4RyN4TyHQEFDTxMKZEdEsKT8WoyKC1imNKZlPCWAfNip3HMYLnhRdPS%2Bl0KVFK1yhW%2F%2BlpVlG9iuTYOfeLP6Fd%2BoVfbzOkSgP2EPdmlkKLhvwHtJ2aIaUb474yqt29SmUIQt5YQd1dSlfokgiTiexbW6YHQHlQLQB2z%2F8mAOhjR%2F8twV6pq4wl%2FiartiPsKCZ8%2BNRNMobqaLRRAPYoam6i%2BigLIxpNOZK2Vbk8WJjlBA%2BmwyWLb3Iz%2FGc9KbozakoBfbKFMtN%2F6WkgSgPxPiydNU%2FbHkx6r1%2Fr1tawPk9FMh62tkvRhMZ60T79nOduKkQxld%2ByRbYwpjrtEE5peW2T7fhOovCCwjrhpXZgroVjqgVlL3EChRph9xP1wxKWZ2YWX0g%2F8cbxNYq%2FvlF3VqImiLFNSzXbJWLucv6LItLfhkbFCyohySY2Ns29VyQhx11px01q109F3Y%2Begbqgq6nH74Qfit551V%2ByWDmQmdsVMSbV3xUKW1bPsikNsbzA1rZ%2BuL3aV%2Bvpi69C%2BWI%2F7MetcTLkTz6lXimWU75VHno6hKoVsdGfZK0eQwM6EDvlKHq8btuvrhoXMSmdpLd2%2FjGefyfTnz5%2BhyXQOV1a55pRucyOMNHTR594pMdIghy7GfrIjkopfT7FJlzmN%2Fx8%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E#%7B%22pageId%22%3A%22_CZDCQsZXoi9ec72b6ad%22%7D)
### Caracterización del sistema y requisitos no funcionales
**1. Usuarios esperados del sistema**

**1.1 Usuarios finales (clientes por WhatsApp)**
- Cantidad esperada inicial: 50 – 300 usuarios diarios
- Concurrencia máxima estimada: 10 – 30 usuarios simultáneos
- Tipo de uso:
  - Consultas de productos
  - Preguntas sobre promociones
  - Solicitudes de contacto comercial

**1.2 Usuarios administradores**
- Cantidad: 1 – 5 usuarios
- Acceso mediante panel administrador web
- Funciones:
  - Gestión de productos y promociones
  - Visualización de conversaciones
  - Seguimiento de clientes y leads
  - Configuración del agente conversacional

---

**2. Volumen de mensajes y peticiones**

### 2.1 Mensajes entrantes (WhatsApp)
- Promedio: 1 – 3 mensajes por conversación
- Mensajes diarios estimados:
  - Bajo: ~150 mensajes/día
  - Medio: ~500 mensajes/día
- Pico máximo:
  - 1 – 5 mensajes por segundo

**2.2 Peticiones a servicios externos**

#### Azure OpenAI Service
- 1 petición por mensaje recibido
- Latencia esperada:
  - 1.5 – 4 segundos por respuesta
- Procesamiento asincrónico tolerado

**Twilio (WhatsApp API)**
- Recepción de mensajes mediante Webhooks HTTP
- Tiempo máximo de respuesta recomendado:
  - < 10 segundos

---

**3. Tiempos esperados de respuesta**

| Componente | Tiempo esperado |
|-----------|-----------------|
| Recepción webhook Twilio | < 500 ms |
| Procesamiento backend Django | < 1 s |
| Respuesta Azure OpenAI | 1.5 – 4 s |
| Envío respuesta a WhatsApp | < 1 s |
| **Tiempo total al usuario** | **< 6 s** |

---

**4. Escalabilidad esperada**

- Tipo de sistema: MVP académico con proyección comercial
- Capacidad inicial:
  - Hasta 1.000 usuarios diarios
  - Hasta 10 mensajes por segundo
- Estrategias futuras:
  - Escalado horizontal del backend
  - Migración de SQLite a PostgreSQL / Azure SQL

---

**5. Persistencia y volumen de datos**

**5.1 Datos almacenados**
- Conversaciones y mensajes
- Información de clientes
- Leads comerciales
- Configuración de productos y promociones
- Usuarios administradores

**5.2 Crecimiento estimado**
- Tamaño promedio por conversación: 5 – 10 KB
- Crecimiento mensual estimado:
  - 10 – 50 MB

---

**6. Requisitos no funcionales adicionales**

**6.1 Seguridad**
- Autenticación para el panel administrador
- Manejo de roles de usuario
- Comunicación cifrada mediante HTTPS
- Uso de variables de entorno para credenciales
- Protección de información sensible

**6.2 Disponibilidad**
- Disponibilidad esperada: ≥ 99%
- Tolerancia a fallos temporales de servicios externos
- Manejo de reintentos automáticos

**6.3 Usabilidad**
- Interfaz clara y sencilla en el panel administrador
- Flujo conversacional natural para usuarios finales

**6.4 Accesibilidad**
- Compatible con navegadores actuales
- Acceso móvil garantizado mediante WhatsApp

**6.5 Mantenibilidad**
- Arquitectura modular
- Separación de responsabilidades
- Facilidad de extensión a nuevos canales

**6.6 Observabilidad y monitoreo**
- Registro de errores y eventos relevantes
- Métricas de uso:
  - Mensajes procesados
  - Conversaciones activas
  - Leads generados

---

**7. Clasificación del escenario de uso**
- Tipo de sistema: Sistema de información conversacional
- Criticidad: Media
- Enfoque principal:
  - Automatización de atención al cliente
  - Apoyo a procesos de ventas


### Diagrama de arquitectura logica 

<img width="1571" height="581" alt="Diagrama de arquitectura-Diagrama de logica drawio" src="https://github.com/user-attachments/assets/bd337c09-1eee-4db5-9ca5-666411fd8f94" />

## Descripción de los componentes
**1) Capa de Datos (Data Layer)**

La capa de datos es responsable de almacenar y gestionar toda la información del sistema.

## 1.1 Base de Datos Relacional

**Responsabilidades:**

- Almacenar información de clientes prepago.
- Guardar resultados de evaluaciones.
- Registrar envíos de campañas.
- Registrar respuestas de clientes.
- Gestionar prospectos generados.

**Tablas principales:**

- `clientes`
- `historial_recargas`
- `evaluaciones`
- `envios_campaña`
- `respuestas`
- `prospectos`

**Recomendaciones técnicas:**

- Motor relacional (PostgreSQL / MySQL).
- Índices en número telefónico y estado.
- Claves foráneas para integridad referencial.

---

## 1.2 Módulo de Acceso a Datos (Repository Layer)

**Responsabilidades:**

- Operaciones CRUD de clientes.
- Consultas masivas por elegibilidad.
- Registro transaccional de respuestas.
- Control de integridad de datos.

Debe incluir:

- Manejo de transacciones.
- Validación de datos.
- Optimización para procesamiento batch.

---

**2) Capa de Lógica de Negocio (Business Layer)**

Aquí reside la inteligencia del sistema.

---

## 2.1 Motor de Reglas de Negocio

**Responsabilidades:**

- Evaluar clientes según criterios definidos:
  - Gasto promedio mensual
  - Frecuencia de recarga
  - Antigüedad
- Clasificar clientes como:
  - Elegible
  - No elegible

**En el MVP:**
- Reglas definidas directamente en código.

**En fases futuras:**
- Reglas configurables desde base de datos o panel administrativo.

---

## 2.2 Servicio de Evaluación Masiva

**Responsabilidades:**

- Ejecutar evaluación por lotes.
- Procesar miles de registros.
- Registrar resultados en base de datos.

Debe manejar:

- Procesamiento paginado.
- Registro de logs.
- Manejo de errores por lote.

---

## 2.3 Servicio de Gestión de Prospectos

**Responsabilidades:**

- Crear registro cuando el cliente responde “SI”.
- Evitar duplicación de prospectos.
- Actualizar estados del cliente.

---

**3) Capa de Integración (Integration Layer)**

Gestiona la comunicación con sistemas externos.

---

## 3.1 Módulo de Mensajería

Integración con proveedor externo de mensajería como Twilio.

**Responsabilidades:**

- Enviar mensajes salientes.
- Validar estado de entrega.
- Recibir respuestas mediante webhook.

**Subcomponentes:**

- Cliente HTTP para consumo de API externa.
- Controlador de webhook.
- Procesador de mensajes entrantes.

---

## 3.2 Scheduler / Job Runner

**Responsabilidades:**

- Ejecutar evaluación mensual.
- Disparar campañas automáticamente.
- Automatizar el flujo completo sin intervención manual.

Opciones técnicas:

- Cron interno.
- Worker dedicado.
- Servicio programado en nube.

---

**4) Capa de Aplicación (Application Layer)**

Coordina y orquesta los procesos del sistema.

---

## 4.1 Orquestador de Campaña

**Responsabilidades:**

- Disparar el proceso de evaluación.
- Obtener lista de elegibles.
- Enviar ofertas.
- Registrar envíos.

Conecta:

- Motor de reglas
- Base de datos
- Servicio de mensajería

---

## 4.2 API REST

**Responsabilidades:**

- Exponer endpoints para:
  - Ejecutar evaluación manual.
  - Consultar prospectos.
  - Ver estado de campañas.
- Validar entradas.
- Gestionar errores.
- Controlar acceso (autenticación básica).

---

**5) Capa de Presentación (Opcional en MVP)**

---

## 5.1 Panel Administrativo Básico

**Responsabilidades:**

- Visualizar clientes evaluados.
- Consultar prospectos generados.
- Descargar listados.

En el MVP puede ser:

- Dashboard simple.
- O únicamente endpoints consultados externamente.

---

**6) Componentes Transversales (Cross-Cutting Concerns)**

Aplican a todas las capas del sistema.

---

## 6.1 Sistema de Logs

Debe registrar:

- Inicio y fin de evaluación.
- Cantidad de clientes procesados.
- Errores en envíos.
- Respuestas recibidas.

---

## 6.2 Manejo de Errores y Reintentos

Debe contemplar:

- Fallos en envío de mensajes.
- Timeout en API externa.
- Respuestas inválidas.
- Registro de intentos fallidos.

---

## 6.3 Seguridad

- Protección de endpoints.
- Validación de firma de webhook.
- Protección de datos sensibles.
- Control de acceso al panel administrativo.

---
**🧠 Arquitectura Interna – Versión Monolítica (MVP Optimizado)**

**🎯 Enfoque**

Un **backend monolítico modular**, donde:

- Todo vive en una sola aplicación.
- Una sola base de datos.
- Un solo deploy.
- Separación clara por capas (pero dentro del mismo proyecto).
- Sin n8n obligatorio.
- Sin microservicios.
- Sin colas distribuidas (solo si más adelante es necesario).

---

**📦 Estructura General del Proyecto**


```plaintext
src/
│
├── routes/
├── controllers/
├── services/
├── repositories/
├── models/
├── middlewares/
├── jobs/
├── utils/
├── config/
└── app.js
```

---

**1️⃣ Routes (Definición de Endpoints)**

Responsables únicamente de enrutar peticiones hacia los controllers.

**Principales grupos de rutas:**

**🔐 Autenticación**

- `/api/auth/login`
- `/api/auth/me`

**💬 Webhook WhatsApp**

- `/webhooks/whatsapp`

**📊 Administración**

- `/api/conversations`
- `/api/leads`
- `/api/reports`
- `/api/dashboard`

**⚙️ Configuración interna**

- `/api/config`

---

**2️⃣ Controllers (Orquestadores)**

Reciben request → validan → llaman servicios → responden.

**Controllers Principales**

**🧾 AuthController**

- Login administrador
- Validación de sesión

**💬 WebhookController**

- Recibe mensajes de Twilio
- Llama a MessageService
- Devuelve respuesta a WhatsApp

**🧠 ConversationController**

- Listar conversaciones
- Ver detalle
- Filtrar por estado (Sí / No / Pendiente)

**🎯 LeadController**

- Listar leads
- Ver leads interesados
- Cambiar estado manualmente (si se requiere)

**📈 ReportController**

- Métricas de conversión
- Interesados vs No interesados
- Contactos reintentados

---

**3) Services (Lógica de Negocio Real)**

Aquí vive la inteligencia del sistema.

---

**🧠 MessageService**

Responsabilidades:

- Procesar mensaje entrante
- Determinar intención (Sí / No / Otro)
- Consultar estado actual del usuario
- Generar respuesta
- Guardar conversación

---

**🎯 LeadService**

Responsabilidades:

- Crear lead si respuesta = "Sí"
- Actualizar estado del lead
- Marcar como pendiente si respuesta = "No"
- Programar reintento mensual

**Estados posibles:**


* PENDING
* INTERESTED
* NOT_INTERESTED
* RETRY_NEXT_MONTH
* CONTACTED
* CLOSED


---

**📅 FollowUpService (Interno)**

Encargado de:

- Detectar usuarios con estado `RETRY_NEXT_MONTH`
- Verificar si ya pasó 1 mes
- Reactivar conversación automáticamente

⚠️ Esto puede ejecutarse con:

- Un cron interno (node-cron)
- O un job simple dentro del monolito

👉 No necesitas n8n para el MVP.

---

**MetricsService**

Calcula:

- Total conversaciones
- Total interesados
- Total no interesados
- Tasa de conversión
- Reintentos ejecutados
- Reintentos convertidos

---

**4) Repositories (Acceso a Base de Datos)**

Encapsulan consultas al ORM.

Ejemplo:

- ConversationRepository
- LeadRepository
- UserRepository
- MetricsRepository

Esto mantiene los services limpios.

---

**5)Models (ORM)**

Entidades principales:

---

**User (Administrador)**


* id
* email
* password
* role
* createdAt


---

**Contact**

* id
* phone
* name
* status
* lastInteractionAt
* nextFollowUpAt
* createdAt


---

**Conversation**

* id
* contactId
* message
* direction (incoming/outgoing)
* createdAt


---

**Lead**
* id
* contactId
* status
* interestedAt
* assignedAdvisor (nullable)
* createdAt

## Diagrama de componentes del sistema

<img width="1132" height="649" alt="image" src="https://github.com/user-attachments/assets/e1bd29d7-916e-43ae-a7af-961a44d21e02" />

<img width="941" height="707" alt="image" src="https://github.com/user-attachments/assets/bd810259-1f2e-42e9-a525-e5ba5e7b1597" />


---

# Diseño de Interfaces

## Prototipo

https://github.com/user-attachments/assets/d1e485da-90ba-419c-b09b-85c14f8c69cb

## Prueba de prototipo

https://github.com/user-attachments/assets/4a479999-87ee-45e9-b6cd-655fdf615431


