¡Hola! Como experto en Product Management, me encanta el desafío. El mercado de los ATS (Applicant Tracking Systems) es competitivo (con jugadores como Greenhouse, Lever o Workable), pero siempre hay espacio para herramientas que prioricen la **Experiencia de Usuario (UX)**, la **Colaboración Real** y una **IA pragmática** que realmente ahorre tiempo.

Para una startup como LTI, no podemos construir todo el primer día. Debemos enfocarnos en un **MVP (Producto Mínimo Viable)** robusto que evolucione.

A continuación, presento el backlog de funcionalidades priorizado estratégicamente desde los cimientos ("Must-haves") hasta los diferenciadores de alto valor ("Delighters").

---

### Fase 1: El Núcleo Operativo (Los Cimientos)
*Sin esto, no tienes un producto funcional. Es la infraestructura básica para centralizar datos.*

**1. Gestión de Vacantes (Job Management) y Multilingüe**
* **Descripción:** Capacidad para crear, editar, publicar y cerrar vacantes.
* **Por qué es prioridad:** Es el punto de partida de cualquier proceso.
* **Feature Clave:** Editor de texto rico y campos personalizados (salario, ubicación, remoto/híbrido).

**2. Base de Datos de Candidatos y "Parsing" de CVs**
* **Descripción:** Cuando se sube un PDF/Word, el sistema debe extraer automáticamente nombre, email, teléfono, habilidades y experiencia sin que el reclutador tenga que copiar y pegar.
* **Por qué es prioridad:** La entrada manual de datos mata la eficiencia. El "CV Parsing" es un estándar de la industria.



**3. Pipeline Visual de Candidatos (Estilo Kanban)**
* **Descripción:** Un tablero visual donde se pueda arrastrar y soltar (drag-and-drop) a los candidatos entre etapas (ej: Aplicó -> Entrevista Telefónica -> Desafío Técnico -> Oferta).
* **Por qué es prioridad:** Ofrece claridad inmediata sobre el estado del "funnel" de contratación.

**4. Página de Carreras (Career Site) Básica (White-label)**
* **Descripción:** Una página pública generada automáticamente donde los candidatos pueden ver las ofertas y postularse.
* **Por qué es prioridad:** Necesitas un lugar donde aterrice el tráfico para captar los datos.

---

### Fase 2: Colaboración y Eficiencia (El Valor Diferencial de LTI)
*Aquí es donde cumplimos la promesa de "mejorar la colaboración y eficiencia".*

**5. Sincronización de Email y Calendario (Gmail/Outlook)**
* **Descripción:** Los correos enviados desde el ATS aparecen en el Gmail del reclutador y viceversa. Sincronización bidireccional de calendario para ver disponibilidad.
* **Por qué es prioridad:** Evita el "context switching" (cambiar de pestañas). Si el reclutador tiene que salir del ATS para enviar un mail, hemos fallado.

**6. Scorecards (Tarjetas de Evaluación) Colaborativas**
* **Descripción:** Formularios estandarizados para que los Hiring Managers evalúen a los candidatos post-entrevista con criterios objetivos (1-5 estrellas, comentarios).
* **Por qué es prioridad:** Elimina el sesgo y centraliza el feedback. Es vital para la colaboración Manager-Reclutador.

**7. Sistema de @Menciones y Notas Internas**
* **Descripción:** Un chat o hilo de comentarios dentro del perfil del candidato. Poder poner *"@Juan, revisa el portafolio de este candidato"*.
* **Por qué es prioridad:** Reemplaza las cadenas de correo interminables y mantiene la conversación contextualizada.



---

### Fase 3: Automatización e Inteligencia Artificial (El Acelerador)
*Funcionalidades para reducir la carga operativa y asistir en la toma de decisiones.*

**8. Generador de Descripciones de Puesto con IA (GenAI)**
* **Descripción:** El usuario pone "Ingeniero Java Senior" y la IA redacta la vacante completa optimizada para SEO e inclusión.
* **Por qué es prioridad:** Soluciona el problema de la "página en blanco" y acelera la publicación de ofertas.

