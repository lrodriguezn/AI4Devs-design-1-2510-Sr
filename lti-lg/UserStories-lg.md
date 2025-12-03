-----

## 1\. Gestión y Publicación de una Nueva Vacante

**Formato estándar:** "Como **Reclutador**, quiero **crear, editar y publicar una vacante** para **centralizar el proceso de contratación y captar postulaciones de candidatos**."

| Detalle | Contenido |
| :--- | :--- |
| **Descripción** | Permite al reclutador definir todos los parámetros de una nueva posición (título, descripción, rango salarial, ubicación, manager a cargo) y hacerla visible en la Página de Carreras (Career Site) de LTI. |
| **Criterios de Aceptación** | **Dado que** he iniciado sesión como Reclutador, **cuando** completo los campos obligatorios y hago clic en "Publicar", **entonces** la vacante aparece activa en el dashboard y en la Página de Carreras pública. <br> **Dado que** la vacante está publicada, **cuando** un Hiring Manager es asignado, **entonces** el Manager recibe una notificación de que es el responsable. |
| **Notas Adicionales** | Esta historia solo cubre la funcionalidad *manual* de creación. La funcionalidad de "Generación IA de Descripción" se abordará en una historia separada (Fase 3). |
| **Tareas** | \* **Diseño UI/UX:** Prototipo de formulario de creación de vacante. <br> \* **Backend:** Endpoint POST `/vacantes` para crear. <br> \* **Frontend:** Implementar el formulario de creación con campos de texto rico. <br> \* **Integración de Datos:** Enlazar la vacante con el `id_manager_a_cargo` (FK Usuario). <br> \* **Career Site Básico:** Renderizar la vacante activa en la página pública. |

-----

## 2\. Recepción y "Parsing" Automático de CVs

**Formato estándar:** "Como **Reclutador**, quiero **que el sistema extraiga automáticamente los datos de los CVs** para **no tener que ingresar manualmente la información de contacto y experiencia del candidato**."

| Detalle | Contenido |
| :--- | :--- |
| **Descripción** | Cuando un candidato aplica y sube un CV (PDF/DOCX), el **Servicio de Candidatos** debe procesar el documento y rellenar automáticamente el perfil del candidato en la base de datos, creando una nueva **Postulación**. |
| **Criterios de Aceptación** | **Dado que** un candidato sube un CV en PDF, **cuando** el sistema termina el *parsing*, **entonces** los campos `nombre_completo`, `email`, `telefono` y `cv_texto_parseado` se almacenan correctamente en la tabla `Candidato`. <br> **Dado que** el *parsing* es exitoso, **cuando** el Reclutador accede al perfil, **entonces** ve el estado de la postulación en la etapa inicial del *pipeline* para esa vacante. |
| **Notas Adicionales** | Esta es una funcionalidad de **Fase 1 (Núcleo Operativo)**. El *parsing* debe ser gestionado por el **Servicio de Candidatos** (asíncrono via Broker/Kafka si es posible, o síncrono para el MVP). |
| **Tareas** | \* **Integración API:** Conectar el **Servicio de Candidatos** con un proveedor de *CV Parsing* (o desarrollar una librería básica). <br> \* **Diseño de Flujo:** Definir la lógica de **Postulación** para manejar la relación M:N. <br> \* **Backend:** Implementar la lógica para que, al recibir el archivo, se cree la entidad `Candidato` y `Postulación`. <br> \* **Frontend:** Desarrollar la vista del perfil del candidato mostrando los campos parseados. |

-----

## 3\. Visualización y Gestión del Pipeline (Kanban)

**Formato estándar:** "Como **Reclutador**, quiero **ver todas las postulaciones en un tablero visual de arrastrar y soltar (Kanban)** para **obtener claridad inmediata sobre el estado del funnel de contratación**."

