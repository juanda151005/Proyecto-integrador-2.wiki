# Sección 1. Contexto del Proyecto

## Descripción del problema y su solución software

### Problema

La empresa presenta baja productividad y pérdida de ventas debido a que la atención comercial solo está disponible en horarios hábiles. Fuera de este horario, los clientes interesados en adquirir servicios de Internet o TV no reciben información ni pueden avanzar en el proceso de compra, lo que genera oportunidades de venta perdidas y frustración en los usuarios.

### Solución software (resumen del sistema)

Se propone desarrollar un Agente de Ventas Virtual Inteligente, accesible vía web o WhatsApp mediante un código QR. Este agente podrá:

Atender clientes 24/7.

Brindar información sobre planes, precios y promociones.

Resolver preguntas frecuentes.

Recopilar datos del cliente interesado.

Agendar una llamada con un asesor humano en el siguiente día hábil.

## Personas y roles del proyecto


| Nombre       | Correo institucional                                          | Rol en el proyecto            |
|--------------|---------------------------------------------------------------|-------------------------------|
| Santiago Sabogal Lozano | ssabogall@eafit.edu.co                                          | Líder del proyecto / Analista |
| Juan David Velásquez Restrepo | jdvelasqu2@eafit.edu.co                                          | Desarrollador backend                 |
| Esteban Salazar Orozco | esalazaro@eafit.edu.co                                          | Diseñador / UX                |
| Emmanuel Castañeda Cano | ecastanedc@eafit.edu.co                                          | Analista de negocio           |
| Integrante 5 | correo5@eafit.edu.co                                          | Documentador / Tester         |



## Público objetivo y contexto

## Público objetivo (usuarios del sistema)

**Tipo de usuario 1: Cliente interesado en adquirir el servicio.**  
Corresponde a personas que han visto publicidad física o digital, o que se encuentran en un punto de venta de la empresa y muestran interés en adquirir servicios. Generalmente cuentan con un teléfono inteligente con acceso a WhatsApp o a un navegador web, lo que les permite interactuar con canales digitales. Este usuario valora recibir información de manera rápida y oportuna, sin necesidad de esperar a que un asesor comercial esté disponible. Además, tiene la capacidad de escanear un código QR con la cámara de su dispositivo para iniciar la comunicación con el agente virtual y explorar planes, promociones y condiciones del servicio.

## Sistemas y hardware que interactúan con el sistema

- **Smartphone del cliente:** Dispositivo móvil con cámara para escanear el código QR y acceso a internet para comunicarse con el agente virtual.  
- **WhatsApp o página web del agente:** Canales digitales mediante los cuales el cliente interactúa con el Agente de Ventas en Línea, recibe información y envía sus datos.  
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

## Sprint 1 – Planning
### FR-01 – Recepción de mensajes vía WhatsApp

| Campo | Descripción |
|------|------------|
| **Historia de Usuario** | Como cliente, quiero enviar mensajes por WhatsApp para comunicarme con la empresa fuera del horario laboral. |
| **Sprint** | Sprint 1 |
| **Lista de tareas** | - Configurar cuenta y sandbox de Twilio.<br>- Crear endpoint webhook para recepción de mensajes.<br>- Validar formato y origen del mensaje.<br>- Manejar errores de recepción.  |
| **Criterios de Aceptación** | - El sistema recibe mensajes enviados desde WhatsApp.<br>- Los mensajes llegan correctamente al backend mediante webhooks.<br>- Se gestionan errores de formato o conexión. |
| **Estimación de esfuerzo** | 4 puntos |
| **Responsable** | Juan David Velasquez Restrepo  |

### FR-02 – Envío automático de respuestas por WhatsApp

| Campo | Descripción |
|------|------------|
| **Historia de Usuario** | Como cliente, quiero recibir respuestas automáticas para obtener información inmediata. |
| **Sprint** | Sprint 1 |
| **Lista de tareas** | - Implementar envío de mensajes con la API de Twilio.<br>- Construir mensaje de respuesta automática.<br>- Validar confirmación de envío.  |
| **Criterios de Aceptación** | - El sistema responde automáticamente a cada mensaje recibido.<br>- El usuario recibe la respuesta vía WhatsApp.<br>- El tiempo de respuesta es adecuado para una conversación casi en tiempo real. |
| **Estimación de esfuerzo** | 3 puntos |
| **Responsable** | Jean Paul Guillot Gallego |

### FR-03 – Integración con Azure OpenAI Service