**9. "Killer Questions" y Filtros Automáticos**
* **Descripción:** Preguntas de descalificación automática al aplicar (ej: "¿Tienes permiso de trabajo en el país?"). Si responde "No", el sistema lo mueve a "Rechazado" y envía un email de cortesía automáticamente.
* **Por qué es prioridad:** Limpia el pipeline de candidatos no viables sin intervención humana.

**10. Asistente de IA para Resumen y Matching**
* **Descripción:** La IA lee el perfil del candidato y genera un resumen de 3 líneas destacando pros y contras respecto a la vacante. Asigna un "Score de compatibilidad" (0-100%).
* **Por qué es prioridad:** Ayuda al reclutador a priorizar qué CV leer primero cuando tiene 200 aplicantes.

---

### Fase 4: Analítica y Escalabilidad (Madurez del Producto)
*Necesario para venderle a empresas medianas y grandes.*

**11. Automatización de Flujos de Trabajo (Triggers)**
* **Descripción:** *"Si un candidato es movido a la etapa 'Oferta', notificar al Manager y enviar formulario de datos bancarios al candidato".*
* **Por qué es prioridad:** Reduce el error humano en procesos repetitivos.

**12. Reportes y Dashboards (Time-to-Hire, Sources)**
* **Descripción:** Métricas sobre cuánto se tarda en contratar, de dónde vienen los mejores candidatos (LinkedIn vs. Indeed) y cuellos de botella.
* **Por qué es prioridad:** Los directores de HR necesitan datos para justificar presupuestos.

**13. Cumplimiento GDPR/Privacidad**
* **Descripción:** Gestión de consentimiento de datos y borrado automático de CVs antiguos.
* **Por qué es prioridad:** Es legalmente obligatorio en Europa y cada vez más estricto en Latam, pero se puede gestionar manualmente al inicio si la base de datos es pequeña.

---

### Resumen de Prioridades para LTI

| Prioridad | Foco | Objetivo Principal |
| :--- | :--- | :--- |
| **P1** | Core & Datos | Que el sistema funcione y almacene información. |
| **P2** | Colaboración | Que Managers y Reclutadores hablen en la plataforma. |
| **P3** | IA & Automatización | Reducir tareas manuales y aportar "magia". |
| **P4** | Analytics | Medir y optimizar el proceso. |

-----

### Lean Canvas: LTI ATS (Applicant Tracking System)

| 1. Problema (Top 3) | 2. Solución | 3. Propuesta de Valor Única (UVP) |
| :--- | :--- | :--- |
| **1. Silos de comunicación:** Reclutadores y Managers hablan por WhatsApp/Email, perdiendo feedback valioso.<br>**2. Tareas manuales repetitivas:** Copiar datos de CVs, agendar entrevistas manualmente consume el 40% del tiempo.<br>**3. "Black hole" de datos:** Los ATS actuales son depósitos de CVs antiguos y difíciles de consultar, no ayudan a decidir. | **1. Hub Colaborativo:** Chat en tiempo real, @menciones y scorecards integrados en el perfil del candidato.<br>**2. Automatización IA:** Parsing de CVs, auto-agendamiento y redacción de emails/vacantes.<br>**3. Pipeline Inteligente:** Recomendaciones de match automáticas para priorizar talento. | **"La primera plataforma de contratación donde los Hiring Managers realmente quieren entrar."**<br><br>*Sub-promesa:* Reduce tu tiempo de contratación (Time-to-Hire) en un 30% gracias a la colaboración real y la IA. |

| 4. Ventaja Injusta (Diferencial) | 5. Segmentos de Cliente |
| :--- | :--- |
| **Product-Led Growth (PLG) para Managers:**<br>La mayoría de los ATS se diseñan para HR y son odiados por los jefes de equipo. Nuestra UX está diseñada para que el Manager la use sin capacitación (como usar Slack o Trello).<br>*(Nota: La verdadera ventaja injusta se construye con el tiempo, al inicio será nuestra obsesión con la UX).* | **Early Adopters (Tu foco inicial):**<br>Scale-ups tecnológicas (50-200 empleados) en crecimiento rápido. Valoran la velocidad y ya usan herramientas colaborativas (Slack, Notion).<br><br>**Clientes Objetivo:**<br>Empresas medianas que están profesionalizando su departamento de HR y sufren con Excel o ATSs legacy (muy viejos). |