| Detalle | Contenido |
| :--- | :--- |
| **Descripción** | Implementación del **Pipeline Visual** de la Fase 1. Un tablero estilo Trello/Kanban donde las tarjetas de candidatos se pueden mover entre columnas que representan las etapas del proceso (ej. Aplicó, Screening, Entrevista, Oferta). |
| **Criterios de Aceptación** | **Dado que** el Reclutador está en la vista de una vacante, **cuando** arrastra una tarjeta de candidato de una columna a otra, **entonces** el campo `etapa_actual_post` en la base de datos se actualiza instantáneamente con el nombre de la nueva etapa. <br> **Dado que** un candidato tiene la etapa **"Entrevista"**, **cuando** el Reclutador entra al perfil, **entonces** ve un botón claro para agendar la reunión. |
| **Notas Adicionales** | El *pipeline* debe ser **configurable** por el cliente (Reclutador) en futuras iteraciones, pero para el MVP, se usará un conjunto de etapas predefinidas. |
| **Tareas** | \* **Backend:** Definir el *Schema* de las etapas del *pipeline* y el endpoint PUT para actualizar la etapa. <br> \* **Frontend:** Implementar la interfaz de tablero Kanban con funcionalidad *drag-and-drop* (ej. usando librerías como `React Beautiful DND`). <br> \* **Frontend/Backend:** Asegurar que la vista sea reactiva y que todos los reclutadores vean los cambios en tiempo real. |

-----

## 4\. Scorecard Colaborativo para Hiring Managers

**Formato estándar:** "Como **Hiring Manager**, quiero **llenar una tarjeta de evaluación estandarizada (Scorecard)** para **dar feedback objetivo y centralizado sobre las entrevistas**."

| Detalle | Contenido |
| :--- | :--- |
| **Descripción** | Implementa la funcionalidad de Scorecard de la Fase 2. El manager puede acceder al perfil del candidato y dejar su evaluación basada en criterios objetivos (ej. 1-5 estrellas) y comentarios cualitativos (Pros/Contras). |
| **Criterios de Aceptación** | **Dado que** el Hiring Manager ha entrevistado a un candidato, **cuando** llena y guarda la **Scorecard** (puntuación + comentarios), **entonces** una nueva entrada se crea en la tabla `Evaluación` enlazada a la `Postulación`. <br> **Dado que** la evaluación es guardada, **cuando** el Reclutador abre el perfil, **entonces** ve la puntuación y comentarios inmediatamente. |
| **Notas Adicionales** | Esta funcionalidad es clave para la UVP ("donde los Hiring Managers quieren entrar"), por lo que la UX debe ser extremadamente simple y rápida (pensada para móvil/PWA, como se menciona en la arquitectura). |
| **Tareas** | \* **Modelo de Datos:** Implementar la tabla `Evaluación` y sus FKs. <br> \* **Backend:** Endpoint POST `/evaluaciones` para crear el feedback. <br> \* **Frontend (Web/Mobile):** Diseñar y construir la interfaz de la Scorecard (selectores de estrella/radio buttons, campos de texto). <br> \* **Colaboración:** Implementar una vista consolidada que muestre el promedio de los scores de todos los evaluadores. |

-----

## 5\. Sistema de Menciones (@) y Notas Internas

**Formato estándar:** "Como **Usuario (Reclutador o Manager)**, quiero **poder mencionar a colegas y dejar notas** para **mantener la conversación contextualizada y eliminar cadenas de correo electrónico innecesarias**."

