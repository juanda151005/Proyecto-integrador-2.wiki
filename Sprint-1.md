# Caso de Negocio - Sprint 1

## Sección 1: Descripción del Negocio

### Descripción del Negocio
- Somos un equipo de desarrollo enfocado en soluciones de automatización para el sector de telecomunicaciones. Resolvemos la ineficiencia en la conversión de clientes prepago a postpago mediante inteligencia de datos y comunicación automatizada.

### Misión y Visión
- **Misión**: Potenciar el crecimiento de las empresas de telecomunicaciones mediante sistemas inteligentes que automaticen la identificación y contacto de clientes potenciales, optimizando la gestión comercial.
- **Visión**: Ser el referente en herramientas de automatización de ventas para el sector telco, transformando datos de consumo en oportunidades reales de negocio de forma no invasiva.
- **Claridad con la propuesta de valor**: Ofrecemos un sistema que no solo identifica quién es elegible para migrar, sino que ejecuta el contacto y gestiona la respuesta automáticamente, reduciendo costos operativos y mejorando la experiencia del cliente.

---

## Sección 2: Análisis del Mercado

### Investigación de Mercado

- **Profundidad y amplitud de la investigación:**  
  Sí. La investigación de mercado se apoya en el análisis del sector de telecomunicaciones, específicamente en la oportunidad de migración de clientes de planes prepago a postpago. Para ello, se consideran fuentes oficiales y especializadas que permiten comprender el comportamiento del mercado, el tamaño del segmento objetivo y la necesidad de soluciones de automatización comercial. Además, se toma en cuenta el contexto de transformación digital del sector, la importancia de la analítica de datos y el uso de canales de comunicación automatizados como WhatsApp y SMS.

- **Fuentes:**  
  Sí. Se muestran fuentes fiables y actualizadas, como informes del sector TIC, estadísticas oficiales del mercado móvil, estudios de transformación digital y reportes sobre tendencias de comunicación empresarial. Estas fuentes permiten sustentar la viabilidad del proyecto, demostrar la relevancia del segmento prepago dentro del mercado de telecomunicaciones y justificar la necesidad de herramientas que automaticen la identificación y contacto de clientes potenciales.

### Segmentación del Mercado

- **Claridad en la segmentación:**  
  Sí. El mercado está segmentado en dos niveles principales: por un lado, las empresas de telecomunicaciones como clientes directos de la solución, y por otro, los usuarios prepago como público final impactado por el sistema. Esta segmentación permite distinguir entre quienes utilizarán la herramienta para gestionar campañas de migración y quienes recibirán las ofertas de cambio a postpago.

- **Identificación de segmentos:**  
  Sí. Se identifican segmentos específicos y sus necesidades. En el nivel empresarial, el sistema está dirigido al área comercial, marketing, analistas de negocio y asesores de ventas de las compañías de telecomunicaciones, quienes necesitan automatizar la detección de oportunidades, mejorar la eficiencia operativa y dar seguimiento a prospectos. En el nivel del cliente final, se identifican usuarios prepago con características como recargas frecuentes, gasto mensual constante, antigüedad en la compañía y uso activo de servicios móviles. Estos clientes necesitan ofertas claras, personalizadas y poco invasivas que les permitan decidir de manera rápida y sencilla.

### Clientes Objetivo