| 6. Canales | 7. Métricas Clave |
| :--- | :--- |
| **Inbound:** Contenido sobre "Modern Hiring" en LinkedIn y Blog (SEO).<br>**Outbound:** Ventas directas a Directores de HR en LinkedIn.<br>**Partnerships:** Integraciones con Job Boards (LinkedIn, Indeed) y HRIS (Sistemas de nómina). | **1. MRR (Ingreso Recurrente Mensual).**<br>**2. Activación de Managers:** % de Managers que dejan feedback en la plataforma (valida la colaboración).<br>**3. Time-to-Hire:** Si bajamos este tiempo, el cliente renueva.<br>**4. CAC vs LTV:** Costo de adquirir cliente vs Valor de vida. |

| 8. Estructura de Costos | 9. Flujo de Ingresos |
| :--- | :--- |
| **Desarrollo:** Salarios de equipo técnico (Backend, Frontend, Data Scientist para IA).<br>**Costos de API:** Tokens de OpenAI/Anthropic (esto puede ser caro si no se optimiza) y Proveedores de Email.<br>**Infraestructura:** Nube (AWS/Google Cloud).<br>**Ventas y Marketing:** Comisiones y publicidad. | **Modelo SaaS B2B (Suscripción):**<br><br>**Opción A (Recomendada):** Por "Asiento de Reclutador" (Managers gratis ilimitados para fomentar colaboración).<br>Ej: $99/mes por reclutador.<br><br>**Opción B:** Por tramos de empleados activos en la empresa.<br>Ej: Hasta 50 empleados ($150/mes). |

-----

### Caso de Uso 1: Creación Colaborativa de Vacante con IA

**El problema del Canvas:** "Silos de comunicación" y "Tareas manuales" (la página en blanco).
**Objetivo:** Que el Hiring Manager (HM) solicite un recurso y la vacante esté publicada en minutos, no en días, con calidad profesional.

**Descripción del Flujo:**

1.  **Solicitud:** El Hiring Manager entra a LTI y llena un formulario "Express" (solo 4 campos: Título, Seniority, Skills clave, Rango Salarial).
2.  **Generación IA:** El motor de IA (integrado con OpenAI/Anthropic) toma esos inputs y redacta una Descripción de Puesto (JD) completa, atractiva y optimizada para SEO.
3.  **Refinamiento:** El Reclutador recibe una notificación, revisa el borrador de la IA, ajusta detalles de tono y marca.
4.  **Publicación:** Con un clic, se publica en el Career Site y se distribuye a LinkedIn/Indeed.

**Diagrama de Flujo (Mermaid):**

```mermaid
graph LR
    A[Hiring Manager] -->|Input: Datos Clave| B(LTI: Motor GenAI)
    B -->|Genera Borrador JD| C[Reclutador]
    C -->|Revisión y Ajuste| D{¿Aprobado?}
    D -- No --> C
    D -- Sí --> E[Publicación Automática]
    E --> F((Job Boards & Career Site))
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#bbf,stroke:#333,stroke-width:2px
```

-----

### Caso de Uso 2: Triaje Inteligente de Candidatos (Screening)

**El problema del Canvas:** "Black hole de datos" y tiempo perdido leyendo CVs irrelevantes.
**Objetivo:** Que el reclutador solo dedique tiempo a candidatos viables gracias al pre-procesamiento de la IA.

**Descripción del Flujo:**

1.  **Recepción:** El candidato aplica (vía LinkedIn o Web) y sube su PDF.
2.  **Parsing & Scoring:** El sistema extrae los datos (Parsing) y la IA compara el CV contra los requisitos de la vacante, asignando un **% de Match**.
3.  **Automatización:** Si el candidato tiene "Killer Questions" fallidas (ej: sin visa), se rechaza automáticamente.
4.  **Shortlist:** El Reclutador ve el top 10% de candidatos rankeados, valida el perfil humano y mueve a los mejores a la etapa "Revisión del Manager".
5.  **Notificación:** El Manager recibe una alerta en Slack/Teams: "Tienes 3 candidatos top para revisar".

