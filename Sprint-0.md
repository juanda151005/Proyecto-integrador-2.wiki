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

---

# Diseño de la Arquitectura

## Alcance del MVP

## Dimensiones del sistema y requisitos no funcionales

## Modelado del dominio
<img width="2412" height="2021" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/3d571d57-d16d-4f49-8761-f8ad81a150a6" />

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

## Diagrama de componentes del sistema

---

# Diseño de Interfaces

## Prototipo

https://github.com/user-attachments/assets/d1e485da-90ba-419c-b09b-85c14f8c69cb

## Prueba de prototipo

https://github.com/user-attachments/assets/4a479999-87ee-45e9-b6cd-655fdf615431