| Campo | Descripción |
|------|------------|
| **Historia de Usuario** | Como empresa, quiero que las respuestas sean generadas por IA para atender múltiples consultas automáticamente. |
| **Sprint** | Sprint 1 |
| **Lista de tareas** | - Configurar credenciales de Azure OpenAI.<br>- Enviar prompts al modelo de lenguaje.<br>- Procesar respuestas del modelo.<br>- Manejar errores de la API  |
| **Criterios de Aceptación** | - El sistema genera respuestas usando Azure OpenAI.<br>- Las respuestas son coherentes con el mensaje del usuario.<br>- Ante un error, se devuelve un mensaje controlado. |
| **Estimación de esfuerzo** | 2 puntos |
| **Responsable** | Santiago Sabogal Lozano |

### FR-04 – Gestión de contexto conversacional

| Campo | Descripción |
|------|------------|
| **Historia de Usuario** | Como cliente, quiero que el chatbot recuerde el contexto de la conversación para no repetir información. |
| **Sprint** | Sprint 1 |
| **Lista de tareas** | - Identificar conversaciones por usuario.<br>- Almacenar mensajes recientes.<br>- Enviar contexto básico al modelo de IA  |
| **Criterios de Aceptación** | - El sistema mantiene el hilo de la conversación.<br>- Las respuestas son coherentes entre mensajes consecutivos. |
| **Estimación de esfuerzo** | 5 puntos |
| **Responsable** | Emmanuel Castañeda Cano |

### FR-05 – Inyección de información del negocio en el prompt

| Campo | Descripción |
|------|------------|
| **Historia de Usuario** | Como empresa, quiero que el chatbot responda usando información real de mis servicios. |
| **Sprint** | Sprint 1 |
| **Lista de tareas** | - Definir estructura de información del negocio.<br>- Inyectar productos, precios y promociones en el prompt.<br>- Validar uso correcto de la información por la IA  |
| **Criterios de Aceptación** | - Las respuestas contienen información real del negocio.<br>- El chatbot no inventa productos o precios. |
| **Estimación de esfuerzo** | 2 puntos |
| **Responsable** | Emmanuel Castañeda Cano |

### FR-06 – Registro de conversaciones

| Campo | Descripción |
|------|------------|
| **Historia de Usuario** | Como empresa, quiero almacenar las conversaciones para análisis y seguimiento. |
| **Sprint** | Sprint 1 |
| **Lista de tareas** | - Diseñar modelo de base de datos.<br>- Guardar mensajes entrantes y salientes.<br>- Asociar mensajes a usuarios.  |
| **Criterios de Aceptación** | - Todas las conversaciones quedan almacenadas.<br>- Cada mensaje incluye fecha, usuario y contenido. |
| **Estimación de esfuerzo** | 3 puntos |
| **Responsable** | Esteban Salazar Orozco |

### Evidencias del plannig poker
<img width="1200" height="450" alt="image" src="https://github.com/user-attachments/assets/381c4a39-1ca3-4be2-a27a-b2033cedbdf9" />

---

# Diseño de la Arquitectura

## Alcance del MVP
**1.1 **Funcionalidades Incluidas en el MVP
El Minimum Viable Product (MVP) del Agente de Ventas Virtual Inteligente contempla las siguientes capacidades esenciales:
Atención al Cliente Automatizada:

Interfaz conversacional mediante chatbot accesible 24/7
Integración con WhatsApp a través de código QR
Interfaz web responsive para acceso desde múltiples dispositivos
Capacidad de responder preguntas frecuentes sobre servicios de Internet y TV

Gestión de Información Comercial:

Presentación de planes disponibles con sus características y precios
Información sobre promociones vigentes
Explicación de condiciones de servicio y cobertura

Captura y Gestión de Leads:

Recolección de datos básicos del cliente (nombre, contacto, ubicación, interés)
Almacenamiento seguro de información en base de datos


Sistema de Agendamiento:

Programación de llamadas de seguimiento con asesores comerciales
Selección de horarios disponibles en el siguiente día hábil
Notificaciones automáticas al equipo comercial

Panel Administrativo Básico:

Visualización de leads capturados
Consulta de agendamientos programados.
**1.2**
Sistema funcional para validación de concepto en entorno académico
Arquitectura preparada para escalamiento comercial posterior
Infraestructura cloud lista para crecimiento

Capacidad Inicial del MVP:

Usuarios diarios: Hasta 1,000 usuarios
Throughput: Hasta 10 mensajes por segundo
Concurrencia: 10-30 usuarios simultáneos Patrones de Uso de Usuarios Finales:

Consultas de productos: 40% de conversaciones

"¿Qué planes de Internet tienen?"
"¿Cuánto cuesta el plan de 100 Mbps?"

Preguntas sobre promociones: 30% de conversaciones

"¿Tienen descuentos actualmente?"
"¿Hay promoción para nuevos clientes?"

Solicitudes de contacto comercial: 30% de conversaciones
"Quiero que me llamen"
"Necesito contratar el servicio"
Horarios Pico:
Lunes a Viernes: 10:00 AM - 12:00 PM y 6:00 PM - 9:00 PM
Fines de semana: 11:00 AM - 2:00 PM Funciones Principales de Administradores:

Gestión de contenido del negocio:

CRUD de productos y planes de servicio
Actualización de promociones vigentes
Configuración de precios

Visualización de conversaciones:

(Historial completo de chats por cliente)
Búsqueda y filtrado por fecha/estado
Exportación de conversaciones a PDF/CSV

Seguimiento de clientes y leads:

Visualización de nuevos leads capturados
Actualización de estado de leads (nuevo >interesado >cerrado)
Asignación de leads a asesores comerciales

Configuración del agente conversacional:

Edición de mensajes de bienvenida y despedida
Personalización de respuestas frecuentes
Ajuste de información del negocio en contexto de IA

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
<html>
<body>
<!--StartFragment--><div><div class="standard-markdown grid-cols-1 grid [&amp;_&gt;_*]:min-w-0 gap-3"><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold"><strong>COMPONENTE 1: Panel Administrativo</strong></h2></div></div><div><div class="standard-markdown grid-cols-1 grid [&amp;_&gt;_*]:min-w-0 gap-3"><p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Capa:</strong> Presentación<br>
<strong>Ubicación:</strong> Azure Static Web Apps<br>
<strong>Tecnología:</strong> React 18.x + TypeScript + Ant Design</p></div></div><div><div class="standard-markdown grid-cols-1 grid [&amp;_&gt;_*]:min-w-0 gap-3"><h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Responsabilidades:</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Dashboard con métricas en tiempo real (F-17)</li>
<li class="whitespace-normal break-words pl-2">Gestión completa de leads: creación, actualización, asignación (F-07, F-08, F-19)</li>
<li class="whitespace-normal break-words pl-2">Visualización de conversaciones e historial de mensajes (F-10)</li>
<li class="whitespace-normal break-words pl-2">Generación y exportación de reportes diarios en CSV/PDF (F-11)</li>
<li class="whitespace-normal break-words pl-2">Configuración de planes, promociones y parámetros del sistema (F-20)</li>
<li class="whitespace-normal break-words pl-2">Autenticación con JWT y control de acceso basado en roles (F-15, F-16)</li>
</ul></div></div><div><div class="standard-markdown grid-cols-1 grid [&amp;_&gt;_*]:min-w-0 gap-3"><h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Tecnologías Utilizadas:</h3></div></div><div><div class="standard-markdown grid-cols-1 grid [&amp;_&gt;_*]:min-w-0 gap-3"><div class="overflow-x-auto w-full px-2 mb-6">
Tecnología | Versión | Justificación
-- | -- | --
React | 18.x | Framework declarativo, componentes reutilizables
TypeScript | 5.x | Type safety, mejor experiencia de desarrollo
Ant Design | 5.x | Componentes UI empresariales, tablas avanzadas
Recharts | 2.x | Gráficos estadísticos interactivos
React Router | 6.x | Navegación SPA con rutas protegidas
Axios | 1.x | Cliente HTTP para comunicación con backend

</div></div></div><div><div class="standard-markdown grid-cols-1 grid [&amp;_&gt;_*]:min-w-0 gap-3"><h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Interfaces:</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>Consume:</strong> API REST del Backend Core (formato JSON con autenticación JWT)</li>
<li class="whitespace-normal break-words pl-2"><strong>Expone:</strong> Interfaz web responsive accesible desde navegadores modernos</li></ul></div></div><!--EndFragment-->
</body>
</html>

## Diagrama de componentes del sistema

---

# Diseño de Interfaces

## Prototipo

https://github.com/user-attachments/assets/d1e485da-90ba-419c-b09b-85c14f8c69cb

## Prueba de prototipo

https://github.com/user-attachments/assets/4a479999-87ee-45e9-b6cd-655fdf615431