**Diagrama de Flujo (Mermaid):**

```mermaid
graph TD
    A[Candidato Aplica] --> B(LTI: CV Parsing)
    B --> C{Killer Questions}
    C -- Falló --> D[Rechazo Automático + Email]
    C -- Pasó --> E(LTI: IA Scoring & Match %)
    E --> F[Dashboard Reclutador]
    F -->|Filtrado Manual| G{¿Es viable?}
    G -- No --> D
    G -- Sí --> H[Mover a 'Revisión Manager']
    H --> I((Notificación Slack al Manager))

    style B fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#f9f,stroke:#333,stroke-width:2px
    style I fill:#bbf,stroke:#333,stroke-width:2px
```

-----

### Caso de Uso 3: Entrevista y Feedback en Tiempo Real

**El problema del Canvas:** La desconexión entre la entrevista y la decisión (feedback perdido en correos).
**Objetivo:** Centralizar la evaluación cualitativa inmediatamente después de la entrevista para reducir el *Time-to-Hire*.

**Descripción del Flujo:**

1.  **Agendamiento:** Se coordina la entrevista (sincronización de calendario Google/Outlook).
2.  **Entrevista:** El Manager entrevista al candidato.
3.  **Trigger (Gatillo):** 5 minutos antes de terminar la entrevista (o al finalizar el tiempo agendado), LTI envía un "Push Notification" o Email al Manager.
4.  **Scorecard:** El Manager abre la notificación y llena una **Scorecard rápida** (5 estrellas + 2 campos de texto: Pros/Contras) desde el móvil o desktop.
5.  **Decisión:** El feedback se guarda en el perfil del candidato. Si todos los entrevistadores dan "Thumbs up", el sistema sugiere al Reclutador "Avanzar a Oferta".

**Diagrama de Flujo (Mermaid):**

```mermaid
graph TD
    A[Entrevista Agendada] --> B((Evento de Calendario))
    B -->|Tiempo cumplido| C(LTI: Trigger Automático)
    C -->|Envía Prompt| D[Hiring Manager]
    D -->|Llena Scorecard en App| E{Evaluación}
    E -- Negativa --> F[Flag: No contratar]
    E -- Positiva --> G[Flag: Candidato Fuerte]
    F & G --> H[Perfil Centralizado del Candidato]
    H --> I[Alerta al Reclutador para Siguientes Pasos]

    style C fill:#bbf,stroke:#333,stroke-width:2px
    style E fill:#f9f,stroke:#333,stroke-width:2px
```

-----

## 🏗️ Modelo de Datos Básico del ATS (LTI)

### 1\. Entidades y Atributos