| Detalle | Contenido |
| :--- | :--- |
| **Descripción** | Implementación del hilo de comentarios interno (Fase 2) dentro del perfil del candidato para facilitar la colaboración. La mención debe generar una notificación al usuario mencionado. |
| **Criterios de Aceptación** | **Dado que** un Reclutador escribe un comentario y menciona a `@Juan`, **cuando** guarda la nota, **entonces** el texto se almacena en el sistema y Juan recibe una notificación por email o *push* (MVP: solo notificación dentro de la plataforma). <br> **Dado que** hay múltiples notas, **cuando** se ve el perfil del candidato, **entonces** las notas se muestran en orden cronológico inverso (el más nuevo arriba). |
| **Notas Adicionales** | Esta historia requiere un servicio de notificación básico que pueda identificar a los usuarios mediante el símbolo `@` y enlazarlos con sus IDs. Se puede implementar una tabla `Comentario` simple en la BD. |
| **Tareas** | \* **Backend:** Crear tabla `Comentario` (`id_usuario_origen`, `id_postulacion`, `texto`). <br> \* **Frontend:** Implementar el campo de texto con auto-completado/validación del símbolo `@` y la lista de usuarios. <br> \* **Backend/Frontend:** Lógica para que el sistema identifique el usuario mencionado y lo notifique internamente. <br> \* **Diseño UI:** Sección de "Actividad/Notas" en el perfil del candidato. |

-----

¡Claro! Analizar y puntuar el *backlog* es crucial para refinar la priorización. Usaremos una escala del 1 al 5 (siendo **5 el valor/impacto/urgencia más alto** y **5 la complejidad/riesgo más alto**).

A continuación, se presenta una tabla detallada que estima estas métricas para las funcionalidades previamente definidas en las Fases 1, 2 y 3. Las funcionalidades de la Fase 4 (Analítica) no se detallan en esta estimación inicial, ya que generalmente son posteriores al lanzamiento del MVP funcional.

---

## 📊 Estimación Detallada del Backlog (LTI ATS)

| Item | Prioridad (Original) | Impacto / Valor | Urgencia / Tendencia | Complejidad / Esfuerzo | Riesgos y Dependencias |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **P1.1. Gestión de Vacantes y Multilingüe** | P1 (Core) | **5** (Esencial) | **5** (El producto base) | 3 | Ninguno. Es la funcionalidad raíz. |
| **P1.2. Base de Datos y "Parsing" de CVs** | P1 (Core) | **5** (Esencial) | **4** (Estándar de la industria) | **4** | Depende de la API de *Parsing* de terceros (si aplica). Debe integrarse con la BD `Candidato`. |
| **P1.3. Pipeline Visual (Kanban)** | P1 (Core) | **4** (Clarity inmediata) | 3 | **4** | Requiere buen diseño de UX/Frontend para el *drag-and-drop*. Se basa en la BD `Postulación`. |
| **P1.4. Página de Carreras Básica (White-label)** | P1 (Core) | **5** (Captura de datos) | 3 | 2 | Requiere dominio y configuración inicial. Debe enlazarse a P1.1 (Vacantes). |
| --- | --- | --- | --- | --- | --- |
| **P2.5. Sincronización de Email y Calendario** | P2 (Colaboración) | **4** (Eficiencia) | **5** (Elimina *context switching*) | **5** | **Alto riesgo.** Dependencia directa de APIs de Google/Microsoft. Los cambios en APIs pueden romper la funcionalidad. |
| **P2.6. Scorecards Colaborativas** | P2 (Colaboración) | **5** (Valor UVP) | 4 | 3 | Requiere la implementación de la tabla `Evaluación`. Clave para la adopción por parte de los Managers. |
| **P2.7. Sistema de @Menciones y Notas** | P2 (Colaboración) | 3 | 3 | 3 | Se basa en la entidad `Postulación` y en el sistema de `Usuario`s. Requiere un sistema de notificaciones. |
| --- | --- | --- | --- | --- | --- |
| **P3.8. Generador de Descripciones con IA (GenAI)** | P3 (IA) | **4** (Acelera creación) | **5** (Tendencia clave, *wow factor*) | **4** | **Alto costo/riesgo.** Dependencia de la API de LLM (OpenAI, Anthropic). El costo por token debe monitorearse. |
| **P3.9. "Killer Questions" y Filtros Auto.** | P3 (IA/Automatización) | **5** (Limpieza Pipeline) | 4 | 3 | Se basa en P1.4 (Formulario de aplicación). La lógica de auto-rechazo debe ser precisa para evitar falsos negativos. |
| **P3.10. Asistente de IA para Resumen y Matching** | P3 (IA/Automatización) | **5** (Priorización) | **5** (Diferenciador clave) | **5** | **Alto esfuerzo.** Requiere el texto parseado (P1.2), y lógica compleja de *Vector DB* y LLM para el *Matching* (*ai_score_match*). |