- **Comprensión profunda de los clientes objetivo:**  
  **R=/** Sí. En el proyecto se identifican claramente los clientes objetivo, los cuales se dividen en público interno y público externo. El público interno corresponde al área comercial, marketing y asesores de la empresa de telecomunicaciones, quienes utilizarán el sistema para identificar oportunidades de migración y gestionar prospectos. El público externo está conformado por clientes de planes prepago que presentan un comportamiento de consumo activo, como recargas frecuentes, gasto mensual constante y antigüedad en el servicio. Esta segmentación demuestra que existe una comprensión clara de quiénes utilizarán el sistema y quiénes serán impactados por él.

- **Comportamientos y preferencias:**  
  **R=/** Sí. Se presentan insights relevantes sobre el comportamiento de los clientes prepago, como la frecuencia de recargas, el gasto promedio mensual, el uso continuo de servicios móviles y la permanencia en la compañía. Estos factores permiten identificar clientes con alta probabilidad de migrar a planes postpago. Además, se reconoce que el área comercial necesita automatizar la detección de oportunidades y obtener métricas sobre las campañas, lo que justifica el desarrollo de un sistema que analice datos de consumo, envíe ofertas automáticas y registre la intención del cliente. Estos insights orientan el diseño del sistema hacia una solución basada en datos y enfocada en mejorar la conversión comercial.

### Conclusión

El análisis del mercado demuestra que existe una oportunidad clara para implementar un sistema inteligente de migración de clientes prepago a postpago en el sector de telecomunicaciones. La propuesta responde tanto a las necesidades internas de automatización, control y seguimiento comercial de las empresas, como a las características y comportamientos del cliente final. De esta manera, el proyecto presenta coherencia entre la problemática identificada, la segmentación del mercado y la solución planteada.

---

## Sección 3: Producto o Servicio

### Descripción del Producto / Servicio
- **Características y funcionalidades**: ¿Cuáles son las características principales del producto/servicio?
- **Solución al problema del cliente**: ¿Cómo el producto/servicio resuelve el problema del cliente?

### Propuesta de Valor
- **Claridad en la propuesta de valor**: ¿Qué es lo que hace único al producto/servicio?
- **Beneficios clave para el cliente**: ¿Qué beneficios se destacan para el cliente?

---

# Diseño y Ejecución de Pruebas Funcionales

## 1. Trazabilidad: Historia de Usuario -> Caso de Prueba -> Error

### 📖 Historia de Usuario (HU): RF11 - Registro de Recargas
**Descripción:** Como Asesor o Administrador, necesito registrar, visualizar y editar las recargas de los clientes prepago para llevar un control del sistema.

#### Criterios de Aceptación (Formato BDD)
1. **Dado** que soy un usuario con rol "Asesor" o "Administrador" autenticado en el sistema.
   **Cuando** ingreso a la pantalla de "Registro de Recargas" y envío el formulario con datos válidos.
   **Entonces** el sistema debe registrar la recarga en la base de datos y mostrar un mensaje de éxito.

2. **Dado** que soy un usuario con rol "Asesor".
   **Cuando** intento navegar a la vista de "Configuración global" o "Gestión de Usuarios".
   **Entonces** el sistema no debe mostrarme esos botones en el menú lateral y debe denegarme el acceso.

---

## 2. Casos de Prueba (CP) Diseñados

| ID CP | Descripción de la Prueba | Criterio Asociado | Datos de Prueba | Resultado Esperado | Estado |
|---|---|---|---|---|---|
| **CP-11-01** | Creación exitosa de recarga | Criterio 1 | Cliente: 3001234567, Monto: 20000 | Recarga HTTP 201 (Created) y mensaje verde en UI. | ✅ Aprobado |
| **CP-11-02** | Validación campos vacíos | Criterio 1 | Cliente: nulo, Monto: vacío | La interfaz bloquea el formulario (HTML required). | ✅ Aprobado |
| **CP-19-01** | Ocultamiento de menú (RBAC) | Criterio 2 | Rol: Agente / Asesor | Botones de Admin no existen en el sidebar (`d-none`). | ✅ Aprobado (Tras corrección) |

---

## 3. Ejecución de Pruebas y Reporte de Errores (Bugs)

Durante la ejecución de las pruebas funcionales del Sprint, se evidenció el siguiente escenario:

* **Reporte de Error asociado a CP-19-01:**
  * **Problema encontrado (Bug):** Al ejecutar la prueba manual en la vista [clientes.html](cci:7://file:///c:/Users/juand/OneDrive/Documentos/Pc/EAFIT/Semestre%207/Proyecto%202/Proyecto/frontend/clientes.html:0:0-0:0), la lógica RBAC estaba incompleta. Esto causaba que, incluso siendo Administrador, los botones de *Bitácora* y *Configuración* desaparecieran de la interfaz gráfica.
  * **Evidencia del Error:** (Aquí puedes poner los pantallazos que me mandaste donde se cortaba el menú).
  * **Conexión (Link) al Bug en el Proyecto:** (Aquí pones el enlace al Issue del bug si lo creaste, ej: `#Bug-45`).
  * **Solución (Fix):** Se inyectó dinámicamente la función centralizada `SecurityService.initPage()` en todas las vistas HTML para garantizar que las validaciones de roles fueran consistentes. **[Evidencia del Commit `7cc14f7`]**


---

## Calidad del Software

### Estándares de Nominamiento
- **Estándar de nombramiento**: ¿Qué estándar de nombramiento se sigue en el proyecto? 
- **Documentación del estándar**: ¿Está documentado el estándar en la Wiki? 
- **Justificación**: ¿Por qué se eligió este estándar?

### Análisis Estático de Código
- **Herramientas de análisis estático**: ¿Qué herramientas de análisis estático de código se están utilizando?
- **Configuración**: ¿Cómo se ha configurado la herramienta? 
- **Justificación**: ¿Por qué se eligió esta herramienta?

### Puntos adicionales
- **Enforzamiento del estándar**: ¿Los estándares de nombramiento están siendo enforzados por las herramientas de análisis estático?
- **Soporte para corrección automática**: ¿La herramienta soporta corrección automática de errores estéticos?

---

## Extras

### Estrategia de Branching en Git
- **Estrategia de branching**: ¿Qué estrategia de branching se está utilizando? (GitFlow, Github Flow, Trunk Based Development, etc.)
- **Documentación**: ¿Está documentada en la Wiki la estrategia usada y su justificación?

### Pipeline de Integración Continua
- **Pipeline de calidad**: ¿Se tiene un pipeline de integración continua que automatiza el proceso de calidad?
- **Aprobación de Pull Requests**: ¿Se bloquea la fusión de un pull request hasta que el pipeline esté "green" y haya sido aprobado por un revisor?

### Herramientas de Seguridad y Vulnerabilidades
- **Análisis de seguridad**: ¿Se están utilizando herramientas de análisis de seguridad y vulnerabilidades?

---

## Desarrollo de Código

### Entregable Asociado
- **Desarrollo funcional mínimo viable (MVP)**: ¿El MVP contiene las funcionalidades planeadas en el Sprint 1?

### Desarrollo Sprint 1

#### Cumplimiento Funcional
- **Historias de Usuario implementadas**: ¿Las historias de usuario planeadas para el Sprint 1 fueron implementadas correctamente en el MVP?

#### Gestión Técnica del Desarrollo
- **Herramientas de desarrollo**: ¿Se usaron adecuadamente las herramientas de desarrollo como Git?

---

## Comentarios Adicionales
- **Aquí puedes agregar cualquier otra información relevante que se quiera destacar sobre el trabajo realizado o próximos pasos a seguir.**