| Entidad | Atributo (Nombre) | Tipo de Dato | Descripción |
| :--- | :--- | :--- | :--- |
| **Vacante** | `id_vacante` | UUID/PK | Identificador único de la vacante. |
| | `titulo` | String | Título del puesto (Ej: Ingeniero de Software Senior). |
| | `descripcion` | Texto Largo | Generada por IA y editada. |
| | `etapa_actual` | String | Etapa en el pipeline (Ej: Screening, Entrevista Técnica, Oferta). |
| | `id_manager_a_cargo` | FK (Usuario) | Relación 1:1 con el Hiring Manager. |
| | `salario_rango` | String | Rango salarial (Ej: $40k - $60k). |
| | `fecha_cierre` | Date | Fecha objetivo para llenar la vacante. |
| **Candidato** | `id_candidato` | UUID/PK | Identificador único del candidato. |
| | `nombre_completo` | String | Nombre y apellido del candidato. |
| | `email` | String | Contacto principal (único). |
| | `telefono` | String | Número de teléfono. |
| | `cv_texto_parseado` | Texto Largo | Datos del CV extraídos por el *parsing* (usado por la IA). |
| | `ai_score_match` | Decimal | Puntuación de compatibilidad con la vacante (0.0 a 1.0). |
| | `url_perfil_linkedin` | String | URL del perfil de LinkedIn. |
| **Postulación** | `id_postulacion` | UUID/PK | Identificador único de esta aplicación. |
| | `id_vacante` | FK (Vacante) | Vacante a la que aplica (Relación M:1). |
| | `id_candidato` | FK (Candidato) | Candidato que aplica (Relación M:1). |
| | `fecha_aplicacion` | Timestamp | Momento exacto de la aplicación. |
| | `etapa_actual_post` | String | Etapa individual en el pipeline de *esta* postulación. |
| **Usuario** | `id_usuario` | UUID/PK | Identificador único de reclutador o manager. |
| | `email` | String | Email de inicio de sesión. |
| | `rol` | Enum (String) | (Recruiter, Hiring Manager, Admin). |
| | `ultimo_login` | Timestamp | Para medir actividad. |
| **Evaluación** | `id_evaluacion` | UUID/PK | Identificador único del feedback. |
| | `id_postulacion` | FK (Postulación) | Postulación que se está evaluando. |
| | `id_evaluador` | FK (Usuario) | Usuario que realiza la evaluación (Hiring Manager). |
| | `score_total` | Decimal | Puntuación total (ej: 4.5 de 5). |
| | `comentario_pros` | Texto | Comentarios cualitativos positivos (esencial para colaboración). |
| | `comentario_contras` | Texto | Comentarios cualitativos negativos. |
| | `fecha_evaluacion` | Timestamp | Fecha en que se completó la Scorecard. |

-----

## 2\. Relaciones del Modelo

El modelo se centra en la relación **"Muchos a Muchos"** (M:N) entre Candidato y Vacante, manejada por la tabla intermedia **Postulación**.

| Entidad Origen | Tipo de Relación | Entidad Destino | Clave Foránea (FK) | Descripción de la Colaboración |
| :--- | :--- | :--- | :--- | :--- |
| **Usuario** | 1:M (1 manager a M vacantes) | **Vacante** | `id_manager_a_cargo` | Define al responsable directo de la vacante (Hiring Manager). |
| **Vacante** | 1:M (1 vacante a M postulaciones) | **Postulación** | `id_vacante` | **CORE:** Define las aplicaciones recibidas para un puesto. |
| **Candidato** | 1:M (1 candidato a M postulaciones) | **Postulación** | `id_candidato` | **CORE:** Un candidato puede postularse a múltiples vacantes. |
| **Postulación** | 1:M (1 postulación a M evaluaciones) | **Evaluación** | `id_postulacion` | **FEEDBACK:** Almacena todos los *scorecards* relacionados con esa postulación específica. |
| **Usuario** | 1:M (1 evaluador a M evaluaciones) | **Evaluación** | `id_evaluador` | Identifica quién dio el feedback (necesario para la colaboración en tiempo real). |

-----

## 3\. Diagrama de Relación de Entidades (ERD)

Este diagrama representa la conexión lógica de las tablas.

```mermaid
erDiagram
    USUARIO {
        UUID id_usuario PK
        String email
        String rol "Reclutador/Manager"
    }

    VACANTE {
        UUID id_vacante PK
        String titulo
        TextoLarge descripcion
        UUID id_manager_a_cargo FK "Usuario"
    }

    CANDIDATO {
        UUID id_candidato PK
        String email
        TextoLarge cv_texto_parseado "Para la IA"
        Decimal ai_score_match
    }

    POSTULACION {
        UUID id_postulacion PK
        UUID id_vacante FK
        UUID id_candidato FK
        Timestamp fecha_aplicacion
        String etapa_actual_post
    }

    EVALUACION {
        UUID id_evaluacion PK
        UUID id_postulacion FK
        UUID id_evaluador FK "Usuario"
        Decimal score_total
        Texto comentario_pros
    }

    USUARIO ||--o{ VACANTE : es_manager_de
    VACANTE ||--o{ POSTULACION : recibe
    CANDIDATO ||--o{ POSTULACION : aplica_a
    POSTULACION ||--o{ EVALUACION : tiene
    USUARIO ||--o{ EVALUACION : realiza
```