---

¡Perfecto\! Vamos a desglosar la historia de usuario **P1.1. Gestión de Vacantes y Multilingüe** en los *tickets* de trabajo específicos que el equipo de desarrollo (Backend, Frontend y QA) necesita para completarla.

Esta funcionalidad es la base de todo el sistema, por lo que priorizaremos la creación, edición y visualización básica.

-----

## 🎟️ Tickets de Trabajo para P1.1

**Historia de Usuario Asociada:**

  * **Formato estándar:** "Como Reclutador, quiero crear, editar y publicar una vacante para centralizar el proceso de contratación y captar postulaciones de candidatos."

| ID Ticket | Título del Ticket | Equipo | Estimación (Puntos de Historia) | Tareas / Subtareas Clave |
| :--- | :--- | :--- | :--- | :--- |
| **P1.1-BE1** | **Diseño y CRUD de la Entidad `Vacante`** | Backend | 5 | 1. Implementar el modelo de datos `Vacante` según ERD (título, descripción, id\_manager, salario, fecha\_cierre). <br> 2. Crear Repositorio para la persistencia en DB. <br> 3. Desarrollar *endpoints* **POST** (`/vacantes`) para la creación y **PUT** (`/vacantes/{id}`) para la edición. |
| **P1.1-BE2** | **Endpoints de Lectura y Estado** | Backend | 3 | 1. Desarrollar *endpoint* **GET** (`/vacantes/{id}`) para obtener detalle de una vacante. <br> 2. Desarrollar *endpoint* **GET** (`/vacantes`) para listar todas las vacantes (activas/inactivas). <br> 3. Implementar lógica para cambiar el estado de la vacante (Borrador, Publicada, Cerrada). |
| **P1.1-FE1** | **Formulario de Creación/Edición de Vacante** | Frontend | 5 | 1. Crear la vista del formulario con campos clave (Título, Ubicación, Rango Salarial). <br> 2. Implementar un editor de texto enriquecido (Rich Text Editor) para el campo `descripcion`. <br> 3. Integrar un *dropdown* para asignar el `id_manager_a_cargo` (usando el listado de usuarios del Backend). |
| **P1.1-FE2** | **Vista de Listado de Vacantes (Dashboard)** | Frontend | 3 | 1. Crear la tabla/lista principal donde el Reclutador ve todas las vacantes. <br> 2. Implementar filtros básicos (Por Manager, por Estado, por Título). <br> 3. Integrar el botón "Crear Nueva Vacante". |
| **P1.1-FE3** | **Control de Idioma Básico (Multilingüe)** | Frontend | 2 | 1. Implementar un selector de idioma en el formulario. <br> 2. Enviar el idioma seleccionado junto con la descripción (Inicialmente solo es un marcador). |
| **P1.1-QA1** | **Pruebas Funcionales CRUD y Roles** | QA | 3 | 1. Verificar la correcta creación y persistencia de todos los campos en la DB. <br> 2. Probar que solo el Reclutador puede crear/editar y el Manager solo puede ver. <br> 3. Verificar que la descripción se guarda correctamente con formato (negritas, listas, etc.). |

-----

## 🎯 Resumen de Esfuerzo Estimado

| Disciplina | Puntos de Historia |
| :--- | :--- |
| **Backend** | 8 |
| **Frontend** | 10 |
| **QA** | 3 |
| **Total Estimado** | **21 Puntos de Historia** |

-----