-----

## 🏗️ Diseño del Sistema a Alto Nivel (LTI ATS)

La arquitectura se divide en tres capas principales: la **Capa de Presentación**, la **Capa de Aplicación (Microservicios)** y la **Capa de Datos y Servicios Externos**.

### 1\. Capa de Presentación (Frontend)

Esta capa garantiza la **colaboración sin fricción** y la **gran UX** que queremos.

  * **Aplicación Web (SPA):** La interfaz principal para Reclutadores y Managers. Debe ser ágil y responsiva para tareas como el *drag-and-drop* en el pipeline y la edición de vacantes.
  * **Aplicación Móvil/PWA:** Esencial para que los **Hiring Managers** completen rápidamente los *Scorecards* y aprueben vacantes (Cumple el Caso de Uso 3: Feedback en Tiempo Real).
  * **API Gateway:** Punto de entrada único para todas las solicitudes del cliente. Se encarga de la seguridad (autenticación) y el enrutamiento a los microservicios correctos.

### 2\. Capa de Aplicación (Microservicios)

Esta es la columna vertebral del sistema, donde se ejecutan la lógica de negocio, las automatizaciones y la IA. Al ser microservicios, LTI puede escalar estas funciones de manera independiente.

| Microservicio | Responsabilidad Principal | Interacciones Clave |
| :--- | :--- | :--- |
| **Servicio de Vacantes** | Gestión de `Vacante`s. Maneja la creación, edición y estados del pipeline. | Se comunica con el **Servicio de IA** para el borrador inicial. |
| **Servicio de Candidatos** | Gestión de `Candidato`s. Responsable del *CV Parsing* y la centralización del perfil. | Recibe datos del **Servicio de Ingreso** y envía al **Servicio de IA** para el *scoring*. |
| **Servicio de IA & Scoring** | Motor principal de Inteligencia Artificial. | **Generación de Contenido:** Usa LLM (Ej. OpenAI/Anthropic) para crear JDs.<br>**Scoring:** Calcula el `ai_score_match`. |
| **Servicio de Colaboración** | Maneja las `@menciones`, notificaciones push y la lógica de las **Evaluaciones** (*Scorecards*). | Se activa por eventos del **Servicio de Vacantes** (ej: "Candidato movido a entrevista"). |
| **Servicio de Integración/Ingreso** | Punto de contacto con el mundo exterior. | Recibe postulaciones de *Job Boards* (webhooks) y sincroniza calendarios (Google/Outlook). |

### 3\. Capa de Datos y Servicios Externos

Donde residen los datos y las herramientas críticas de terceros.

  * **Base de Datos Principal (SQL/NoSQL):** Almacena datos relacionales críticos (Vacantes, Usuarios, Postulaciones).
  * **Almacén de Documentos:** Para guardar archivos binarios (CVs originales, documentos de identidad).
  * **Broker de Mensajes (Ej. Kafka/RabbitMQ):** Esencial para la arquitectura *event-driven*. Permite que el **Servicio de Candidatos** notifique al **Servicio de IA** de un nuevo CV sin esperar una respuesta inmediata.
  * **Servicios Externos:** Proveedores de correo, APIs de LLM (IA), y APIs de calendario.

-----

## 🎨 Diagrama de Arquitectura de Alto Nivel

Este diagrama ilustra el flujo de datos clave, desde la aplicación del candidato hasta el sistema interno, utilizando el Broker de Mensajes para la comunicación asíncrona (Automatización).

```mermaid
graph TD
    subgraph Capa de Presentación
        A[Web App (Reclutador/Manager)]
        B[Mobile/PWA (Hiring Manager)]
    end

    API_GW(API Gateway)

    subgraph Capa de Aplicación (Microservicios)
        SVC_VAC[Servicio de Vacantes]
        SVC_CAND[Servicio de Candidatos]
        SVC_COLL[Servicio de Colaboración/Feedback]
        SVC_IA[Servicio de IA & Scoring]
        SVC_INT[Servicio de Integración]
    end

    subgraph Capa de Datos y Servicios Externos
        DB(BD Principal SQL/NoSQL)
        BROKER[Broker de Mensajes (Kafka)]
        EXT_LLM[API de LLM (IA Externa)]
        EXT_CAL[Servicios de Calendario]
    end

    A --> API_GW
    B --> API_GW
    EXT_CAL --> SVC_INT

    API_GW --> SVC_VAC
    API_GW --> SVC_CAND
    API_GW --> SVC_COLL
    
    % Flujo Asíncrono (Event-Driven)
    SVC_INT -->|Nuevo CV| BROKER
    SVC_CAND -->|Nuevo Candidato| BROKER
    SVC_VAC -->|Vacante Creada| BROKER
    
    BROKER --> SVC_IA
    BROKER --> SVC_COLL

    % Flujo IA
    SVC_IA --> EXT_LLM
    SVC_IA --> DB

    % Persistencia y Datos
    SVC_VAC --> DB
    SVC_CAND --> DB
    SVC_COLL --> DB
    
    % Flujo Colaboración (Ej: Notificación)
    SVC_COLL --> A
    SVC_COLL --> B
```

### Justificación de la Arquitectura

1.  **Agilidad de la Startup:** El diseño de Microservicios permite al equipo de LTI desarrollar y desplegar funcionalidades de forma independiente y rápida.
2.  **Manejo de Picos de Carga (Scaling):** El **Servicio de IA y Scoring** puede recibir picos de demanda cuando se publica una vacante popular. La arquitectura permite escalar *solo* este servicio sin afectar la latencia del **Servicio de Vacantes**.
3.  **Event-Driven (Automatización):** El uso del **Broker de Mensajes** es clave para la automatización. Cuando un candidato aplica (evento), dispara el *parsing* y el *scoring* de forma asíncrona sin bloquear la experiencia del usuario. Igualmente, cuando un manager deja un feedback (evento), el **Servicio de Colaboración** puede enviar una alerta al reclutador (cumpliendo con la **eficiencia**).

-----

El Diagrama C4 nos permite hacer zoom en la arquitectura de alto nivel que ya definimos. Usaremos dos niveles:

1.  **Nivel 2 (Contenedor):** Para re-contextualizar dónde se encuentra el Servicio de Vacantes dentro de la arquitectura general.
2.  **Nivel 3 (Componente):** Para detallar los componentes internos, sus responsabilidades y cómo se integran con la base de datos y otros microservicios.

-----

## 🌎 Diagrama C4 Nivel 2: Contenedor (Contexto General)

Este diagrama muestra al **Servicio de Vacantes** como uno de los contenedores principales dentro del Sistema ATS de LTI, interactuando con otros microservicios, el Frontend y la base de datos.

| Elemento | Descripción |
| :--- | :--- |
| **[C] Web App** | Aplicación web de una sola página para el Reclutador y el Manager. |
| **[C] API Gateway** | Punto de entrada unificado y seguro para todas las solicitudes. |
| **[C] SVC\_VAC (Vacantes)** | El microservicio a detallar. Maneja la lógica de las vacantes. |
| **[C] SVC\_IA** | Microservicio responsable de generar contenido y hacer *scoring*. |
| **[C] Broker (Kafka)** | Bus de mensajes para la comunicación asíncrona. |
| **[C] BD Principal** | Base de datos relacional para la persistencia de datos críticos. |

```mermaid
C4Container
    Container(webapp, "Web App", "SPA, HTML/JS", "La interfaz principal para Reclutadores y Hiring Managers.")
    Container(api_gateway, "API Gateway", "Node.js/Nginx", "Rutea las peticiones e implementa la seguridad.")
    
    Container_Boundary(microservices, "Sistema ATS LTI (Microservicios)") {
        Container(svc_vac, "Servicio de Vacantes", "Java/Spring Boot", "Gestiona el ciclo de vida de la vacante, pipeline y colaboración.")
        Container(svc_ia, "Servicio de IA & Scoring", "Python/LLMs", "Genera descripciones y calcula el score de compatibilidad.")
        Container(svc_candidatos, "Servicio de Candidatos", "Go", "Gestiona el parsing de CVs y el repositorio de candidatos.")
    }
    
    Container(db, "BD Principal", "PostgreSQL", "Almacena Vacantes, Postulaciones, Usuarios, etc.")
    Container(broker, "Broker de Mensajes", "Apache Kafka", "Bus asíncrono para la comunicación event-driven.")

    Rel(webapp, api_gateway, "Usa", "HTTPS/JSON")
    Rel(api_gateway, svc_vac, "Llama a la API", "HTTPS/JSON")
    Rel(svc_vac, db, "Lee y Escribe", "SQL/JDBC")
    Rel(svc_vac, svc_ia, "Solicita", "HTTPS/JSON")
    Rel(svc_vac, broker, "Publica Eventos", "EVT: Vacante Creada")
    Rel(svc_ia, broker, "Consume Eventos", "EVT: Nuevo CV")
    Rel(svc_candidatos, db, "Lee y Escribe", "SQL/JDBC")
    Rel(svc_candidatos, broker, "Publica Eventos", "EVT: Candidato Registrado")
```

-----

## 🔎 Diagrama C4 Nivel 3: Componente (Servicio de Vacantes)

Ahora, nos enfocamos en el contenido interno de `SVC_VAC` para entender cómo se ejecuta el **Caso de Uso 1 (Creación Colaborativa)**.

| Componente | Responsabilidad Principal |
| :--- | :--- |
| **Controlador Vacante** | Punto de entrada RESTful. Recibe solicitudes CRUD (`GET`, `POST`, `PUT`). |
| **Motor de Lógica** | Lógica de negocio central: Validaciones, gestión del pipeline (mover etapas), y notificaciones internas. |
| **Integrador IA** | Módulo que llama de manera síncrona al **Servicio de IA** para obtener el borrador de la descripción. |
| **Repositorio Vacante** | Interfaz de acceso a la base de datos (OR-Mapper, Ej: JPA). Traduce objetos a SQL. |
| **Publicador de Eventos** | Emite mensajes al **Broker de Mensajes** para comunicación asíncrona (Ej: Notificar que la vacante está *Publicada*). |

```mermaid
C4Component
    Container_Boundary(svc_vac, "Servicio de Vacantes (SVC_VAC)") {
        Component(controller, "Controlador Vacante", "REST API", "Maneja las solicitudes de Manager/Reclutador (Crear, Editar, Mover etapa).")
        Component(logic, "Motor de Lógica", "Java Class", "Contiene las reglas de negocio, validación y flujos del pipeline.")
        Component(ia_integrator, "Integrador IA", "HTTP Client", "Llama al Servicio de IA para generar JDs.")
        Component(repository, "Repositorio Vacante", "JPA/ORM", "Abstrae el acceso a la Base de Datos (Tabla Vacante).")
        Component(event_publisher, "Publicador de Eventos", "Kafka Client", "Emite eventos de estado de vacante al Broker.")
    }

    Container(svc_ia, "Servicio de IA", "Python API", "Genera el borrador de la JD.")
    Container(broker, "Broker de Mensajes", "Kafka", "Bus de Eventos Asíncronos.")
    Container(db, "BD Principal", "PostgreSQL", "Almacena la tabla 'Vacante'.")
    Container(api_gateway, "API Gateway", "Nginx", "Entrada de Solicitudes.")

    Rel(api_gateway, controller, "Llama a /vacantes/{id}")
    
    Rel(controller, logic, "Invoca funciones de negocio")
    Rel(logic, ia_integrator, "Llama para solicitar JD")
    Rel(ia_integrator, svc_ia, "Solicitud de Generación (Síncrona)")
    
    Rel(logic, repository, "Persiste/Actualiza el objeto Vacante")
    Rel(repository, db, "Lee y Escribe Vacantes")
    
    Rel(logic, event_publisher, "Dispara Evento 'Vacante Creada/Publicada'")
    Rel(event_publisher, broker, "Publica Mensaje (Asíncrono)")
```

