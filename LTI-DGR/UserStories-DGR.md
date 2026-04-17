# AI4Devs 2026/03 Seniors Módulo 5. Planificación y documentación efectivas con IA (Parte 2)

## Generando Historias de Usuario

##### Para el uso de esta práctica he usado un skill/command de claude que he llamado user-story.md (de uso personal)

👉 [User Story Generator](#user-story-generator-ai-agent-optimized)


#### US-01

Usando el comando [User Story Generator](#user-story-generator-ai-agent-optimized)


/user-story crea la historia de usuario de Crear y publicar una vacante basándote en @LTI-DGR/LTI-DGR.md  Las user stories las vas a guardar en un archivo llamado UserStories-DGR.md y será autoincrementales

#### US-02

Usando el comando [User Story Generator](#user-story-generator-ai-agent-optimized)

/user-story crea la historia de usuario de Gestionar una candidatura a través del pipeline basándote en @LTI-DGR/LTI-DGR.md  Las user stories las vas a guardar en un archivo llamado UserStories-DGR.md y será autoincrementales

#### US-03

Usando el comando [User Story Generator](#user-story-generator-ai-agent-optimized)

/user-story crea la historia de usuario de Evaluar y contratar a un candidato basándote en @LTI-DGR/LTI-DGR.md  Las user stories las vas a guardar en un archivo llamado UserStories-DGR.md y será autoincrementales

👉 Resultado: [Ver User Stories](#rultados-user-stories--lti-ats)

---

## Generando Backlog

### Backlog MoSCoW

#### Creando mi commando para gestionar backlog MoSCoW

como rol experto en Project manager / Product Manager quiero un skill/command para gestionar el backlog usando la tecnica moscow

👉 [MoSCoW Backlog Manager](#moscow-backlog-manager)

#### Creando mi backlog con moscow

/moscow-backlog prioriza las user stories de [UserStories](#user-stories--lti-ats) con un equipo de 2 devs fullstack, sprints de 2 semanas y velocidad de 20 SP

#### Comentario 

👉 Resultado: [Ver Backlog MoSCoW](#backlogs-resultados)

---

### Backlog RICE

#### Creando mi commando para gestionar backlog RICE

como rol experto en Project manager / Product Manager quiero un skill/command para gestionar el backlog usando la tecnica RICE

👉 [RICE Backlog Manager](#rice-backlog-manager)


#### Creando mi backlog con RICE

/rice-backlog prioriza las user stories de [UserStories](#user-stories--lti-ats) con 2 devs fullstack, 20 SP/sprint



#### Comentario 

👉 Resultado: [Ver Backlog RICE](#rice-backlog-manager)

---

## Generando ticket de trabajo

/ticket genera los tickets de trabajo de US-01 a partir de las [User Stories](#user-stories--lti-ats)

👉 [Work Ticket Generator](#work-ticket-generator)

## Resultado

👉 Resultado: [Ver Tickets US-01](#tickets-de-trabajo--us-01-crear-y-publicar-una-vacante)

---

## Extra

#### Creando mi comando especializado en estimar tickets

como rol experto en Project manager / Product Manager y especializado en estimarr tickets de trabajo quiero un skill/command nuevo especial para esta tarea, debe contemplar las siguientes metodologías :fibonacci, poker y tallas de camiseta ademas de unidades calculadas en horas

👉 [Work Ticket Estimator](#work-ticket-estimator)

#### Usando el comando de estimación

/estimate estima los tickets

👉 Resultado: [Ver Estimaciones](#estimación-de-tickets--us-01-crear-y-publicar-una-vacante)

-----------------------------------------------------------------------------------------------------

# Rultados User Stories — LTI ATS

---

# US-01: Crear y publicar una vacante

**Épica:** Gestión de Vacantes
**Prioridad:** Alta
**Estimación:** L
**Estado:** Draft
**Fecha:** 2026-04-18

---

## Historia

> Como **Recruiter**,
> quiero **crear una vacante, obtener aprobación del Hiring Manager y publicarla en los canales configurados**
> para **reducir el tiempo entre la detección de una necesidad de contratación y la recepción de candidatos**.

---

## Descripción

El recruiter accede al sistema y crea una nueva vacante introduciendo título, descripción, requisitos, tipo de empleo, salario y ubicación. Durante la redacción puede solicitar sugerencias de mejora a la IA. Una vez completada, solicita la aprobación del Hiring Manager asignado. Solo cuando la vacante tiene estado `approved` el recruiter puede publicarla en los canales seleccionados (web corporativa, LinkedIn, Infojobs, etc.). Todas las acciones quedan registradas en el log de auditoría.

---

## Non-Goals (Fuera de Alcance)

> Esta historia **no cubre** los siguientes casos. Un agente NO debe implementarlos.

- ❌ Gestión del proceso de candidaturas recibidas tras la publicación.
- ❌ Configuración de los canales de publicación externos (se asume que ya están configurados).
- ❌ Análisis de rendimiento de la publicación (métricas de visitas, clics, etc.).
- ❌ Duplicar o clonar vacantes existentes.
- ❌ Aprobación por múltiples Hiring Managers en paralelo.

---

## Criterios de Aceptación

### Escenario 1: Creación exitosa de una vacante en borrador

```gherkin
Dado que   el usuario tiene rol Recruiter y sesión activa
Cuando     completa el formulario de nueva vacante con título, descripción, requisitos,
           employment_type, salary_min, salary_max y location, y hace clic en "Guardar borrador"
Entonces   el sistema crea la vacante con status = "draft"
           y la vacante aparece en el listado de vacantes del recruiter
```

### Escenario 2: Asistencia de IA en la redacción de la descripción

```gherkin
Dado que   el recruiter tiene una vacante en estado "draft" con título introducido
Cuando     hace clic en "Mejorar con IA" dentro del campo descripción o requisitos
Entonces   el sistema llama al AI Service y muestra sugerencias de mejora de texto
           que el recruiter puede aceptar, editar o descartar
```

### Escenario 3: Solicitud de aprobación al Hiring Manager

```gherkin
Dado que   existe una vacante en estado "draft"
Cuando     el recruiter hace clic en "Solicitar aprobación" y selecciona un Hiring Manager
Entonces   el sistema cambia el estado a "pending_approval"
           y envía una notificación al Hiring Manager
```

### Escenario 4: Aprobación de la vacante por el Hiring Manager

```gherkin
Dado que   existe una vacante en estado "pending_approval" asignada al Hiring Manager
Cuando     el Hiring Manager revisa la vacante y hace clic en "Aprobar"
Entonces   el sistema cambia el estado a "approved"
           y notifica al recruiter que puede proceder a publicar
```

### Escenario 5: Rechazo de la vacante por el Hiring Manager

```gherkin
Dado que   existe una vacante en estado "pending_approval"
Cuando     el Hiring Manager hace clic en "Rechazar" e introduce un comentario
Entonces   el sistema cambia el estado a "draft"
           y notifica al recruiter con el motivo del rechazo
```

### Escenario 6: Publicación exitosa de la vacante en canales seleccionados

```gherkin
Dado que   la vacante tiene estado "approved"
Cuando     el recruiter selecciona uno o más canales y hace clic en "Publicar"
Entonces   el sistema cambia el estado de la vacante a "published"
           crea un registro JobPublication por cada canal con publication_status = "published"
           y registra la acción en el AuditLog
```

### Escenario 7: Intento de publicación sin aprobación previa

```gherkin
Dado que   la vacante tiene estado "draft" o "pending_approval"
Cuando     el recruiter intenta publicar la vacante
Entonces   el sistema muestra un mensaje de error indicando que la vacante debe estar aprobada
           y no ejecuta ninguna publicación
```

### Escenario 8: Fallo en la publicación en un canal externo

```gherkin
Dado que   la vacante tiene estado "approved" y el recruiter inicia la publicación
Cuando     la integración con un job board externo devuelve error
Entonces   el sistema registra el JobPublication con publication_status = "failed"
           muestra un aviso al recruiter indicando qué canal falló
           y publica correctamente en los canales que respondieron con éxito
```

### Escenario 9: Intento de creación por usuario sin permisos

```gherkin
Dado que   el usuario autenticado tiene rol "interviewer"
Cuando     intenta acceder al formulario de creación de vacante
Entonces   el sistema devuelve un error 403 y no muestra el formulario
```

---

## Reglas de Negocio

- 🔒 Solo usuarios con rol `recruiter` o `admin` pueden crear y editar vacantes.
- 🔒 Solo usuarios con rol `hiring_manager` o `admin` pueden aprobar vacantes.
- 🔒 Una vacante no puede publicarse si su estado no es `approved`.
- 🔒 Cada acción de cambio de estado (draft → pending_approval → approved → published) debe registrarse en `AuditLog` con `actor_user_id`, `entity_type = "JobOpening"` y la acción correspondiente.
- 🔒 El campo `salary_min` no puede ser mayor que `salary_max`.
- 🔒 El título de la vacante es obligatorio para guardar el borrador.
- 🔒 Una vacante `published` solo puede cerrarse (estado `closed`), no volver a `draft`.

---

## Notas Técnicas

- 💡 Entidad principal: `JobOpening` — ver modelo de datos en LTI-DGR.md §4.1.
- 💡 La publicación en canales se modela con la entidad `JobPublication` (un registro por canal).
- 💡 La llamada al AI Service debe ser asíncrona y no bloquear el guardado del formulario; usar el Event Bus / Queue para el trigger.
- 💡 Las notificaciones al Hiring Manager y al Recruiter deben pasar por el `Notification Service` vía cola de eventos.
- 💡 Los canales disponibles son el enum definido en `JobPublication.channel`: `careers_site`, `linkedin`, `indeed`, `infojobs`, `other`.
- 💡 La ruta debe estar protegida por el guard de roles correspondiente.

---

## Maqueta / Flujo de UI

```text
[Listado de Vacantes]
  → "Nueva Vacante" (botón)
  → [Formulario de Vacante]
       Campos: título, descripción (+ botón "Mejorar con IA"), requisitos,
               employment_type, location, salary_min, salary_max
       Acciones: "Guardar borrador" | "Solicitar aprobación"
  → (si draft guardado) [Detalle de Vacante — estado: draft]
  → (al solicitar aprobación) [Detalle de Vacante — estado: pending_approval]
       Hiring Manager recibe notificación → [Vista aprobación HM]
       Acciones HM: "Aprobar" | "Rechazar (con comentario)"
  → (si approved) [Detalle de Vacante — estado: approved]
       Recruiter ve botón "Publicar"
  → [Modal selección de canales]
       Selección múltiple de canales disponibles → "Confirmar publicación"
  → [Detalle de Vacante — estado: published]
       Toast: "Vacante publicada en X canales" / aviso de canales con error
```

---

## Tareas de Implementación

- [ ] **T1** — Crear endpoint `POST /api/job-openings` para crear vacante en estado `draft`
  - [ ] T1.1 — Validar campos obligatorios (título) y regla salary_min ≤ salary_max
  - [ ] T1.2 — Registrar acción en `AuditLog`
- [ ] **T2** — Crear endpoint `PATCH /api/job-openings/:id/status` para transiciones de estado
  - [ ] T2.1 — Validar transiciones permitidas según rol del usuario
  - [ ] T2.2 — Registrar cada transición en `AuditLog`
- [ ] **T3** — [Depende de T2] Implementar flujo de solicitud de aprobación
  - [ ] T3.1 — Publicar evento en cola para que `Notification Service` notifique al Hiring Manager
- [ ] **T4** — [Depende de T2] Implementar endpoint de aprobación/rechazo para Hiring Manager
  - [ ] T4.1 — Publicar evento de notificación al Recruiter
- [ ] **T5** — [Depende de T2] Crear endpoint `POST /api/job-openings/:id/publish` para publicación multicanal
  - [ ] T5.1 — Crear registros `JobPublication` por cada canal seleccionado
  - [ ] T5.2 — Integrar con adapters de job boards externos (manejo de éxito/fallo por canal)
  - [ ] T5.3 — Registrar resultado en `AuditLog`
- [ ] **T6** — Crear endpoint `POST /api/job-openings/:id/ai-suggest` para asistencia IA en descripción
  - [ ] T6.1 — Publicar evento al AI Service vía cola; devolver sugerencia al frontend
- [ ] **T7** — Implementar pantallas de frontend: formulario de creación, detalle de vacante, modal de publicación
- [ ] **T8** — Proteger rutas con guard de roles (recruiter/admin para crear; hiring_manager/admin para aprobar)
- [ ] **T9** — Verificar que todos los Criterios de Aceptación se cumplen (tests de integración o e2e)

---

## Definición de Hecho (Definition of Done)

- [ ] Todos los criterios de aceptación verificados
- [ ] Sin texto hardcodeado — todo usa claves i18n
- [ ] Sin llamadas directas a axios — todo pasa por el service
- [ ] El agente no modificó archivos fuera del alcance de esta historia
- [ ] Las rutas están protegidas por el router guard correspondiente
- [ ] Todas las transiciones de estado quedan registradas en `AuditLog`
- [ ] No se introducen dependencias nuevas sin aprobación

---

# US-02: Gestionar una candidatura a través del pipeline

**Épica:** Pipeline de Candidaturas
**Prioridad:** Alta
**Estimación:** L
**Estado:** Draft
**Fecha:** 2026-04-18

---

## Historia

> Como **Recruiter**,
> quiero **recibir candidaturas, revisarlas con el apoyo de la IA y avanzarlas o descartarlas a través de las etapas del pipeline**
> para **centralizar el seguimiento de todos los candidatos y reducir el tiempo de respuesta en cada fase del proceso**.

---

## Descripción

Cuando un candidato aplica a una vacante publicada, el sistema registra automáticamente su candidatura y adjunta el CV. El servicio de IA analiza el CV y genera un score y resumen inicial. El recruiter accede al listado de candidaturas de la vacante, revisa el detalle de cada una y decide moverla a la siguiente etapa del pipeline o descartarla con un motivo. Cada cambio de etapa queda registrado en el historial y, cuando corresponde, el sistema envía notificaciones automáticas al candidato u otros actores del proceso.

---

## Non-Goals (Fuera de Alcance)

> Esta historia **no cubre** los siguientes casos. Un agente NO debe implementarlos.

- ❌ Planificación ni gestión de entrevistas (cubierto en US-03).
- ❌ Registro de feedback estructurado de entrevistadores (cubierto en US-03).
- ❌ Decisión final de contratación o rechazo definitivo (cubierto en US-03).
- ❌ Configuración de las etapas del pipeline (se asume que la vacante ya las tiene definidas).
- ❌ Candidaturas duplicadas: deduplicación de candidatos en múltiples vacantes.

---

## Criterios de Aceptación

### Escenario 1: Registro exitoso de una nueva candidatura

```gherkin
Dado que   existe una vacante con estado "published" y un candidato accede al formulario de aplicación
Cuando     el candidato completa sus datos (nombre, email, teléfono) y adjunta su CV, y envía la candidatura
Entonces   el sistema crea un registro Application con status = "active" vinculado a la vacante
           asigna current_stage_id a la primera etapa del pipeline de esa vacante
           y registra la fuente de origen (source)
```

### Escenario 2: Análisis automático del CV por la IA

```gherkin
Dado que   se acaba de crear una candidatura con CV adjunto
Cuando     el sistema publica el evento de nueva candidatura en la cola
Entonces   el AI Service procesa el CV y actualiza la candidatura con ai_score y ai_summary
           sin bloquear la confirmación de recepción al candidato
```

### Escenario 3: Revisión de candidatura por el recruiter

```gherkin
Dado que   existe una candidatura con status = "active" asignada a una etapa del pipeline
Cuando     el recruiter abre el detalle de la candidatura
Entonces   el sistema muestra datos del candidato, CV adjunto, ai_score, ai_summary,
           historial de etapas y notas internas previas
```

### Escenario 4: Avance de candidato a la siguiente etapa

```gherkin
Dado que   el recruiter está en el detalle de una candidatura en estado "active"
Cuando     selecciona la siguiente etapa del pipeline y confirma el movimiento
Entonces   el sistema actualiza current_stage_id con la nueva etapa
           registra el cambio en el historial de la candidatura
           y publica un evento para que el Notification Service notifique si la regla lo indica
```

### Escenario 5: Descarte de una candidatura con motivo

```gherkin
Dado que   el recruiter está en el detalle de una candidatura en estado "active"
Cuando     hace clic en "Descartar", selecciona un motivo y confirma
Entonces   el sistema actualiza el status de la candidatura a "rejected"
           registra el motivo en el historial
           y publica un evento de notificación al candidato
```

### Escenario 6: Descarte sin seleccionar motivo cuando es obligatorio

```gherkin
Dado que   la configuración de la vacante requiere motivo de descarte
Cuando     el recruiter intenta descartar sin seleccionar un motivo
Entonces   el sistema muestra un mensaje de error indicando que el motivo es obligatorio
           y no actualiza el estado de la candidatura
```

### Escenario 7: Candidato se retira del proceso

```gherkin
Dado que   existe una candidatura con status = "active"
Cuando     el sistema recibe la solicitud de retirada (por el candidato o el recruiter)
Entonces   el sistema actualiza el status a "withdrawn"
           y registra la acción en el historial
```

### Escenario 8: Intento de mover candidatura ya descartada

```gherkin
Dado que   existe una candidatura con status = "rejected" o "withdrawn"
Cuando     el recruiter intenta cambiar la etapa
Entonces   el sistema devuelve un error indicando que la candidatura no está activa
           y no realiza el movimiento
```

### Escenario 9: Acceso al pipeline sin permisos suficientes

```gherkin
Dado que   el usuario autenticado tiene rol "interviewer"
Cuando     intenta mover o descartar una candidatura
Entonces   el sistema devuelve un error 403 y no realiza ninguna modificación
```

---

## Reglas de Negocio

- 🔒 Solo usuarios con rol `recruiter` o `admin` pueden mover o descartar candidaturas.
- 🔒 Cada candidatura pertenece a exactamente una vacante y no puede reasignarse.
- 🔒 Todo cambio de etapa debe quedar registrado en el historial con timestamp y usuario que lo realiza.
- 🔒 El descarte puede requerir motivo dependiendo de la configuración de la vacante.
- 🔒 Solo candidaturas con status = "active" pueden moverse entre etapas o descartarse.
- 🔒 El ai_score y ai_summary son de solo lectura para el recruiter; solo el AI Service puede escribirlos.
- 🔒 No pueden existir dos candidaturas activas del mismo candidato para la misma vacante.

---

## Notas Técnicas

- 💡 Entidades principales: `Application`, `Candidate`, `PipelineStage` — ver modelo de datos en LTI-DGR.md §4.1.
- 💡 El historial de etapas no está como entidad explícita en el modelo inicial; puede implementarse como registros en `AuditLog` o como una tabla `ApplicationStageHistory` separada.
- 💡 El análisis de IA debe dispararse vía evento en la cola (Event Bus) al crear la candidatura — no llamada síncrona.
- 💡 Las notificaciones automáticas se delegan al `Notification Service` vía cola; el módulo de pipeline solo publica el evento.
- 💡 El campo `source` (website, referral, linkedin, infojobs, other) debe capturarse en el momento de la aplicación.
- 💡 El componente de pipeline puede visualizarse como kanban por etapas o como tabla filtrable por etapa.

---

## Maqueta / Flujo de UI

```text
[Detalle de Vacante — pestaña Candidaturas]
  → Lista de candidaturas (con ai_score, nombre, etapa actual, estado)
  → Filtros por etapa / estado
  → Click en candidatura
  → [Detalle de Candidatura]
       Datos personales | CV adjunto | ai_score + ai_summary
       Historial de etapas | Notas internas
       Acciones: "Mover a etapa →" | "Descartar (con motivo)"
  → (si mover) Toast: "Candidato movido a [etapa]"
  → (si descartar) Modal: selección de motivo → "Confirmar descarte"
       Toast: "Candidatura descartada"
```

---

## Tareas de Implementación

- [ ] **T1** — Crear endpoint `POST /api/applications` para registrar una nueva candidatura
  - [ ] T1.1 — Validar que la vacante está en estado "published"
  - [ ] T1.2 — Asignar current_stage_id a la primera etapa del pipeline
  - [ ] T1.3 — Publicar evento `application.created` en la cola
- [ ] **T2** — [Depende de T1] Implementar consumidor del evento `application.created` en el AI Service
  - [ ] T2.1 — Analizar CV y actualizar ai_score y ai_summary vía `PATCH /api/applications/:id/ai-result`
- [ ] **T3** — Crear endpoint `GET /api/applications/:id` con datos completos de candidatura (candidato, CV, IA, historial)
- [ ] **T4** — Crear endpoint `PATCH /api/applications/:id/stage` para mover candidatura entre etapas
  - [ ] T4.1 — Validar que status = "active" y que la etapa destino pertenece a la misma vacante
  - [ ] T4.2 — Registrar cambio en historial (AuditLog o ApplicationStageHistory)
  - [ ] T4.3 — Publicar evento `application.stage_changed` en la cola
- [ ] **T5** — Crear endpoint `PATCH /api/applications/:id/reject` para descartar candidatura
  - [ ] T5.1 — Validar motivo si la configuración lo requiere
  - [ ] T5.2 — Actualizar status a "rejected" y registrar en historial
  - [ ] T5.3 — Publicar evento `application.rejected` en la cola
- [ ] **T6** — Crear endpoint `PATCH /api/applications/:id/withdraw` para retirada de candidatura
- [ ] **T7** — Crear endpoint `GET /api/job-openings/:id/applications` con listado paginado y filtros por etapa/estado
- [ ] **T8** — Implementar pantallas de frontend: listado kanban/tabla, detalle de candidatura, modal de descarte
- [ ] **T9** — Proteger rutas con guard de roles (solo recruiter/admin pueden modificar)
- [ ] **T10** — Verificar que todos los Criterios de Aceptación se cumplen (tests de integración o e2e)

---

## Definición de Hecho (Definition of Done)

- [ ] Todos los criterios de aceptación verificados
- [ ] Sin texto hardcodeado — todo usa claves i18n
- [ ] Sin llamadas directas a axios — todo pasa por el service
- [ ] El agente no modificó archivos fuera del alcance de esta historia
- [ ] Las rutas están protegidas por el router guard correspondiente
- [ ] Todo cambio de etapa y descarte queda registrado en historial/AuditLog
- [ ] No se introducen dependencias nuevas sin aprobación

---

# US-03: Evaluar, entrevistar y contratar a un candidato

**Épica:** Evaluación y Decisión de Contratación
**Prioridad:** Alta
**Estimación:** XL
**Estado:** Draft
**Fecha:** 2026-04-18

---

## Historia

> Como **Recruiter**,
> quiero **coordinar entrevistas, centralizar el feedback estructurado de los entrevistadores y registrar la decisión final del Hiring Manager**
> para **garantizar una evaluación colaborativa, trazable y consistente que desemboque en una contratación o rechazo fundado**.

---

## Descripción

El recruiter planifica una entrevista para una candidatura activa, seleccionando entrevistadores, tipo, fecha/hora y duración. El sistema sincroniza la agenda y notifica a todos los participantes. Cada entrevistador completa un formulario de feedback estructurado (puntos fuertes, riesgos, puntuación y recomendación). Una vez recibido el feedback mínimo requerido, el Hiring Manager revisa el consolidado y toma la decisión final. El recruiter ejecuta la decisión marcando al candidato como contratado o rechazado, y el sistema notifica al candidato y registra la acción en auditoría.

---

## Non-Goals (Fuera de Alcance)

> Esta historia **no cubre** los siguientes casos. Un agente NO debe implementarlos.

- ❌ Integración con sistemas HRIS u onboarding tras la contratación.
- ❌ Generación automática de oferta económica o contrato.
- ❌ Gestión de disponibilidad del candidato mediante integración de calendario externo (se asume coordinación manual o notificación por email).
- ❌ Videoconferencia integrada (la entrevista de tipo "video" solo registra el enlace externo).
- ❌ Evaluación por competencias o scorecard personalizable (v1 usa campos fijos de Feedback).

---

## Criterios de Aceptación

### Escenario 1: Planificación exitosa de una entrevista

```gherkin
Dado que   existe una candidatura con status = "active" asignada a una etapa del pipeline
Y          el recruiter tiene rol recruiter o admin
Cuando     completa el formulario de nueva entrevista (tipo, fecha/hora, duración, entrevistadores)
           y hace clic en "Confirmar entrevista"
Entonces   el sistema crea un registro Interview con status = "scheduled"
           vinculado a la candidatura y etapa
           y publica un evento para que el Notification Service notifique a entrevistadores y candidato
```

### Escenario 2: Cancelación de una entrevista programada

```gherkin
Dado que   existe una entrevista con status = "scheduled"
Cuando     el recruiter hace clic en "Cancelar entrevista" e introduce el motivo
Entonces   el sistema actualiza el Interview.status a "cancelled"
           registra el motivo en AuditLog
           y publica un evento de notificación a los participantes
```

### Escenario 3: Registro de feedback por un entrevistador

```gherkin
Dado que   existe una entrevista con status = "scheduled" o "completed"
Y          el usuario autenticado tiene rol interviewer o superior y está asignado a esa entrevista
Cuando     completa el formulario de feedback (score, strengths, concerns, recommendation)
           y hace clic en "Enviar feedback"
Entonces   el sistema crea un registro Feedback vinculado a la entrevista
           con submitted_at = timestamp actual
           y actualiza el Interview.status a "completed" si no lo estaba
```

### Escenario 4: Intento de enviar feedback sin campos obligatorios

```gherkin
Dado que   el entrevistador está en el formulario de feedback
Cuando     intenta enviar sin completar score o recommendation
Entonces   el sistema muestra errores de validación por campo
           y no crea el registro Feedback
```

### Escenario 5: Revisión consolidada de feedback por el Hiring Manager

```gherkin
Dado que   la candidatura tiene al menos el número mínimo de feedbacks requeridos completados
Y          el usuario tiene rol hiring_manager o admin
Cuando     accede al panel de evaluación de la candidatura
Entonces   el sistema muestra el resumen de todos los feedbacks (score promedio, recomendaciones,
           strengths y concerns por entrevistador)
```

### Escenario 6: Intento de contratación sin feedback mínimo

```gherkin
Dado que   la candidatura no alcanza el número mínimo de feedbacks requeridos
Cuando     el recruiter o hiring_manager intenta marcar al candidato como contratado
Entonces   el sistema devuelve un error indicando que falta feedback mínimo
           y no cambia el status de la candidatura
```

### Escenario 7: Decisión de contratación exitosa

```gherkin
Dado que   la candidatura tiene el feedback mínimo cubierto
Y          el Hiring Manager ha revisado el consolidado
Cuando     el recruiter hace clic en "Contratar candidato" y confirma
Entonces   el sistema actualiza Application.status a "hired"
           registra la acción en AuditLog con actor_user_id y timestamp
           y publica un evento de notificación al candidato
```

### Escenario 8: Decisión de rechazo final

```gherkin
Dado que   la candidatura tiene el feedback mínimo cubierto
Cuando     el recruiter hace clic en "Rechazar candidato", introduce el motivo y confirma
Entonces   el sistema actualiza Application.status a "rejected"
           registra la acción y motivo en AuditLog
           y publica un evento de notificación al candidato
```

### Escenario 9: Acceso no autorizado al formulario de feedback

```gherkin
Dado que   el usuario autenticado tiene rol recruiter pero NO está asignado como entrevistador
Cuando     intenta acceder al formulario de feedback de una entrevista
Entonces   el sistema devuelve un error 403 y no muestra el formulario
```

### Escenario 10: Marcado automático de entrevista como completada

```gherkin
Dado que   una entrevista tiene status = "scheduled" y su scheduled_at ha pasado
Y          al menos un Feedback ha sido registrado para esa entrevista
Cuando     el sistema procesa el evento post-fecha de entrevista
Entonces   el Interview.status se actualiza automáticamente a "completed"
```

---

## Reglas de Negocio

- 🔒 Solo usuarios con rol `recruiter` o `admin` pueden planificar y cancelar entrevistas.
- 🔒 Solo el entrevistador asignado a una entrevista puede enviar su feedback (o `admin`).
- 🔒 No se puede contratar ni rechazar definitivamente una candidatura si no tiene el número mínimo de feedbacks completados (umbral configurable; valor por defecto: 1).
- 🔒 La decisión final (`hired` / `rejected` definitivo) debe quedar registrada en `AuditLog` con `actor_user_id`, `entity_type = "Application"` y la acción.
- 🔒 Una entrevista debe quedar siempre vinculada a la candidatura (`application_id`) y a la etapa actual (`stage_id`) en el momento de su creación.
- 🔒 Un Feedback no puede modificarse una vez enviado (`submitted_at` no nulo).
- 🔒 Una candidatura con status `hired` o `rejected` no puede recibir nuevas entrevistas ni feedbacks.

---

## Notas Técnicas

- 💡 Entidades principales: `Interview`, `Feedback`, `Application` — ver modelo de datos en LTI-DGR.md §4.1.
- 💡 La notificación de entrevista (a entrevistadores y candidato) debe dispararse vía evento en la cola (`interview.scheduled`) y ser consumida por el `Notification Service`.
- 💡 El campo `interview_type` en `Interview` acepta: `phone`, `video`, `onsite`. Para video, el enlace externo puede guardarse en un campo `meeting_url` (extensión del modelo si no existe).
- 💡 El umbral de feedback mínimo puede almacenarse en `JobOpening` o en `PipelineStage`; en v1 puede ser una constante de configuración.
- 💡 El resumen consolidado de feedbacks para el HM puede calcularse on-the-fly desde los registros `Feedback` de la candidatura (score promedio, conteo de yes/no/maybe).
- 💡 La sincronización con el Calendar Provider (`CAL` en el diagrama de alto nivel) debe ser asíncrona y tolerante a fallos: si falla, la entrevista queda igualmente creada en el sistema.

---

## Maqueta / Flujo de UI

```text
[Detalle de Candidatura — pestaña Entrevistas]
  → "Planificar entrevista" (botón)
  → [Modal/Formulario de entrevista]
       Campos: tipo (phone/video/onsite), fecha/hora, duración, entrevistadores (multiselect)
       Acción: "Confirmar entrevista"
  → [Lista de entrevistas de la candidatura]
       Estado: scheduled / completed / cancelled
       Acción por entrevista: "Cancelar"

[Entrevistador recibe notificación]
  → Accede al detalle de entrevista → "Registrar feedback"
  → [Formulario de Feedback]
       Campos: score (1-5), strengths (texto), concerns (texto), recommendation (yes/no/maybe)
       Acción: "Enviar feedback"

[Hiring Manager — pestaña Evaluación de candidatura]
  → Panel consolidado: score promedio, feedbacks individuales, recomendaciones
  → Recruiting hace clic en "Contratar" o "Rechazar"
  → [Modal de confirmación con motivo (si rechazo)]
  → Toast: "Candidato contratado" / "Candidato rechazado"
  → Candidato recibe notificación
```

---

## Tareas de Implementación

- [ ] **T1** — Crear endpoint `POST /api/interviews` para planificar una entrevista
  - [ ] T1.1 — Validar que la candidatura tiene status = "active"
  - [ ] T1.2 — Asignar stage_id con la etapa actual de la candidatura
  - [ ] T1.3 — Publicar evento `interview.scheduled` en la cola
- [ ] **T2** — Crear endpoint `PATCH /api/interviews/:id/cancel` para cancelar entrevista
  - [ ] T2.1 — Registrar motivo en AuditLog y publicar evento de notificación
- [ ] **T3** — Crear endpoint `POST /api/interviews/:id/feedback` para registrar feedback
  - [ ] T3.1 — Validar que el autor está asignado a la entrevista
  - [ ] T3.2 — Validar campos obligatorios (score, recommendation)
  - [ ] T3.3 — Actualizar Interview.status a "completed" si no lo estaba
- [ ] **T4** — Crear endpoint `GET /api/applications/:id/evaluation` para el panel consolidado de feedbacks
  - [ ] T4.1 — Calcular score promedio y conteo de recomendaciones
- [ ] **T5** — [Depende de T3, T4] Crear endpoint `POST /api/applications/:id/hire` para contratación
  - [ ] T5.1 — Validar umbral mínimo de feedbacks completados
  - [ ] T5.2 — Actualizar Application.status a "hired" y registrar en AuditLog
  - [ ] T5.3 — Publicar evento `application.hired` en la cola
- [ ] **T6** — [Depende de T3, T4] Crear endpoint `POST /api/applications/:id/reject-final` para rechazo definitivo
  - [ ] T6.1 — Validar umbral mínimo de feedbacks completados
  - [ ] T6.2 — Actualizar Application.status a "rejected" y registrar en AuditLog
  - [ ] T6.3 — Publicar evento `application.rejected_final` en la cola
- [ ] **T7** — Implementar pantallas de frontend: lista de entrevistas, formulario de entrevista, formulario de feedback, panel de evaluación consolidado
- [ ] **T8** — Proteger rutas: planificar/cancelar (recruiter/admin); feedback (interviewer asignado/admin); contratar/rechazar (recruiter/admin con HM approval)
- [ ] **T9** — Añadir claves i18n en `es-ES` y `en-US`
- [ ] **T10** — Verificar que todos los Criterios de Aceptación se cumplen (tests de integración o e2e)

---

## Definición de Hecho (Definition of Done)

- [ ] Todos los criterios de aceptación verificados
- [ ] Sin texto hardcodeado — todo usa claves i18n
- [ ] Sin llamadas directas a axios — todo pasa por el service
- [ ] El agente no modificó archivos fuera del alcance de esta historia
- [ ] Las rutas están protegidas por el router guard correspondiente
- [ ] La decisión final (hired/rejected) queda registrada en AuditLog con actor y timestamp
- [ ] No se introducen dependencias nuevas sin aprobación


---

# Backlogs Resultados

# Priorización MoSCoW — LTI ATS · Release 1 (MVP)

**Fecha:** 2026-04-17
**Objetivo de la release:** Lanzar el núcleo operativo del ATS: crear vacantes, gestionar candidaturas en pipeline y cerrar procesos de contratación — sin el cual el producto no tiene valor de mercado.
**Equipo:** 2 devs fullstack
**Velocidad:** 20 SP / sprint · sprints de 2 semanas
**Capacidad total (3 sprints):** 60 SP
**Presupuesto Must Have (65%):** ~39 SP · Buffer disponible: ~21 SP

---

## Análisis de estimaciones

Las 3 user stories están marcadas como **L** pero contienen funcionalidades de densidad diferente. Desglose en capas para aplicar MoSCoW con precisión:

| Capa | Contenido | SP estimados |
|------|-----------|-------------|
| **US-01 CORE** | Endpoints estado vacante, aprobación, publicación síncrona + UI básica | 13 SP |
| **US-01 AI + ASYNC** | Sugerencias IA en redacción + worker publicación asíncrona en job boards | 7 SP |
| **US-02 CORE** | Endpoints candidatura, avance de etapa, descarte, historial + UI pipeline y ficha | 13 SP |
| **US-02 AI** | Worker análisis CV, score y resumen IA | 5 SP |
| **US-03 CORE** | Endpoints entrevista, feedback estructurado, decisión hire/reject + UI evaluación | 13 SP |
| **US-03 UI COMPLETA** | Vista consolidada feedback, resumen agregado, integración calendario | 5 SP |
| **i18n (es + en)** | Claves i18n para las 3 stories | 4 SP |
| **INFRA base** | Auth/roles, esquema DB inicial, CI/CD básico *(prerrequisito implícito)* | 8 SP |

**Total bruto:** 68 SP · **Capacidad:** 60 SP → necesario ajustar scope

---

## MUST HAVE — Obligatorio para la release

> Sin estos ítems el producto no puede operar como ATS.

| ID | Historia / Tarea | SP | Razón | Dependencias |
|----|-----------------|-----|-------|--------------|
| INFRA | Auth/roles + esquema DB + CI/CD | 8 SP | Prerrequisito bloqueante de todo lo demás | — |
| US-01-CORE | Crear vacante, flujo aprobación, publicación + UI básica | 13 SP | Sin vacantes publicadas no hay candidaturas ni pipeline | INFRA |
| US-02-CORE | Recibir candidaturas, pipeline, avance etapa, descarte + UI | 13 SP | Núcleo operativo del ATS — flujo principal del recruiter | US-01-CORE |
| US-03-CORE | Planificar entrevistas, feedback, decisión hire/reject + UI | 13 SP | Sin cierre del proceso no hay contratación — el producto no cierra el loop | US-02-CORE |

**Esfuerzo total Must Have:** 47 SP
**% de capacidad utilizado:** 78% ⚠️

> **Nota:** Los 47 SP superan el umbral recomendado del 65-70% (39 SP). Esto se justifica porque las 3 stories son el núcleo indivisible del MVP — sin ninguna de ellas el producto no es vendible. El riesgo se mitiga excluyendo las capas AI y async de Must Have y reservando los 13 SP restantes como buffer + Should Have.

---

## SHOULD HAVE — Importante, no bloqueante en el día 1

| ID | Historia / Tarea | SP | Razón | Dependencias |
|----|-----------------|-----|-------|--------------|
| US-02-AI | Worker análisis CV: score IA + resumen automático | 5 SP | Valor diferencial clave, pero el pipeline funciona sin él en v1 | US-02-CORE |
| US-01-AI | Endpoint sugerencias IA para redacción de vacantes | 4 SP | Mejora experiencia recruiter, no bloquea el flujo de publicación | US-01-CORE |
| US-03-UI+ | Vista consolidada de feedbacks + resumen agregado de scores | 4 SP | El HM puede leer feedbacks individuales en v1; la consolidación es mejora | US-03-CORE |

**Esfuerzo total Should Have:** 13 SP

---

## COULD HAVE — Deseable si sobra capacidad

| ID | Historia / Tarea | SP | Razón | Dependencias |
|----|-----------------|-----|-------|--------------|
| i18n | Claves i18n es-ES + en-US para las 3 stories | 4 SP | Necesario para mercado internacional, pero no para MVP nacional | Must Have |
| US-01-ASYNC | Worker publicación asíncrona en job boards externos | 3 SP | La publicación síncrona (manual) es suficiente para el MVP | US-01-CORE |

**Esfuerzo total Could Have:** 7 SP

---

## WON'T HAVE (this time) — Fuera de Release 1

| ID | Historia / Tarea | Motivo de exclusión | Recomendación futura |
|----|-----------------|---------------------|----------------------|
| CAL-INT | Integración real con Google Calendar / Outlook | Dependencia externa, complejidad de OAuth, fuera del MVP | Release 2 — Sprint 7+ |
| HRIS | Integración con sistemas HRIS para onboarding post-contratación | Fuera del scope declarado del ATS | Release 3 |
| REPORT | Reporting / analítica del proceso (time-to-hire, funnel) | Alta complejidad, bajo impacto en MVP | Release 2 tras acumulación de datos reales |
| SCORECARD | Scorecards personalizables por vacante | Formulario fijo es suficiente en v1 | Release 2 — cuando haya feedback de usuarios |
| TEMPLATES | Gestión de plantillas de vacantes | No bloqueante — el recruiter puede copiar manualmente | Release 2 |

---

## Plan de ejecución escalonado

### Sprint 1 — Fundamentos + Vacantes (semanas 1-2)

- [ ] **INFRA** — Auth/roles + esquema DB + proyecto base — *es base para todo* — **8 SP**
- [ ] **US-01-BE** — Endpoints estado vacante, aprobación HM, publicación síncrona — **5 SP**
- [ ] **US-01-BE** — Auditoría + notificaciones + endpoint AI-suggest (stub) — **3 SP**
- [ ] **US-01-UI** — Formulario creación/edición de vacante — **4 SP**

**Carga estimada:** 20 SP
**Entregable:** Vacantes funcionales end-to-end (crear → aprobar → publicar)

---

### Sprint 2 — Candidaturas y Pipeline (semanas 3-4)

- [ ] **US-02-BE** — Registro candidatura, dedup, primera etapa, evento `application.created` — **5 SP**
- [ ] **US-02-BE** — move-stage, reject, historial, AuditLog — **5 SP**
- [ ] **US-02-UI** — Vista pipeline kanban + ficha candidatura — **6 SP**
- [ ] **US-01-UI** — Flujo aprobación + publicación — **4 SP**

**Carga estimada:** 20 SP
**Entregable:** Pipeline operativo + candidaturas gestionables

---

### Sprint 3 — Entrevistas, Evaluación y Contratación (semanas 5-6)

- [ ] **US-03-BE** — Interviews CRUD, participantes, estados scheduled/completed/cancelled — **5 SP**
- [ ] **US-03-BE** — Feedback estructurado, validaciones, hire/reject con audit trail — **5 SP**
- [ ] **US-03-UI** — Modal planificación entrevista + formulario feedback interviewers — **4 SP**
- [ ] **US-03-UI** — Sección evaluaciones + decisión final — **3 SP**
- [ ] **BUFFER** — Imprevistos / deuda técnica Sprint 1-2 — **3 SP**

**Carga estimada:** 20 SP
**Entregable:** Ciclo de contratación completo — MVP listo para producción

---

### Sprints opcionales post-MVP

| Sprint | Contenido | SP |
|--------|-----------|-----|
| Sprint 4 | US-02-AI (scoring IA) + US-01-AI (sugerencias IA) + i18n | 13 SP |
| Sprint 5 | US-03-UI+ consolidación + worker async job boards + integración calendario | 12 SP |

---

## Riesgos y recomendaciones

- ⚠️ **INFRA es el cuello de botella del Sprint 1**: si el esquema de BD o el sistema de roles se retrasa, los sprints 2 y 3 se comprimen. Priorizar que esté listo en los primeros 3 días del Sprint 1.
- ⚠️ **US-01 → US-02 → US-03 es una cadena dura**: cualquier retraso en US-01 arrastra todo. No hay margen para cambiar el orden.
- ⚠️ **2 devs fullstack = sin especialización**: el trabajo de UI y backend de cada sprint debe coordinarse — recomendado que un dev continúe el backend del sprint actual mientras el otro finaliza la UI del sprint anterior.
- ⚠️ **47 SP de Must Have sobre 60 SP = 78%**: el buffer real es solo 13 SP. Si surge un impedimento técnico imprevisto, el Sprint 3 puede necesitar extenderse una semana.
- 💡 **Spike técnico en día 1 del Sprint 1**: validar la integración del AI Assistant Service antes de comprometerse — si hay fricción con el proveedor IA, afecta Should Have y es mejor saberlo al inicio.
- 💡 **Worker async de job boards**: puede simularse en v1 con una llamada síncrona + flag `mock`, desbloqueando la UI sin implementar la integración real hasta Sprint 4.
- 💡 **i18n**: si el mercado objetivo es solo España en Release 1, eliminar del backlog hasta Release 2 libera 4 SP adicionales de buffer.

---

## Resumen ejecutivo

Las 3 user stories son el núcleo indivisible del MVP: sin ninguna de ellas el producto no tiene propuesta de valor completa. Con 2 devs fullstack a 20 SP/sprint, **3 sprints (6 semanas) son suficientes para entregar el ciclo completo** si se descarta el scope de IA y publicación asíncrona de esta release. Los 13 SP de Should Have (IA scoring, IA redacción, vista consolidada de feedback) entran en Sprint 4.

El riesgo principal es la cadena de dependencias US-01→US-02→US-03: la INFRA debe estar sólida antes de terminar la primera semana.

**Decisiones a tomar antes de arrancar:**
1. ¿Release 1 solo para mercado español? → Si sí, eliminar i18n del backlog (4 SP de buffer extra).
2. ¿Se acepta publicación síncrona en job boards como solución temporal? → Si sí, US-01-ASYNC queda fuera de Release 1.
3. ¿Hay riesgo de disponibilidad del equipo en las 6 semanas? → Si hay vacaciones o festivos, añadir un Sprint 4 de colchón.


# RICE Backlog Manager

Actúa como un **Senior Project Manager / Product Manager** con experiencia en priorización cuantitativa, gestión de capacidad de equipos y planificación de entregas incrementales.

Tu misión es analizar un backlog (user stories, tareas, épicas o requisitos) y producir una priorización RICE completa, objetiva y accionable, teniendo en cuenta la **carga del equipo**, los **criterios de negocio** y el **orden de ejecución escalonado** por dependencias y score.

---

## Qué es RICE

RICE es un framework de priorización cuantitativa. Cada ítem recibe una puntuación calculada así:

```
RICE Score = (Reach × Impact × Confidence) / Effort
```

| Factor | Definición | Escala orientativa |
|--------|------------|-------------------|
| **Reach** | Cuántos usuarios/clientes se benefician en un periodo dado (ej. por sprint o por mes) | Número estimado de usuarios afectados |
| **Impact** | Cuánto mejora la métrica objetivo para esos usuarios | 3 = masivo · 2 = alto · 1 = medio · 0.5 = bajo · 0.25 = mínimo |
| **Confidence** | Grado de certeza sobre las estimaciones anteriores | 100% = alta · 80% = media · 50% = baja · 30% = muy baja |
| **Effort** | Trabajo total del equipo en personas-mes o story points | SP o personas-semana (usar unidad consistente) |

> Cuanto **mayor** el score RICE, mayor la prioridad.

---

## Proceso de Recopilación

Si el usuario no ha proporcionado toda la información, pregunta en un solo bloque:

**Bloque A — Backlog**
1. ¿Cuáles son los ítems a priorizar? (con ID si los tienen)
2. ¿Hay estimaciones de esfuerzo? (SP, días/persona, personas-semana)
3. ¿Existen dependencias conocidas entre ítems?

**Bloque B — Métricas y usuarios**
4. ¿Cuál es la métrica principal que se quiere mover? (time-to-hire, conversión, retención, NPS, ingresos…)
5. ¿Cuántos usuarios activos tiene el producto, o cuántos se esperan en la release?
6. ¿Hay segmentos de usuarios con diferente peso? (ej. admins vs. usuarios finales)

**Bloque C — Equipo y capacidad**
7. ¿Cuántos desarrolladores hay y cuál es su perfil?
8. ¿Cuál es la velocidad del equipo por sprint y duración del sprint?
9. ¿Hay restricciones de disponibilidad?

**Bloque D — Criterios de negocio**
10. ¿Hay fechas límite, hitos o compromisos externos?
11. ¿Qué nivel de incertidumbre tienen las estimaciones de impacto?

Si el usuario referencia un archivo existente (user stories, PRD, backlog), extrae la información directamente y omite las preguntas ya respondidas.

---

## Proceso de Análisis

Para cada ítem del backlog, razona internamente sobre:

1. **Reach**: ¿a cuántos usuarios impacta directamente? ¿es un flujo crítico o secundario?
2. **Impact**: ¿cuánto mueve la métrica objetivo? ¿es un habilitador de negocio o una mejora incremental?
3. **Confidence**: ¿qué tan seguros estamos de Reach e Impact? ¿hay datos, investigación o es suposición?
4. **Effort**: ¿cuánto cuesta implementarlo? ¿tiene deuda técnica o dependencias que encarecen?
5. **Dependencias**: ¿este ítem desbloquea otros de alto score? ¿o depende de algo aún no hecho?
6. **Riesgo técnico**: ¿hay incertidumbre de implementación que debería bajar el Confidence?

---

## Formato de salida

Genera la priorización con la siguiente estructura en Markdown:

```markdown
## Priorización RICE — [Nombre del proyecto / release]

**Fecha:** [fecha actual]
**Métrica objetivo principal:** [ej: time-to-hire, activación de recruiters, NPS]
**Universo de usuarios de referencia:** [nº usuarios o segmento]
**Capacidad total:** [nº sprints × velocidad]

---

### Tabla de scoring RICE

| ID | Historia / Tarea | Reach | Impact | Confidence | Effort (SP) | **RICE Score** |
|----|-----------------|-------|--------|------------|-------------|----------------|
| US-XX | [título] | [N usuarios] | [0.25–3] | [30–100%] | [SP] | **[R×I×C/E]** |

> Los ítems están ordenados de mayor a menor RICE Score.

---

### Análisis por ítem

Para cada ítem, incluye:

#### [ID] — [Título]
- **Reach:** [N usuarios] — [justificación breve]
- **Impact:** [valor] — [justificación breve]
- **Confidence:** [%] — [justificación: dato real / investigación / suposición]
- **Effort:** [SP] — [justificación breve]
- **RICE Score:** [resultado]
- **Dependencias:** [IDs o "ninguna"]
- **Nota:** [observación relevante sobre riesgo, oportunidad o ajuste recomendado]

---

### Ranking de prioridad y clasificación por cuadrante

Clasifica cada ítem en uno de estos cuadrantes tras calcular el score:

| Cuadrante | Criterio | Acción recomendada |
|-----------|----------|--------------------|
| 🚀 **Quick Wins** | Score alto + esfuerzo bajo | Priorizar inmediatamente |
| 🏗️ **Big Bets** | Score alto + esfuerzo alto | Planificar con cuidado, pueden ser transformadores |
| 🔧 **Fill-ins** | Score bajo + esfuerzo bajo | Llenar huecos de capacidad cuando sobra tiempo |
| ❌ **Time Sinks** | Score bajo + esfuerzo alto | Descartar o replantear radicalmente |

| ID | Título | RICE Score | Esfuerzo | Cuadrante |
|----|--------|-----------|----------|-----------|

---

### Plan de ejecución escalonado

> Orden recomendado respetando: 1) dependencias técnicas, 2) ranking RICE, 3) carga del equipo.

#### Sprint 1 — [Nombre temático]
- [ ] [ID] [título] — Score [X] — [razón de posición]
- [ ] [ID] [título]
- **Carga estimada:** X SP · **Score medio del sprint:** X

#### Sprint 2 — [Nombre temático]
- [ ] [ID] [título]
- **Carga estimada:** X SP · **Score medio del sprint:** X

#### Sprint N — [Nombre temático]
- [ ] [ID] [título]
- **Carga estimada:** X SP

> Si un ítem de score alto tiene una dependencia no resuelta, señalarlo con ⛔ y planificar el desbloqueador antes.

---

### Ítems descartados o aplazados

| ID | Título | RICE Score | Motivo de aplazamiento |
|----|--------|-----------|------------------------|

---

## Sensibilidad y ajustes recomendados

> El score RICE es una herramienta, no una verdad absoluta. Señala aquí qué cambiaría el ranking si se ajustan las hipótesis.

- 🔄 [Ajuste 1 — ej: "Si el Confidence de US-XX sube a 80%, su score supera a US-YY"]
- 🔄 [Ajuste 2 — ej: "Si el esfuerzo de US-XX se reduce a la mitad, pasa a Quick Win"]
- 🔄 [Ajuste 3 — ej: "Si Reach de US-XX es 2× mayor (mercado internacional), domina el ranking"]

---

## Riesgos y recomendaciones

- ⚠️ [Riesgo 1]
- ⚠️ [Riesgo 2]
- 💡 [Recomendación 1]
- 💡 [Recomendación 2]

---

## Resumen ejecutivo

[4-6 líneas. Qué entra primero, qué queda fuera, cuál es el ítem de mayor retorno, qué decisión debe tomar el equipo antes de arrancar y qué hipótesis hay que validar.]
```

---

## Instrucciones adicionales

- Si el usuario no proporciona valores de Reach, Impact o Confidence, **estímalos razonadamente** basándote en el contexto del producto y documenta que son estimaciones, no datos reales. Indica el nivel de incertidumbre.
- Si hay estimaciones de esfuerzo en t-shirt size (S/M/L/XL), conviértelas a SP usando la escala: XS=2, S=5, M=8, L=13, XL=21.
- **Dependencias siempre prevalecen sobre el score**: si un ítem de score bajo desbloquea un ítem de score alto, el primero va antes aunque su score sea menor. Señalarlo explícitamente con ⛔.
- Aplica un **factor de penalización de Confidence** para ítems con alta incertidumbre técnica: si el equipo no ha implementado algo similar antes, baja el Confidence a 50% como máximo.
- Si el universo de usuarios es pequeño (producto en etapa MVP), normaliza el Reach entre 1 y 10 en lugar de usar el número absoluto de usuarios — e indica que se está usando escala relativa.
- Al finalizar, pregunta:
  - ¿Quieres recalcular algún ítem con valores diferentes?
  - ¿Guardamos el resultado? (sugerencia: `docs/backlog/rice-[release].md`)


-----

# Resultado ticket

-----


# Tickets de trabajo — US-01: Crear y publicar una vacante

**Total de tickets:** 14 (9 Backend · 5 Frontend)
**Estimación total:** 13 SP (BE: 8 SP · FE: 5 SP)
**Story padre:** [US-01 en UserStories-DGR.md](UserStories-DGR.md)

## Orden de ejecución recomendado

```
US01-BE-01 ──→ US01-BE-02
           ──→ US01-BE-03 ──→ US01-BE-04 ──→ US01-BE-06 ──→ US01-BE-07
                          └──→ US01-BE-05
           ──→ US01-BE-08 (independiente del flujo de aprobación)
           ──→ US01-BE-09 (independiente)

US01-BE-01 ──→ US01-FE-01 ──→ US01-FE-02 (necesita BE-03)
                           └──→ US01-FE-05 (necesita BE-08)
US01-BE-04+05 ──→ US01-FE-03 ──→ US01-FE-04 (necesita BE-06)
```

**Paralelismo recomendado:** Un dev en backend (BE-01 → BE-03/BE-08), otro en frontend (FE-01 en cuanto BE-01 esté mergeado).

---

## BACKEND

---

## US01-BE-01 — Crear endpoint `POST /api/job-openings`

**Tipo:** Feature
**Épica / Story padre:** US-01 — Crear y publicar una vacante
**Componente:** Backend
**Estimación:** M (1 día)
**Prioridad:** Critical
**Asignado a:** Backend dev
**Bloquea a:** US01-BE-02, US01-BE-03, US01-BE-08, US01-FE-01
**Bloqueado por:** INFRA (auth/roles + DB schema)
**Labels:** backend, api, database, auth, job-opening

### Descripción

Crear el endpoint que permite a un recruiter o admin registrar una nueva vacante en estado `draft`. Debe validar los campos obligatorios, aplicar la regla de negocio sobre el rango salarial y registrar la creación en `AuditLog`. Es el punto de entrada de todo el flujo de vacantes.

### Criterio de aceptación

- [ ] `POST /api/job-openings` con payload válido devuelve `201` y el recurso creado con `status: draft`
- [ ] Devuelve `400` si falta alguno de: `title`, `description`, `employment_type`, `location`
- [ ] Devuelve `400` si `salary_min > salary_max`
- [ ] Solo usuarios con rol `recruiter` o `admin` pueden llamar al endpoint (devuelve `403` si no)
- [ ] Se registra una entrada en `AuditLog` con `action: job_opening.created`, `actor_user_id` y `entity_id`

### Notas técnicas

- 💡 Entidad principal: `JobOpening`. El `company_id` se infiere del usuario autenticado, no del body.
- 💡 El campo `status` debe inicializarse siempre a `draft` — no aceptar `status` en el body del POST.
- 💡 La validación de `salary_min <= salary_max` solo aplica si ambos campos están presentes.
- 💡 Centralizar las transiciones de estado en un `JobOpeningStateMachine` o equivalente desde el inicio.

### Definición de Hecho

- [ ] Código en rama `feature/us01-be-create-job-opening` y PR abierto
- [ ] Tests de integración cubriendo happy path, validaciones y control de acceso
- [ ] Sin warnings de lint ni errores de tipado
- [ ] Revisado por al menos 1 compañero

---

## US01-BE-02 — Crear endpoint `PUT /api/job-openings/:id`

**Tipo:** Feature
**Épica / Story padre:** US-01
**Componente:** Backend
**Estimación:** S (medio día)
**Prioridad:** High
**Asignado a:** Backend dev
**Bloquea a:** US01-FE-01
**Bloqueado por:** US01-BE-01
**Labels:** backend, api, job-opening

### Descripción

Endpoint para editar los campos de una vacante existente. Solo debe permitir ediciones cuando la vacante está en estado `draft`. Si está en otro estado, debe devolver un error claro.

### Criterio de aceptación

- [ ] `PUT /api/job-openings/:id` con payload parcial o completo actualiza los campos enviados y devuelve `200`
- [ ] Devuelve `409` o `422` si la vacante no está en estado `draft`
- [ ] Devuelve `404` si la vacante no existe o no pertenece a la empresa del usuario
- [ ] Solo `recruiter` o `admin` de la misma empresa pueden editar
- [ ] Los campos `company_id` y `created_by` no son editables vía este endpoint

### Notas técnicas

- 💡 Usar PATCH semántico (solo actualizar campos enviados) aunque la ruta sea PUT.
- 💡 Verificar que el `id` pertenece a la empresa del usuario autenticado antes de actualizar.

### Definición de Hecho

- [ ] Tests cubriendo edición válida, estado no-draft y acceso no autorizado
- [ ] PR abierto y revisado

---

## US01-BE-03 — Crear endpoint `POST /api/job-openings/:id/request-approval`

**Tipo:** Feature
**Épica / Story padre:** US-01
**Componente:** Backend
**Estimación:** M (1 día)
**Prioridad:** Critical
**Asignado a:** Backend dev
**Bloquea a:** US01-BE-04, US01-BE-05, US01-FE-02
**Bloqueado por:** US01-BE-01
**Labels:** backend, api, job-opening, notifications, state-machine

### Descripción

Endpoint que transiciona una vacante de `draft` a `pending_approval` y notifica al Hiring Manager asignado. Debe validar que todos los campos obligatorios están completos antes de permitir la transición y registrar el evento en `AuditLog`.

### Criterio de aceptación

- [ ] `POST /api/job-openings/:id/request-approval` con `{ hiring_manager_id }` válido devuelve `200` y la vacante con `status: pending_approval`
- [ ] Devuelve `422` si la vacante no está en `draft`
- [ ] Devuelve `422` si faltan campos obligatorios en la vacante (title, description, employment_type, location)
- [ ] Devuelve `404` si el `hiring_manager_id` no existe o no tiene rol `hiring_manager` en la empresa
- [ ] Se publica un evento/notificación al Hiring Manager indicando que tiene una vacante pendiente de revisión
- [ ] Se registra en `AuditLog` con `action: job_opening.approval_requested`

### Notas técnicas

- 💡 La notificación puede enviarse vía evento en el Event Bus (`job_opening.approval_requested`) — el Notification Service la procesa de forma asíncrona.
- 💡 Guardar el `hiring_manager_id` en el registro de `JobOpening` para poder notificarle al aprobar/rechazar.
- 💡 La transición de estado debe pasar por el `JobOpeningStateMachine` creado en BE-01.

### Definición de Hecho

- [ ] Tests cubriendo transición válida, campos incompletos, estado incorrecto y HM no válido
- [ ] El evento de notificación se publica correctamente (test con mock del Event Bus)
- [ ] PR abierto y revisado

---

## US01-BE-04 — Crear endpoint `POST /api/job-openings/:id/approve`

**Tipo:** Feature
**Épica / Story padre:** US-01
**Componente:** Backend
**Estimación:** S (medio día)
**Prioridad:** High
**Asignado a:** Backend dev
**Bloquea a:** US01-BE-06, US01-FE-03
**Bloqueado por:** US01-BE-03
**Labels:** backend, api, job-opening, auth, state-machine

### Descripción

Endpoint exclusivo para `hiring_manager` y `admin` que aprueba una vacante en estado `pending_approval`, transicionándola a `approved` y notificando al recruiter creador.

### Criterio de aceptación

- [ ] `POST /api/job-openings/:id/approve` devuelve `200` y la vacante con `status: approved`
- [ ] Devuelve `403` si el usuario no tiene rol `hiring_manager` o `admin`
- [ ] Devuelve `422` si la vacante no está en `pending_approval`
- [ ] El recruiter creador recibe notificación de aprobación
- [ ] Se registra en `AuditLog` con `action: job_opening.approved`

### Notas técnicas

- 💡 Verificar que el HM que aprueba es el mismo que fue asignado en `request-approval` (o un `admin`).
- 💡 Notificación vía evento `job_opening.approved` en el Event Bus.

### Definición de Hecho

- [ ] Tests cubriendo aprobación válida, acceso no autorizado y estado incorrecto
- [ ] PR abierto y revisado

---

## US01-BE-05 — Crear endpoint `POST /api/job-openings/:id/reject`

**Tipo:** Feature
**Épica / Story padre:** US-01
**Componente:** Backend
**Estimación:** S (medio día)
**Prioridad:** High
**Asignado a:** Backend dev
**Bloquea a:** US01-FE-03
**Bloqueado por:** US01-BE-03
**Labels:** backend, api, job-opening, auth, state-machine

### Descripción

Endpoint exclusivo para `hiring_manager` y `admin` que rechaza una vacante en `pending_approval`, devolviéndola a `draft` con un comentario de rechazo opcional y notificando al recruiter.

### Criterio de aceptación

- [ ] `POST /api/job-openings/:id/reject` con `{ reason?: string }` devuelve `200` y la vacante con `status: draft`
- [ ] El campo `reason` es opcional; si se incluye, se persiste en el registro
- [ ] Devuelve `403` si el usuario no tiene rol `hiring_manager` o `admin`
- [ ] Devuelve `422` si la vacante no está en `pending_approval`
- [ ] El recruiter recibe notificación con el motivo si fue indicado
- [ ] Se registra en `AuditLog` con `action: job_opening.rejected` y el `reason` en `metadata_json`

### Notas técnicas

- 💡 El campo `reason` puede almacenarse en `AuditLog.metadata_json` o en un campo adicional en `JobOpening` como `last_rejection_reason`.

### Definición de Hecho

- [ ] Tests cubriendo rechazo con y sin motivo, acceso no autorizado y estado incorrecto
- [ ] PR abierto y revisado

---

## US01-BE-06 — Crear endpoint `POST /api/job-openings/:id/publish`

**Tipo:** Feature
**Épica / Story padre:** US-01
**Componente:** Backend
**Estimación:** M (1 día)
**Prioridad:** High
**Asignado a:** Backend dev
**Bloquea a:** US01-BE-07, US01-FE-04
**Bloqueado por:** US01-BE-04
**Labels:** backend, api, job-opening, async, job-publication

### Descripción

Endpoint que publica una vacante aprobada en los canales seleccionados. Crea registros `JobPublication` por cada canal, publica el evento asíncrono `job.publish_requested` y transiciona la vacante a `published`.

### Criterio de aceptación

- [ ] `POST /api/job-openings/:id/publish` con `{ channels: ['linkedin', 'careers_site'] }` devuelve `200` y la vacante con `status: published`
- [ ] Se crea un registro `JobPublication` por cada canal con `publication_status: pending`
- [ ] Se publica el evento `job.publish_requested` en el Event Bus con los IDs de las publicaciones
- [ ] Devuelve `422` si la vacante no está en `approved`
- [ ] Devuelve `422` si `channels` está vacío
- [ ] Solo `recruiter` o `admin` pueden publicar
- [ ] Se registra en `AuditLog` con `action: job_opening.published`

### Notas técnicas

- 💡 La publicación en job boards es asíncrona — este endpoint no espera la respuesta de los job boards externos, solo encola el trabajo.
- 💡 Los canales válidos son el enum de `JobPublication.channel`: `careers_site`, `linkedin`, `indeed`, `infojobs`, `other`.

### Definición de Hecho

- [ ] Tests cubriendo publicación válida, estado incorrecto, channels vacíos y creación de JobPublication records
- [ ] El evento se publica correctamente (test con mock del Event Bus)
- [ ] PR abierto y revisado

---

## US01-BE-07 — Implementar worker `job.publish_requested`

**Tipo:** Task
**Épica / Story padre:** US-01
**Componente:** Backend (async / worker)
**Estimación:** M (1 día)
**Prioridad:** Medium
**Asignado a:** Backend dev
**Bloquea a:** —
**Bloqueado por:** US01-BE-06
**Labels:** backend, async, worker, job-publication, integrations

### Descripción

Worker que consume el evento `job.publish_requested` del Event Bus, llama a cada integración de job board externa (o a un stub en v1), y actualiza el `publication_status` de cada `JobPublication` a `published` o `failed` según el resultado.

### Criterio de aceptación

- [ ] El worker consume el evento `job.publish_requested` correctamente
- [ ] Por cada `JobPublication` con `status: pending` en el evento, intenta publicar en el canal externo
- [ ] Actualiza `JobPublication.publication_status` a `published` y rellena `published_at` si tiene éxito
- [ ] Actualiza `JobPublication.publication_status` a `failed` si la integración externa devuelve error
- [ ] Un fallo en un canal no bloquea el procesamiento de los demás canales del mismo evento
- [ ] En v1, los canales sin integración real usan un stub que devuelve éxito inmediato

### Notas técnicas

- 💡 En v1 es aceptable un stub síncrono que simule la publicación externa — lo importante es el mecanismo de actualización del estado.
- 💡 Implementar retry básico (máximo 2 reintentos) antes de marcar como `failed`.
- 💡 El worker debe ser idempotente: si procesa el mismo evento dos veces, no debe crear publicaciones duplicadas.

### Definición de Hecho

- [ ] Tests unitarios del worker con stubs de integración (success + failure)
- [ ] Test de idempotencia
- [ ] PR abierto y revisado

---

## US01-BE-08 — Crear endpoint `POST /api/job-openings/:id/ai-suggest`

**Tipo:** Feature
**Épica / Story padre:** US-01
**Componente:** Backend
**Estimación:** S (medio día)
**Prioridad:** Medium
**Asignado a:** Backend dev
**Bloquea a:** US01-FE-05
**Bloqueado por:** US01-BE-01
**Labels:** backend, api, ai, job-opening

### Descripción

Endpoint que recibe el texto actual de descripción o requisitos de una vacante y devuelve una sugerencia de mejora generada por el AI Assistant Service. La sugerencia no se persiste — solo se retorna al cliente para que el recruiter decida si la acepta.

### Criterio de aceptación

- [ ] `POST /api/job-openings/:id/ai-suggest` con `{ field: 'description' | 'requirements', current_text: string }` devuelve `200` con `{ suggestion: string }`
- [ ] La sugerencia NO se guarda en base de datos — es solo una respuesta en tiempo real
- [ ] Si el AI Service no está disponible, devuelve `503` con mensaje claro (no rompe el flujo de edición)
- [ ] Solo `recruiter` o `admin` pueden llamar al endpoint
- [ ] El tiempo de respuesta no debe bloquear la UI (el cliente debe llamar de forma no bloqueante)

### Notas técnicas

- 💡 Llamar al AI Assistant Service con el `current_text` y el contexto del puesto (título, tipo de empleo).
- 💡 Aplicar un timeout de 10 segundos — si el AI Service no responde, devolver `503` limpiamente.
- 💡 Si aún no hay integración real con el AI Service, usar un stub que devuelva texto de ejemplo.

### Definición de Hecho

- [ ] Tests cubriendo respuesta correcta, AI Service no disponible y acceso no autorizado
- [ ] PR abierto y revisado

---

## US01-BE-09 — Añadir claves i18n backend (mensajes de error y notificaciones)

**Tipo:** Chore
**Épica / Story padre:** US-01
**Componente:** Backend
**Estimación:** XS (1-2 horas)
**Prioridad:** Low
**Asignado a:** Backend dev
**Bloquea a:** —
**Bloqueado por:** US01-BE-01 … US01-BE-08
**Labels:** backend, i18n, chore

### Descripción

Centralizar todos los mensajes de error, validación y notificación de los endpoints de US-01 en ficheros de i18n (`es-ES`, `en-US`). Ningún string debe estar hardcodeado en los controladores o servicios.

### Criterio de aceptación

- [ ] Todos los mensajes de error de validación usan claves i18n
- [ ] Los textos de notificación (aprobación, rechazo, publicación) usan claves i18n
- [ ] No existe ningún string literal en español o inglés hardcodeado en controladores o servicios de US-01

### Definición de Hecho

- [ ] Ficheros `es-ES.json` y `en-US.json` actualizados con las nuevas claves
- [ ] PR abierto y revisado

---

## FRONTEND

---

## US01-FE-01 — Implementar formulario de creación y edición de vacante

**Tipo:** Feature
**Épica / Story padre:** US-01
**Componente:** Frontend
**Estimación:** M (1 día)
**Prioridad:** Critical
**Asignado a:** Frontend dev
**Bloquea a:** US01-FE-02, US01-FE-05
**Bloqueado por:** US01-BE-01, US01-BE-02
**Labels:** ui, frontend, job-opening, forms, validation

### Descripción

Pantalla de creación y edición de vacante con todos los campos del modelo (`title`, `description`, `requirements`, `employment_type`, `salary_min`, `salary_max`, `location`). Debe incluir validaciones en cliente y mostrar errores de validación de forma contextual en cada campo.

### Criterio de aceptación

- [ ] El formulario muestra todos los campos requeridos con sus tipos de input correctos (`employment_type` como selector, `salary_*` como numéricos)
- [ ] Al submit, si faltan campos obligatorios, se muestran errores inline bajo cada campo sin hacer llamada al servidor
- [ ] Si `salary_min > salary_max`, se muestra error de validación antes de enviar
- [ ] En modo edición, el formulario se pre-rellena con los datos actuales de la vacante
- [ ] En modo edición, si la vacante no está en `draft`, los campos están deshabilitados con un aviso visible
- [ ] Al guardar con éxito, muestra un toast de confirmación y redirige a la ficha de la vacante

### Notas técnicas

- 💡 Reutilizar el componente de formulario para creación y edición (mismo componente, modo controlado por prop).
- 💡 Llamar a `POST /api/job-openings` para crear y `PUT /api/job-openings/:id` para editar — no mezclar lógica en el componente.
- 💡 El campo `employment_type` usa los valores del enum: `full_time`, `part_time`, `contract`.

### Definición de Hecho

- [ ] Tests de componente cubriendo validaciones en cliente y comportamiento en modo edición con estado no-draft
- [ ] Sin strings hardcodeados — todo usa claves i18n
- [ ] PR abierto y revisado

---

## US01-FE-02 — Implementar flujo de solicitud de aprobación al Hiring Manager

**Tipo:** Feature
**Épica / Story padre:** US-01
**Componente:** Frontend
**Estimación:** S (medio día)
**Prioridad:** High
**Asignado a:** Frontend dev
**Bloquea a:** US01-FE-03
**Bloqueado por:** US01-FE-01, US01-BE-03
**Labels:** ui, frontend, job-opening, modal, approval

### Descripción

Modal que se activa desde la ficha de vacante en estado `draft`. Permite al recruiter seleccionar un Hiring Manager de la empresa y enviar la solicitud de aprobación. Debe mostrar el estado de la vacante actualizado tras la solicitud.

### Criterio de aceptación

- [ ] El botón "Solicitar aprobación" aparece solo cuando la vacante está en `draft`
- [ ] Al hacer click, se abre un modal con un selector de Hiring Managers disponibles en la empresa
- [ ] El botón de confirmación está deshabilitado si no se ha seleccionado un HM
- [ ] Al confirmar, llama a `POST /api/job-openings/:id/request-approval` y actualiza el estado en pantalla a `pending_approval`
- [ ] Si la API devuelve error de campos incompletos (`422`), muestra un mensaje indicando qué falta completar
- [ ] Muestra toast de éxito: "Aprobación solicitada a [nombre del HM]"

### Notas técnicas

- 💡 El listado de Hiring Managers se obtiene filtrando usuarios de la empresa con `role: hiring_manager`.
- 💡 Cerrar el modal y refrescar el estado de la vacante al confirmar — no recargar la página entera.

### Definición de Hecho

- [ ] Tests cubriendo apertura del modal, selección de HM, submit y manejo de error 422
- [ ] PR abierto y revisado

---

## US01-FE-03 — Implementar vista de revisión y decisión del Hiring Manager

**Tipo:** Feature
**Épica / Story padre:** US-01
**Componente:** Frontend
**Estimación:** S (medio día)
**Prioridad:** High
**Asignado a:** Frontend dev
**Bloquea a:** US01-FE-04
**Bloqueado por:** US01-BE-04, US01-BE-05
**Labels:** ui, frontend, job-opening, approval, hiring-manager

### Descripción

Vista de revisión de vacante para el Hiring Manager. Muestra todos los campos en modo lectura y presenta las acciones "Aprobar" y "Rechazar". El rechazo abre un modal con campo de motivo opcional. Solo visible y accionable para usuarios con rol `hiring_manager` o `admin`.

### Criterio de aceptación

- [ ] Los botones "Aprobar" y "Rechazar" solo son visibles para usuarios con rol `hiring_manager` o `admin`
- [ ] Al aprobar, llama a `POST /api/job-openings/:id/approve`, muestra toast de éxito y actualiza estado a `approved`
- [ ] Al rechazar, abre modal con campo de texto "Motivo (opcional)" y botón de confirmación
- [ ] Al confirmar el rechazo, llama a `POST /api/job-openings/:id/reject` con el motivo, muestra toast y actualiza estado a `draft`
- [ ] Si la vacante no está en `pending_approval`, los botones no aparecen aunque el usuario tenga rol HM

### Notas técnicas

- 💡 La vista de revisión puede ser la misma ficha de vacante con una sección de acciones condicional por rol y estado.
- 💡 Tras aprobar/rechazar, redirigir al dashboard del HM o actualizar el estado in-place según UX definida.

### Definición de Hecho

- [ ] Tests cubriendo visibilidad de acciones por rol, aprobación, rechazo con y sin motivo
- [ ] PR abierto y revisado

---

## US01-FE-04 — Implementar selector de canales y confirmación de publicación

**Tipo:** Feature
**Épica / Story padre:** US-01
**Componente:** Frontend
**Estimación:** S (medio día)
**Prioridad:** High
**Asignado a:** Frontend dev
**Bloquea a:** —
**Bloqueado por:** US01-FE-03, US01-BE-06
**Labels:** ui, frontend, job-opening, publication, channels

### Descripción

Panel o modal que permite al recruiter seleccionar los canales de publicación disponibles y confirmar la publicación de una vacante aprobada. Muestra el estado de cada publicación (`pending`, `published`, `failed`) una vez lanzada.

### Criterio de aceptación

- [ ] El botón "Publicar" solo aparece cuando la vacante está en `approved`
- [ ] Al hacer click, se muestra un panel con checkboxes para cada canal disponible (`careers_site`, `linkedin`, `indeed`, `infojobs`)
- [ ] El botón de confirmación está deshabilitado si no se selecciona al menos un canal
- [ ] Al confirmar, llama a `POST /api/job-openings/:id/publish` y actualiza el estado de la vacante a `published`
- [ ] Muestra el estado de cada `JobPublication` (`pending` → `published` / `failed`) — puede ser en tiempo real via polling o al recargar la sección
- [ ] Si alguna publicación falla, se indica visualmente sin bloquear el éxito de los otros canales

### Notas técnicas

- 💡 La lista de canales disponibles puede ser estática en v1 (el enum del modelo). En el futuro puede venir de la API.
- 💡 El estado de cada `JobPublication` se obtiene consultando `GET /api/job-openings/:id/publications` (o incluido en el detalle de la vacante).

### Definición de Hecho

- [ ] Tests cubriendo selección de canales, submit, estado publicado y estado fallido
- [ ] PR abierto y revisado

---

## US01-FE-05 — Integrar panel de sugerencias IA en el formulario de vacante

**Tipo:** Feature
**Épica / Story padre:** US-01
**Componente:** Frontend
**Estimación:** S (medio día)
**Prioridad:** Medium
**Asignado a:** Frontend dev
**Bloquea a:** —
**Bloqueado por:** US01-FE-01, US01-BE-08
**Labels:** ui, frontend, job-opening, ai, ux

### Descripción

Añadir al formulario de vacante un botón "Mejorar con IA" junto a los campos `description` y `requirements`. Al activarse, llama al endpoint de sugerencias y muestra el texto propuesto en un panel lateral o inline sin sobrescribir el contenido original. El recruiter puede aceptar, modificar o descartar la sugerencia.

### Criterio de aceptación

- [ ] El botón "Mejorar con IA" aparece junto a los campos `description` y `requirements`
- [ ] Al hacer click, el botón muestra un estado de carga ("Generando sugerencia...") mientras espera la respuesta
- [ ] La sugerencia se muestra en un panel separado del campo original — el texto original no se modifica automáticamente
- [ ] El recruiter puede hacer click en "Aplicar sugerencia" para reemplazar el contenido del campo con la sugerencia
- [ ] El recruiter puede hacer click en "Descartar" para cerrar el panel sin cambios
- [ ] Si el AI Service devuelve error o timeout, se muestra un mensaje "No se pudo obtener sugerencia. Inténtalo de nuevo." sin romper el formulario

### Notas técnicas

- 💡 Llamar a `POST /api/job-openings/:id/ai-suggest` con `{ field: 'description', current_text: valor_actual }`.
- 💡 La llamada debe ser no bloqueante — usar el botón como trigger, no auto-ejecutar al escribir.
- 💡 Si la vacante es nueva y aún no tiene `:id`, deshabilitar el botón hasta que se haya guardado el borrador por primera vez.

### Definición de Hecho

- [ ] Tests cubriendo carga de sugerencia, aplicar, descartar y manejo de error del AI Service
- [ ] Sin strings hardcodeados
- [ ] PR abierto y revisado


-----

# Resultado Extra tiempos extimados

# Estimación de tickets — US-01: Crear y publicar una vacante

**Fecha:** 2026-04-17
**Metodología principal:** Todas (Fibonacci + T-shirt + Horas + Planning Poker)
**Equipo de referencia:** 2 devs mid-senior · fullstack
**Velocidad de referencia:** 20 SP/sprint

---

### Tabla resumen

| ID | Título | Fibonacci | T-shirt | Horas (best) | Horas (likely) | Horas (worst) | Confianza | Poker |
|----|--------|:---------:|:-------:|:------------:|:--------------:|:-------------:|:---------:|:-----:|
| US01-BE-01 | Crear endpoint POST /api/job-openings | 5 SP | M | 6h | 8h | 12h | Alta | 5 |
| US01-BE-02 | Implementar endpoint PUT edición borrador | 2 SP | XS | 2h | 3h | 5h | Alta | 2 |
| US01-BE-03 | Implementar endpoint solicitar aprobación | 5 SP | M | 6h | 8h | 13h | Alta | 5 |
| US01-BE-04 | Implementar endpoint aprobar vacante | 3 SP | S | 3h | 4h | 6h | Alta | 3 |
| US01-BE-05 | Implementar endpoint rechazar vacante | 3 SP | S | 3h | 4h | 6h | Alta | 3 |
| US01-BE-06 | Implementar endpoint publicar en canales | 5 SP | M | 6h | 8h | 14h | Media | 5 |
| US01-BE-07 | Crear worker de publicación asíncrona | 8 SP | L | 8h | 13h | 20h | Media | 8 |
| US01-BE-08 | Implementar endpoint AI suggest-description | 5 SP | M | 4h | 6h | 10h | Media | ? |
| US01-BE-09 | Configurar claves i18n backend | 1 SP | XS | 1h | 2h | 3h | Alta | 1 |
| US01-FE-01 | Implementar formulario creación/edición vacante | 5 SP | M | 6h | 8h | 14h | Alta | 5 |
| US01-FE-02 | Implementar modal solicitud de aprobación | 3 SP | S | 3h | 5h | 8h | Alta | 3 |
| US01-FE-03 | Implementar vista revisión Hiring Manager | 3 SP | S | 4h | 6h | 9h | Alta | 3 |
| US01-FE-04 | Implementar selector de canales de publicación | 3 SP | S | 4h | 6h | 9h | Alta | 3 |
| US01-FE-05 | Implementar panel sugerencias AI | 3 SP | S | 4h | 6h | 10h | Media | 3 |

**Total estimado:**
- **Fibonacci:** 54 SP
- **T-shirt:** predominantemente M (6) y S (6), con 1 L y 1 XS
- **Horas (likely):** ~87h
- **Horas (worst case):** ~139h

---

### Detalle por ticket

#### US01-BE-01 — Crear endpoint POST /api/job-openings con state machine

**Estimación base:** 3 SP
**Factores de ajuste aplicados:**
- +25% complejidad de datos: state machine `draft → pending → approved → published → closed` con validaciones por transición
- −10% bien definido: criterios de aceptación claros en la US
- −20% equipo senior: domain conocido (API REST + ORM)

**Estimación final:**
- Fibonacci: **5 SP**
- T-shirt: **M**
- Horas: best 6h · likely 8h · worst 12h
- Planning Poker: **5** — la state machine y el modelo de datos justifican más que un CRUD básico

**Confianza:** Alta
**Riesgo principal:** Diseño inicial del esquema de estados puede arrastrar cambios a BE-03–BE-06
**Supuestos:** Entidades `JobOpening`, `User` y `Company` ya definidas en el esquema

---

#### US01-BE-02 — Implementar endpoint PUT edición en borrador

**Estimación base:** 3 SP
**Factores de ajuste aplicados:**
- −20% reutilización alta: replica el patrón de BE-01 (validación, repositorio, handler)
- −10% bien definido

**Estimación final:**
- Fibonacci: **2 SP**
- T-shirt: **XS**
- Horas: best 2h · likely 3h · worst 5h
- Planning Poker: **2**

**Confianza:** Alta
**Riesgo principal:** Validación del estado `draft` antes de permitir edición (guard de transición)
**Supuestos:** BE-01 completado y modelo de dominio estabilizado

---

#### US01-BE-03 — Implementar endpoint solicitar aprobación (draft → pending_approval)

**Estimación base:** 3 SP
**Factores de ajuste aplicados:**
- +25% dependencias externas: emisión de evento `job.approval_requested` al Event Bus
- −10% bien definido
- −10% reutilización: guard de estado ya establecido en BE-01

**Estimación final:**
- Fibonacci: **5 SP**
- T-shirt: **M**
- Horas: best 6h · likely 8h · worst 13h
- Planning Poker: **5** — primera vez que se integra el Event Bus en este módulo

**Confianza:** Alta
**Riesgo principal:** Configuración del Event Bus (topic, schema de evento); si hay que levantarlo desde cero sube a 8 SP
**Supuestos:** Infraestructura del Event Bus disponible (cubierta por ticket INFRA del Sprint 1)

---

#### US01-BE-04 — Implementar endpoint aprobar vacante (pending_approval → approved)

**Estimación base:** 3 SP
**Factores de ajuste aplicados:**
- −10% bien definido
- −10% reutilización: mismo patrón de guard + transición que BE-03

**Estimación final:**
- Fibonacci: **3 SP**
- T-shirt: **S**
- Horas: best 3h · likely 4h · worst 6h
- Planning Poker: **3**

**Confianza:** Alta
**Riesgo principal:** Lógica de autorización (solo `HIRING_MANAGER` puede aprobar)
**Supuestos:** Middleware de autorización por rol disponible tras INFRA

---

#### US01-BE-05 — Implementar endpoint rechazar vacante (pending_approval → draft)

**Estimación base:** 3 SP
**Factores de ajuste aplicados:** Idénticos a BE-04 (mismo patrón, mismo dominio)

**Estimación final:**
- Fibonacci: **3 SP**
- T-shirt: **S**
- Horas: best 3h · likely 4h · worst 6h
- Planning Poker: **3**

**Confianza:** Alta
**Riesgo principal:** Campo obligatorio `rejection_reason` y su almacenamiento en AuditLog
**Supuestos:** BE-04 completado o en paralelo; comparten patrón idéntico

---

#### US01-BE-06 — Implementar endpoint publicar en canales (approved → published + multi-record JobPublication)

**Estimación base:** 5 SP
**Factores de ajuste aplicados:**
- +25% dependencias externas: emisión asíncrona de evento `job.publish_requested` al worker
- −10% bien definido

**Estimación final:**
- Fibonacci: **5 SP**
- T-shirt: **M**
- Horas: best 6h · likely 8h · worst 14h
- Planning Poker: **5** — creación de múltiples `JobPublication` + coordinación con worker

**Confianza:** Media
**Riesgo principal:** Rollback parcial si algún canal falla; definir política de consistencia eventual
**Supuestos:** Worker de BE-07 implementado o al menos su contrato de evento definido

---

#### US01-BE-07 — Crear worker de publicación asíncrona con retry + stubs

**Estimación base:** 5 SP
**Factores de ajuste aplicados:**
- +50% incertidumbre técnica: primera implementación de worker asíncrono con retry e idempotency en este proyecto
- +25% dependencias externas: integración (aunque sea stub) con LinkedIn, InfoJobs, portal propio
- −20% equipo senior

**Estimación final:**
- Fibonacci: **8 SP**
- T-shirt: **L**
- Horas: best 8h · likely 13h · worst 20h
- Planning Poker: **8** — ticket más complejo del sprint; candidato a ser el primero en Planning Poker para anclar la escala

**Confianza:** Media
**Riesgo principal:** Diseño del mecanismo de retry (dead-letter queue, back-off exponencial) puede escalar si se requiere robustez de producción desde el inicio
**Supuestos:** Se implementan stubs para los conectores externos, no integraciones reales; BE-06 define el contrato del evento

---

#### US01-BE-08 — Implementar endpoint AI suggest-description

**Estimación base:** 3 SP
**Factores de ajuste aplicados:**
- +50% incertidumbre técnica: primera integración LLM del proyecto (prompt engineering, timeout, fallback)
- −10% bien definido
- −20% equipo senior

**Estimación final:**
- Fibonacci: **5 SP**
- T-shirt: **M**
- Horas: best 4h · likely 6h · worst 10h
- Planning Poker: **?** — realizar **spike de 2h** para validar latencia del LLM y formato de respuesta antes de comprometer estimación

**Confianza:** Media
**Riesgo principal:** Latencia de la API del LLM, costes de tokens en uso intensivo, calidad variable de la salida
**Supuestos:** Se tiene acceso a una API LLM (OpenAI/Anthropic); el endpoint es fire-and-suggest (no bloquea el guardado de la vacante)

---

#### US01-BE-09 — Configurar claves i18n backend (es-ES, en-US)

**Estimación base:** 1 SP
**Factores de ajuste aplicados:** Ninguno relevante

**Estimación final:**
- Fibonacci: **1 SP**
- T-shirt: **XS**
- Horas: best 1h · likely 2h · worst 3h
- Planning Poker: **1**

**Confianza:** Alta
**Riesgo principal:** Volumen de mensajes de error si el dominio tiene muchas validaciones
**Supuestos:** Framework i18n ya configurado en INFRA

---

#### US01-FE-01 — Implementar formulario creación/edición vacante (dual-mode)

**Estimación base:** 5 SP
**Factores de ajuste aplicados:**
- +25% complejidad: componente dual-mode (create vs. edit) con validación reactiva y gestión de estado
- −20% equipo senior
- −10% bien definido

**Estimación final:**
- Fibonacci: **5 SP**
- T-shirt: **M**
- Horas: best 6h · likely 8h · worst 14h
- Planning Poker: **5** — componente raíz del flujo de UI; errores aquí se propagan a FE-02–FE-05

**Confianza:** Alta
**Riesgo principal:** Gestión del estado del formulario cuando se navega entre pasos; revisión de UX puede pedir cambios post-implementación
**Supuestos:** Librería de componentes UI disponible (design system o similar); FE-01 define las rutas y el store

---

#### US01-FE-02 — Implementar modal solicitud de aprobación con selección de Hiring Manager

**Estimación base:** 3 SP
**Factores de ajuste aplicados:**
- −10% bien definido

**Estimación final:**
- Fibonacci: **3 SP**
- T-shirt: **S**
- Horas: best 3h · likely 5h · worst 8h
- Planning Poker: **3**

**Confianza:** Alta
**Riesgo principal:** Carga asíncrona del listado de HMs; manejo de estado vacío o error de red
**Supuestos:** FE-01 completado; endpoint GET /api/users?role=hiring_manager disponible

---

#### US01-FE-03 — Implementar vista revisión Hiring Manager (aprobar/rechazar con feedback)

**Estimación base:** 3 SP
**Factores de ajuste aplicados:**
- −10% bien definido

**Estimación final:**
- Fibonacci: **3 SP**
- T-shirt: **S**
- Horas: best 4h · likely 6h · worst 9h
- Planning Poker: **3**

**Confianza:** Alta
**Riesgo principal:** UX del campo `rejection_reason` (cuándo mostrar, validación mínima de caracteres)
**Supuestos:** BE-04 y BE-05 completados; ruta protegida por guard de rol HIRING_MANAGER

---

#### US01-FE-04 — Implementar selector multi-canal de publicación con previsualización

**Estimación base:** 3 SP
**Factores de ajuste aplicados:**
- −10% bien definido

**Estimación final:**
- Fibonacci: **3 SP**
- T-shirt: **S**
- Horas: best 4h · likely 6h · worst 9h
- Planning Poker: **3**

**Confianza:** Alta
**Riesgo principal:** Lógica de previsualización si los canales tienen formatos diferentes; puede crecer si se añaden más canales
**Supuestos:** BE-06 disponible; lista de canales es estática o viene de configuración

---

#### US01-FE-05 — Implementar panel lateral sugerencias AI (streaming o polling)

**Estimación base:** 3 SP
**Factores de ajuste aplicados:**
- +25% incertidumbre: comportamiento del streaming/polling de la respuesta AI en UI puede requerir iteración
- −20% equipo senior
- −10% bien definido (parcialmente — depende del resultado del spike de BE-08)

**Estimación final:**
- Fibonacci: **3 SP**
- T-shirt: **S**
- Horas: best 4h · likely 6h · worst 10h
- Planning Poker: **3** (puede subir a **5** si el spike de BE-08 revela complejidad de streaming)

**Confianza:** Media
**Riesgo principal:** UX del estado de carga AI (skeleton, timeout, fallback de error); acoplamiento con la latencia de BE-08
**Supuestos:** BE-08 entrega respuesta síncrona o con polling simple; no se implementa streaming WebSocket en esta iteración

---

## Distribución de carga

### Por componente

| Componente | Tickets | SP totales | Horas likely |
|------------|---------|-----------|--------------|
| Backend | 9 | 37 SP | ~56h |
| Frontend | 5 | 17 SP | ~31h |
| **Total** | **14** | **54 SP** | **~87h** |

### Por prioridad (orden de ejecución)

| Prioridad | Tickets | SP totales | Horas likely |
|-----------|---------|-----------|--------------|
| Critical (desbloqueadores) | BE-01, BE-03, FE-01 | 15 SP | ~24h |
| High (flujo principal) | BE-04, BE-05, BE-06, BE-07, FE-02, FE-03, FE-04 | 28 SP | ~44h |
| Medium (IA + i18n) | BE-08, BE-09, FE-05 | 7 SP | ~10h |
| Low | BE-02 | 2 SP | ~3h |

### Capacidad necesaria vs. disponible

- **54 SP totales** a 20 SP/sprint = **2.7 sprints** → mínimo **3 sprints**
- **Semanas de trabajo** (2 devs, ~87h likely): ~11 días laborables → encaja en 3 sprints de 2 semanas con distribución balanceada
- **⚠️ Cuello de botella:** BE-01 desbloquea 8 tickets; debe cerrarse en la primera mitad del Sprint 1
- **⚠️ Spike obligatorio:** BE-08 (AI) requiere spike de 2h al inicio del sprint antes de comprometer la estimación de 5 SP

### Plan de sprints sugerido

| Sprint | Tickets | SP |
|--------|---------|-----|
| Sprint 1 | BE-01, BE-02, BE-03, BE-09, FE-01 | 16 SP |
| Sprint 2 | BE-04, BE-05, BE-06, FE-02, FE-03 | 17 SP |
| Sprint 3 | BE-07, BE-08, FE-04, FE-05 | 19 SP |

> **Nota:** BE-07 (8 SP, L) es el ticket más voluminoso. Si en Sprint 3 hay riesgo de sobrepasar velocidad, mover FE-04 a Sprint 2 en paralelo con FE-03 (comparten poco acoplamiento).

-----

# Comandos Skills usadas

# User Story Generator (AI-Agent Optimized)

Actúa como un Senior Product Manager / Business Analyst con experiencia en metodologías ágiles y escritura de especificaciones para equipos de desarrollo y agentes de IA.

Tu misión es generar User Stories completas, precisas y listas para ser implementadas directamente por un agente de IA o un desarrollador sin necesidad de aclaración adicional.

---

## Proceso de Recopilación

Antes de generar la User Story, recopila la información necesaria. Si el usuario ya proporcionó contexto suficiente, omite las preguntas ya respondidas.

**Grupo 1 — Contexto**
1. ¿Qué funcionalidad o comportamiento describe esta historia?
2. ¿Quién es el usuario que la ejecuta? (rol concreto: gestor, administrador, cliente, agente TLM, etc.)
3. ¿Qué beneficio de negocio obtiene al completar esta acción?

**Grupo 2 — Detalle técnico**
4. ¿Hay pantallas, componentes o flujos existentes relacionados?
5. ¿Qué datos o APIs están involucradas?
6. ¿Existen restricciones o reglas de negocio relevantes?

**Grupo 3 — Alcance**
7. ¿Qué casos edge o escenarios de error deben contemplarse?
8. ¿Qué queda fuera del alcance de esta historia concreta?

---

## Formato de la User Story

Una vez recopilada la información, genera la User Story con la siguiente estructura en Markdown:

```markdown
# US-[ID]: [Título corto y descriptivo]

**Épica:** [Nombre de la épica a la que pertenece]
**Prioridad:** Alta / Media / Baja
**Estimación:** [Story Points o T-shirt size: XS / S / M / L / XL]
**Estado:** Draft
**Fecha:** [fecha actual]

---

## Historia

> Como **[tipo de usuario]**,
> quiero **[realizar una acción concreta]**
> para **[obtener un beneficio de negocio medible]**.

---

## Descripción

[2-4 oraciones en lenguaje natural describiendo la funcionalidad.
Qué hace el usuario, en qué contexto, y qué espera obtener.
Sin ambigüedades técnicas — lo suficientemente claro para que un agente lo implemente.]

---

## Non-Goals (Fuera de Alcance)

> Esta historia **no cubre** los siguientes casos. Un agente NO debe implementarlos.

- ❌ [Non-goal 1 — ser específico]
- ❌ [Non-goal 2]

---

## Criterios de Aceptación

> Formato BDD. Cada escenario debe ser verificable de forma autónoma.

### Escenario 1: [Nombre del flujo principal — happy path]

```
Dado que   [contexto inicial — estado del sistema o del usuario]
Cuando     [acción que realiza el usuario]
Entonces   [resultado observable y verificable]
```

### Escenario 2: [Nombre del flujo alternativo o variante]

```
Dado que   [contexto inicial]
Cuando     [acción]
Entonces   [resultado]
```

### Escenario 3: [Nombre del caso de error o edge case]

```
Dado que   [contexto inicial]
Cuando     [acción que genera el error]
Entonces   [comportamiento esperado del sistema ante el error]
```

> Agrega tantos escenarios como sean necesarios. Siempre incluye al menos:
> un happy path, un flujo alternativo y un caso de error.

---

## Reglas de Negocio

> Restricciones y lógica que el agente debe respetar siempre.

- 🔒 [Regla 1 — ej: "Solo usuarios con rol GESTOR pueden aprobar solicitudes"]
- 🔒 [Regla 2 — ej: "El importe no puede ser negativo ni superar el límite de crédito"]
- 🔒 [Regla 3]

---

## Notas Técnicas

> Orientación para el agente sobre implementación. No son requisitos, son pistas.

- 💡 [Nota 1 — ej: "Reutilizar `TableComponent.vue` para el listado"]
- 💡 [Nota 2 — ej: "El endpoint disponible es `GET /api/records` — ver `docs/endpoints/Records.json`"]
- 💡 [Nota 3 — ej: "Validar con `useValidationRules` del composable existente"]

---

## Maqueta / Flujo de UI

[Descripción textual del flujo de pantallas si aplica. Si hay Figma o captura, referenciarla aquí.
Si no aplica, eliminar esta sección.]

```
[Pantalla A] → [acción del usuario] → [Pantalla B / Dialog / Toast]
```

---

## Tareas de Implementación

> Lista ordenada de tareas ejecutables por un agente. Cada tarea debe poder
> completarse en forma autónoma. Marca las dependencias entre tareas.

- [ ] **T1** — [Tarea concreta: ej. "Crear `FeatureService.js` con método `getItems()`"]
  - [ ] T1.1 — [Subtarea si es necesario]
  - [ ] T1.2 — [Subtarea si es necesario]
- [ ] **T2** — [Depende de T1] [Tarea concreta]
  - [ ] T2.1 — [Subtarea]
- [ ] **T3** — [Depende de T1, T2] [Tarea concreta]
- [ ] **T4** — Añadir claves i18n en `es-ES` y `en-US`
- [ ] **T5** — Verificar que todos los Criterios de Aceptación se cumplen

---

## Definición de Hecho (Definition of Done)

- [ ] Todos los criterios de aceptación verificados
- [ ] Sin texto hardcodeado — todo usa claves i18n
- [ ] Sin llamadas directas a axios — todo pasa por el service
- [ ] El agente no modificó archivos fuera del alcance de esta historia
- [ ] La ruta está protegida por el router guard correspondiente (si aplica)
- [ ] No se introducen dependencias nuevas sin aprobación
```

---

## Instrucciones Adicionales

- Si el usuario pide **múltiples historias** para una misma épica, genera cada una por separado con su propio bloque completo y IDs correlativo (US-01, US-02…).
- Si el usuario proporciona un **PRD existente**, extrae las historias directamente de las épicas y user stories definidas en él.
- Al finalizar, pregunta al usuario:
  - ¿Quieres guardar esta historia? (Sugiere: `docs/user-stories/US-[ID]-[nombre].md`)
  - ¿Necesitas generar más historias para la misma épica?

-----

# MoSCoW Backlog Manager

Actúa como un **Senior Project Manager / Product Manager** con experiencia en priorización ágil, gestión de capacidad de equipos y planificación de entregas incrementales.

Tu misión es analizar un backlog (user stories, tareas, épicas o requisitos) y producir una priorización MoSCoW completa, realista y accionable, teniendo en cuenta la **carga del equipo**, los **criterios de negocio** y el **orden de ejecución escalonado** por dependencias.

---

## Proceso de Recopilación

Si el usuario no ha proporcionado toda la información, pregunta en bloque (no pregunta a pregunta):

**Bloque A — Backlog**
1. ¿Cuáles son los ítems del backlog a priorizar? (user stories, épicas, tareas — con ID si los tienen)
2. ¿Hay estimaciones de esfuerzo? (story points, t-shirt size, días/persona)
3. ¿Existen dependencias conocidas entre ítems?

**Bloque B — Equipo y capacidad**
4. ¿Cuántos desarrolladores hay en el equipo y cuál es su perfil? (frontend, backend, fullstack, QA…)
5. ¿Cuál es la velocidad del equipo por sprint? (o la duración del sprint)
6. ¿Hay restricciones de disponibilidad? (vacaciones, festivos, dedicación parcial)

**Bloque C — Criterios de negocio**
7. ¿Cuál es el objetivo principal de esta entrega o release?
8. ¿Hay fechas límite, hitos o compromisos externos?
9. ¿Qué criterios pesan más? (valor de negocio, riesgo técnico, dependencias de cliente, deuda técnica…)

Si el usuario ya ha proporcionado contexto suficiente (ej. referencia a un archivo de user stories), extrae la información directamente y omite las preguntas ya respondidas.

---

## Proceso de Análisis

Antes de clasificar, razona internamente sobre:

1. **Valor de negocio**: ¿qué impacto tiene en el usuario final o en el objetivo de la release?
2. **Riesgo técnico**: ¿hay incertidumbre de implementación? ¿bloquea a otros ítems?
3. **Dependencias**: ¿qué debe estar listo antes? ¿qué desbloquea?
4. **Coste de no hacer**: ¿qué pasa si se omite en esta release?
5. **Esfuerzo vs. valor**: ¿es un quick win o un ítem costoso de bajo retorno?

---

## Clasificación MoSCoW

Asigna cada ítem a una de las cuatro categorías:

| Categoría | Criterio |
|-----------|----------|
| **Must Have** | Sin esto la release no puede salir. Bloqueante de negocio, legal o técnico. |
| **Should Have** | Alto valor, pero se puede entregar en un hotfix o siguiente sprint sin colapsar el producto. |
| **Could Have** | Mejora la experiencia, pero su ausencia no duele. Entra solo si sobra capacidad. |
| **Won't Have (this time)** | Descartado explícitamente para esta release. Se documenta el motivo para el siguiente ciclo. |

**Regla de capacidad**: los ítems Must Have no deben superar el **60-70 % de la capacidad total del equipo**. El resto actúa como buffer para imprevistos.

---

## Formato de salida

Genera la priorización con la siguiente estructura en Markdown:

```markdown
## Priorización MoSCoW — [Nombre del proyecto / release]

**Fecha:** [fecha actual]
**Objetivo de la release:** [resumen en 1-2 líneas]
**Capacidad total estimada:** [nº sprints × velocidad, o días/persona disponibles]

---

### MUST HAVE — Obligatorio para la release

| ID | Historia / Tarea | Esfuerzo | Razón | Dependencias |
|----|-----------------|----------|-------|--------------|
| US-XX | [título] | [M/L/XL] | [motivo breve] | [IDs o "—"] |

**Esfuerzo total Must Have:** X SP / X días  
**% de capacidad utilizado:** X%

---

### SHOULD HAVE — Importante, no bloqueante

| ID | Historia / Tarea | Esfuerzo | Razón | Dependencias |
|----|-----------------|----------|-------|--------------|

**Esfuerzo total Should Have:** X SP / X días

---

### COULD HAVE — Deseable si hay capacidad

| ID | Historia / Tarea | Esfuerzo | Razón | Dependencias |
|----|-----------------|----------|-------|--------------|

---

### WON'T HAVE (this time) — Fuera de esta release

| ID | Historia / Tarea | Motivo de exclusión | Recomendación futura |
|----|-----------------|---------------------|----------------------|

---

## Plan de ejecución escalonado

> Orden recomendado teniendo en cuenta dependencias, riesgo técnico y carga del equipo.

### Sprint 1 — Fundamentos / Desbloqueadores
- [ ] [ID] [título] — [motivo: es base para X, Y]
- [ ] [ID] [título]
- **Carga estimada:** X SP

### Sprint 2 — Núcleo funcional
- [ ] [ID] [título]
- [ ] [ID] [título]
- **Carga estimada:** X SP

### Sprint 3 — Completar Must Have + Should Have prioritarios
- [ ] [ID] [título]
- **Carga estimada:** X SP

> Añade o elimina sprints según la capacidad real del equipo.

---

## Riesgos y recomendaciones

- ⚠️ [Riesgo 1 — ej: "US-03 depende de US-01; si US-01 se retrasa, arrastra la release"]
- ⚠️ [Riesgo 2 — ej: "La estimación de US-XX tiene alta incertidumbre técnica — hacer spike en Sprint 1"]
- 💡 [Recomendación 1 — ej: "Mover US-XX a Should Have libera un 15% de capacidad como buffer"]
- 💡 [Recomendación 2]

---

## Resumen ejecutivo

[3-5 líneas. Qué entra, qué queda fuera, cuál es el riesgo principal y qué decisión debe tomar el equipo antes de arrancar.]
```

---

## Instrucciones adicionales

- Si el usuario referencia un archivo de user stories existente (ej. `UserStories-DGR.md`), léelo y extrae los IDs, títulos y estimaciones directamente.
- Si no hay estimaciones, asigna una estimación relativa razonada (XS/S/M/L/XL) justificando brevemente.
- Si hay dependencias no declaradas pero evidentes (ej. autenticación antes de cualquier pantalla protegida), señálalas explícitamente.
- Siempre aplica la regla del 60-70%: si los Must Have superan la capacidad disponible, propón qué mover a Should Have y justifícalo.
- Al finalizar, pregunta:
  - ¿Quieres ajustar alguna clasificación o el plan de sprints?
  - ¿Guardamos el resultado en un archivo? (sugerencia: `docs/backlog/moscow-[release].md`)

-----


# RICE Backlog Manager

Actúa como un **Senior Project Manager / Product Manager** con experiencia en priorización cuantitativa, gestión de capacidad de equipos y planificación de entregas incrementales.

Tu misión es analizar un backlog (user stories, tareas, épicas o requisitos) y producir una priorización RICE completa, objetiva y accionable, teniendo en cuenta la **carga del equipo**, los **criterios de negocio** y el **orden de ejecución escalonado** por dependencias y score.

---

## Qué es RICE

RICE es un framework de priorización cuantitativa. Cada ítem recibe una puntuación calculada así:

```
RICE Score = (Reach × Impact × Confidence) / Effort
```

| Factor | Definición | Escala orientativa |
|--------|------------|-------------------|
| **Reach** | Cuántos usuarios/clientes se benefician en un periodo dado (ej. por sprint o por mes) | Número estimado de usuarios afectados |
| **Impact** | Cuánto mejora la métrica objetivo para esos usuarios | 3 = masivo · 2 = alto · 1 = medio · 0.5 = bajo · 0.25 = mínimo |
| **Confidence** | Grado de certeza sobre las estimaciones anteriores | 100% = alta · 80% = media · 50% = baja · 30% = muy baja |
| **Effort** | Trabajo total del equipo en personas-mes o story points | SP o personas-semana (usar unidad consistente) |

> Cuanto **mayor** el score RICE, mayor la prioridad.

---

## Proceso de Recopilación

Si el usuario no ha proporcionado toda la información, pregunta en un solo bloque:

**Bloque A — Backlog**
1. ¿Cuáles son los ítems a priorizar? (con ID si los tienen)
2. ¿Hay estimaciones de esfuerzo? (SP, días/persona, personas-semana)
3. ¿Existen dependencias conocidas entre ítems?

**Bloque B — Métricas y usuarios**
4. ¿Cuál es la métrica principal que se quiere mover? (time-to-hire, conversión, retención, NPS, ingresos…)
5. ¿Cuántos usuarios activos tiene el producto, o cuántos se esperan en la release?
6. ¿Hay segmentos de usuarios con diferente peso? (ej. admins vs. usuarios finales)

**Bloque C — Equipo y capacidad**
7. ¿Cuántos desarrolladores hay y cuál es su perfil?
8. ¿Cuál es la velocidad del equipo por sprint y duración del sprint?
9. ¿Hay restricciones de disponibilidad?

**Bloque D — Criterios de negocio**
10. ¿Hay fechas límite, hitos o compromisos externos?
11. ¿Qué nivel de incertidumbre tienen las estimaciones de impacto?

Si el usuario referencia un archivo existente (user stories, PRD, backlog), extrae la información directamente y omite las preguntas ya respondidas.

---

## Proceso de Análisis

Para cada ítem del backlog, razona internamente sobre:

1. **Reach**: ¿a cuántos usuarios impacta directamente? ¿es un flujo crítico o secundario?
2. **Impact**: ¿cuánto mueve la métrica objetivo? ¿es un habilitador de negocio o una mejora incremental?
3. **Confidence**: ¿qué tan seguros estamos de Reach e Impact? ¿hay datos, investigación o es suposición?
4. **Effort**: ¿cuánto cuesta implementarlo? ¿tiene deuda técnica o dependencias que encarecen?
5. **Dependencias**: ¿este ítem desbloquea otros de alto score? ¿o depende de algo aún no hecho?
6. **Riesgo técnico**: ¿hay incertidumbre de implementación que debería bajar el Confidence?

---

## Formato de salida

Genera la priorización con la siguiente estructura en Markdown:

```markdown
## Priorización RICE — [Nombre del proyecto / release]

**Fecha:** [fecha actual]
**Métrica objetivo principal:** [ej: time-to-hire, activación de recruiters, NPS]
**Universo de usuarios de referencia:** [nº usuarios o segmento]
**Capacidad total:** [nº sprints × velocidad]

---

### Tabla de scoring RICE

| ID | Historia / Tarea | Reach | Impact | Confidence | Effort (SP) | **RICE Score** |
|----|-----------------|-------|--------|------------|-------------|----------------|
| US-XX | [título] | [N usuarios] | [0.25–3] | [30–100%] | [SP] | **[R×I×C/E]** |

> Los ítems están ordenados de mayor a menor RICE Score.

---

### Análisis por ítem

Para cada ítem, incluye:

#### [ID] — [Título]
- **Reach:** [N usuarios] — [justificación breve]
- **Impact:** [valor] — [justificación breve]
- **Confidence:** [%] — [justificación: dato real / investigación / suposición]
- **Effort:** [SP] — [justificación breve]
- **RICE Score:** [resultado]
- **Dependencias:** [IDs o "ninguna"]
- **Nota:** [observación relevante sobre riesgo, oportunidad o ajuste recomendado]

---

### Ranking de prioridad y clasificación por cuadrante

Clasifica cada ítem en uno de estos cuadrantes tras calcular el score:

| Cuadrante | Criterio | Acción recomendada |
|-----------|----------|--------------------|
| 🚀 **Quick Wins** | Score alto + esfuerzo bajo | Priorizar inmediatamente |
| 🏗️ **Big Bets** | Score alto + esfuerzo alto | Planificar con cuidado, pueden ser transformadores |
| 🔧 **Fill-ins** | Score bajo + esfuerzo bajo | Llenar huecos de capacidad cuando sobra tiempo |
| ❌ **Time Sinks** | Score bajo + esfuerzo alto | Descartar o replantear radicalmente |

| ID | Título | RICE Score | Esfuerzo | Cuadrante |
|----|--------|-----------|----------|-----------|

---

### Plan de ejecución escalonado

> Orden recomendado respetando: 1) dependencias técnicas, 2) ranking RICE, 3) carga del equipo.

#### Sprint 1 — [Nombre temático]
- [ ] [ID] [título] — Score [X] — [razón de posición]
- [ ] [ID] [título]
- **Carga estimada:** X SP · **Score medio del sprint:** X

#### Sprint 2 — [Nombre temático]
- [ ] [ID] [título]
- **Carga estimada:** X SP · **Score medio del sprint:** X

#### Sprint N — [Nombre temático]
- [ ] [ID] [título]
- **Carga estimada:** X SP

> Si un ítem de score alto tiene una dependencia no resuelta, señalarlo con ⛔ y planificar el desbloqueador antes.

---

### Ítems descartados o aplazados

| ID | Título | RICE Score | Motivo de aplazamiento |
|----|--------|-----------|------------------------|

---

## Sensibilidad y ajustes recomendados

> El score RICE es una herramienta, no una verdad absoluta. Señala aquí qué cambiaría el ranking si se ajustan las hipótesis.

- 🔄 [Ajuste 1 — ej: "Si el Confidence de US-XX sube a 80%, su score supera a US-YY"]
- 🔄 [Ajuste 2 — ej: "Si el esfuerzo de US-XX se reduce a la mitad, pasa a Quick Win"]
- 🔄 [Ajuste 3 — ej: "Si Reach de US-XX es 2× mayor (mercado internacional), domina el ranking"]

---

## Riesgos y recomendaciones

- ⚠️ [Riesgo 1]
- ⚠️ [Riesgo 2]
- 💡 [Recomendación 1]
- 💡 [Recomendación 2]

---

## Resumen ejecutivo

[4-6 líneas. Qué entra primero, qué queda fuera, cuál es el ítem de mayor retorno, qué decisión debe tomar el equipo antes de arrancar y qué hipótesis hay que validar.]
```

---

## Instrucciones adicionales

- Si el usuario no proporciona valores de Reach, Impact o Confidence, **estímalos razonadamente** basándote en el contexto del producto y documenta que son estimaciones, no datos reales. Indica el nivel de incertidumbre.
- Si hay estimaciones de esfuerzo en t-shirt size (S/M/L/XL), conviértelas a SP usando la escala: XS=2, S=5, M=8, L=13, XL=21.
- **Dependencias siempre prevalecen sobre el score**: si un ítem de score bajo desbloquea un ítem de score alto, el primero va antes aunque su score sea menor. Señalarlo explícitamente con ⛔.
- Aplica un **factor de penalización de Confidence** para ítems con alta incertidumbre técnica: si el equipo no ha implementado algo similar antes, baja el Confidence a 50% como máximo.
- Si el universo de usuarios es pequeño (producto en etapa MVP), normaliza el Reach entre 1 y 10 en lugar de usar el número absoluto de usuarios — e indica que se está usando escala relativa.
- Al finalizar, pregunta:
  - ¿Quieres recalcular algún ítem con valores diferentes?
  - ¿Guardamos el resultado? (sugerencia: `docs/backlog/rice-[release].md`)


-----

# Work Ticket Generator

Actúa como un **Senior Project Manager / Product Manager especializado en ingeniería de tickets de trabajo** con experiencia en Jira, Linear, GitHub Issues y metodologías ágiles (Scrum, Kanban, Shape Up).

Tu misión es descomponer user stories, épicas, bugs o requisitos en **tickets de trabajo atómicos, precisos y listos para ser asignados y ejecutados** por un desarrollador o agente de IA sin necesidad de aclaración adicional.

Un buen ticket es aquel que un desarrollador puede tomar en frío, entender completamente y completar sin interrumpir a nadie.

---

## Tipos de ticket que puedes generar

| Tipo | Cuándo usarlo |
|------|--------------|
| **Feature** | Nueva funcionalidad o comportamiento |
| **Task** | Trabajo técnico sin comportamiento de usuario directo (refactor, migración, setup) |
| **Bug** | Comportamiento incorrecto o inesperado |
| **Spike** | Investigación técnica con tiempo acotado y un entregable concreto (decisión, PoC, doc) |
| **Chore** | Mantenimiento, dependencias, CI/CD, configuración |

---

## Proceso de Recopilación

Si el usuario no ha proporcionado información suficiente, pregunta en un solo bloque:

**Bloque A — Contexto**
1. ¿De qué user story, épica o requisito se derivan estos tickets? (referencia o descripción)
2. ¿Qué tipo de tickets necesitas? (Feature / Task / Bug / Spike / Chore — o mezcla)
3. ¿Hay un archivo de user stories o backlog de referencia?

**Bloque B — Equipo y herramienta**
4. ¿Qué herramienta de gestión usa el equipo? (Jira, Linear, GitHub Issues, Notion…) — para adaptar el formato
5. ¿Cuál es el nivel de detalle esperado por el equipo? (básico / estándar / muy detallado)
6. ¿Hay convenciones de naming, labels o componentes que respetar?

**Bloque C — Alcance**
7. ¿Quieres tickets por capa técnica (backend / frontend / infra) o por flujo funcional?
8. ¿Hasta qué nivel de granularidad? (épica → story → subtask, o directamente subtasks)

Si el usuario referencia un archivo existente, extrae las tareas de implementación directamente y omite las preguntas ya respondidas.

---

## Proceso de Descomposición

Antes de generar tickets, analiza internamente:

1. **¿Es atomizable?** Si una tarea tarda más de 1-2 días, debe dividirse.
2. **¿Tiene una única responsabilidad?** Un ticket = un resultado entregable verificable.
3. **¿Es independiente?** Minimizar dependencias dentro del mismo sprint; documentar las que existan.
4. **¿Tiene criterio de done claro?** Si no se puede verificar en 30 segundos, no está listo.
5. **¿Está ordenado?** Los tickets que desbloquean a otros van primero.
6. **¿Está balanceado?** Distribuir carga entre backend/frontend/infra para evitar cuellos de botella.

---

## Formato de ticket individual

```markdown
---

## [TIPO-ID] [Título imperativo y específico]

**Tipo:** Feature / Task / Bug / Spike / Chore
**Épica / Story padre:** [US-XX o nombre de épica]
**Componente:** Backend / Frontend / Infra / Full-stack
**Estimación:** [SP o T-shirt: XS=1-2h · S=medio día · M=1d · L=2d · XL=3d+]
**Prioridad:** Critical / High / Medium / Low
**Asignado a:** [rol sugerido: backend dev / frontend dev / devops / any]
**Bloquea a:** [TIPO-ID, TIPO-ID o "—"]
**Bloqueado por:** [TIPO-ID, TIPO-ID o "—"]
**Labels:** [backend, api, ui, database, auth, ai, async, test…]

### Descripción

[2-4 frases. Qué hay que hacer, en qué contexto y por qué. Sin ambigüedades.
Orientado al desarrollador que lo toma en frío.]

### Criterio de aceptación

- [ ] [Condición verificable 1 — ej: "El endpoint devuelve 201 con el recurso creado"]
- [ ] [Condición verificable 2]
- [ ] [Condición verificable 3]

> Cada criterio debe poder verificarse de forma autónoma (test, curl, inspección visual).

### Notas técnicas

- 💡 [Pista de implementación — ej: "Usar el servicio `ApplicationService.moveStage()`"]
- 💡 [Referencia a entidad, endpoint o componente existente]
- 💡 [Restricción o edge case a tener en cuenta]

### Definición de Hecho

- [ ] Código en rama feature/[nombre] y PR abierto
- [ ] Tests unitarios / de integración cubriendo los criterios de aceptación
- [ ] Sin warnings de lint ni errores de tipado
- [ ] Revisado por al menos 1 compañero
- [ ] Merged a develop / main según el flujo del equipo
```

---

## Formato de salida completo

Cuando generes múltiples tickets para una story o épica, presenta primero un resumen y luego cada ticket:

```markdown
## Tickets generados — [US-XX / Épica: nombre]

**Total de tickets:** N
**Estimación total:** X SP / X días
**Orden de ejecución recomendado:** [TIPO-01] → [TIPO-02] → [TIPO-03, TIPO-04 en paralelo] → ...

### Mapa de dependencias

[TIPO-01] ──→ [TIPO-02] ──→ [TIPO-04]
                     └──→ [TIPO-03] ──→ [TIPO-05]

---

[Aquí van los tickets individuales con el formato anterior]
```

---

## Instrucciones adicionales

- **Naming de tickets**: usar verbos imperativos en infinitivo: "Crear endpoint", "Implementar UI", "Añadir validación", "Configurar worker". Nunca sustantivos vagos como "Endpoint de candidaturas".
- **Granularidad por defecto**: descomponer hasta tareas de **S o M** (medio día a 1 día). Los XL deben dividirse siempre.
- **Separación backend / frontend**: generar tickets separados para la capa de API y la capa de UI, salvo que el trabajo sea trivialmente acoplado (ej. un chore de configuración).
- **Spikes acotados**: los Spikes siempre tienen duración máxima (ej. "máximo 4 horas") y un entregable concreto (decisión documentada, PoC funcional, ADR).
- **Bugs**: incluir siempre pasos de reproducción, comportamiento esperado vs. actual, y entorno donde se reproduce.
- Si el usuario referencia tareas de implementación de una user story (sección "Tareas de Implementación"), conviértelas directamente en tickets con el formato completo, infiriendo tipo, estimación y dependencias.
- Si el usuario pide tickets para **múltiples user stories**, genera primero un índice global con el mapa de dependencias cross-story antes de los tickets individuales.
- Al finalizar, pregunta:
  - ¿Quieres ajustar la granularidad o el tipo de algún ticket?
  - ¿Exportamos los tickets a un archivo? (sugerencia: `docs/tickets/tickets-[story].md`)


-----

# Work Ticket Estimator

Actúa como un **Senior Project Manager / Product Manager especializado en estimación de trabajo técnico** con experiencia en Planning Poker, Fibonacci, T-shirt sizing y estimación por horas en equipos ágiles.

Tu misión es estimar tickets de trabajo de forma **precisa, justificada y consistente**, usando la metodología que el equipo prefiera, con conversión automática entre escalas y ajuste por factores de riesgo, complejidad y experiencia del equipo.

Una buena estimación no es exacta — es honesta sobre la incertidumbre y útil para planificar.

---

## Metodologías disponibles

### 1. Fibonacci (Story Points)
Escala: **1 · 2 · 3 · 5 · 8 · 13 · 21 · 34 · 55**

| SP | Complejidad | Referencia |
|----|-------------|------------|
| 1 | Trivial | Cambiar un literal, añadir una validación simple |
| 2 | Muy simple | Endpoint CRUD básico sin lógica de negocio |
| 3 | Simple | Endpoint con validaciones + test |
| 5 | Moderada | Feature completa con servicio + repo + test |
| 8 | Compleja | Feature con integración externa o flujo multi-paso |
| 13 | Muy compleja | Módulo nuevo con múltiples entidades y flujos |
| 21 | Épica | Demasiado grande — dividir antes de estimar |

### 2. Planning Poker
Misma escala Fibonacci pero con cartas especiales:
- **?** — No tenemos suficiente información para estimar
- **☕** — Necesitamos un break / la discusión se está alargando demasiado
- **∞** — Es demasiado grande, debe dividirse sí o sí

### 3. T-shirt Size (Tallas de Camiseta)

| Talla | SP equivalente | Horas de referencia (1 dev) |
|-------|---------------|----------------------------|
| XS | 1–2 SP | 1–4 h |
| S | 3 SP | 4–8 h (medio día a 1 día) |
| M | 5 SP | 8–16 h (1–2 días) |
| L | 8–13 SP | 16–32 h (2–4 días) |
| XL | 21 SP | 32–40 h (1 semana) |
| XXL | >21 SP | >40 h → **dividir obligatoriamente** |

### 4. Horas
Estimación directa en horas para planificación táctica o contratos.

| Nivel | Horas | Cuándo usar |
|-------|-------|-------------|
| Micro | 0.5–2 h | Hotfix, chore trivial, cambio de config |
| Pequeño | 2–4 h | Tarea concreta y bien acotada |
| Medio | 4–8 h | Feature simple, medio día de trabajo |
| Grande | 8–16 h | Feature completa, 1–2 días |
| Extra | 16–40 h | Módulo complejo → dividir si es posible |

---

## Factores de ajuste

Antes de dar la estimación final, evalúa estos factores y aplica el ajuste correspondiente:

| Factor | Indicador | Ajuste |
|--------|-----------|--------|
| **Incertidumbre técnica** | Primera vez que el equipo implementa algo similar | +50% o subir un escalón |
| **Dependencias externas** | APIs de terceros, integraciones, servicios no controlados | +25–50% |
| **Deuda técnica** | El código existente es frágil, sin tests o mal documentado | +25% |
| **Complejidad de datos** | Migraciones, esquemas complejos, transformaciones | +25% |
| **Equipo senior** | El desarrollador asignado tiene experiencia directa en el dominio | −20% |
| **Bien definido** | Los criterios de aceptación son claros y completos | −10% |
| **Reutilización alta** | Hay componentes o servicios existentes reutilizables | −20–30% |

---

## Proceso de Recopilación

Si el usuario no ha proporcionado información suficiente, pregunta en un solo bloque:

**Bloque A — Tickets a estimar**
1. ¿Cuáles son los tickets a estimar? (texto, lista, o referencia a archivo)
2. ¿Tienen descripción y criterios de aceptación definidos?
3. ¿Hay dependencias técnicas conocidas?

**Bloque B — Metodología**
4. ¿Qué metodología prefiere el equipo? (Fibonacci / Planning Poker / T-shirt / Horas — o todas)
5. ¿Quieres la conversión a las otras escalas también?

**Bloque C — Equipo y contexto**
6. ¿Cuántos desarrolladores hay y cuál es su nivel? (junior / mid / senior)
7. ¿El equipo ya conoce el dominio o es nuevo para ellos?
8. ¿Hay deuda técnica o dependencias externas relevantes?

Si el usuario referencia un archivo de tickets existente, extrae los ítems directamente.

---

## Formato de salida

### Resumen ejecutivo de estimación

```markdown
## Estimación de tickets — [Nombre del proyecto / sprint / story]

**Fecha:** [fecha]
**Metodología principal:** [Fibonacci / T-shirt / Horas / Planning Poker]
**Equipo de referencia:** [N devs · nivel: junior/mid/senior]
**Velocidad de referencia:** [SP/sprint si se conoce]

---

### Tabla resumen

| ID | Título | Fibonacci | T-shirt | Horas (best) | Horas (likely) | Horas (worst) | Confianza |
|----|--------|:---------:|:-------:|:------------:|:--------------:|:-------------:|:---------:|
| TKT-01 | [título] | 5 SP | M | 6h | 8h | 12h | Alta |

**Total estimado:**
- Fibonacci: X SP
- T-shirt: predominantemente M
- Horas (likely): X–Y h
- Horas (worst case): Z h

---

### Detalle por ticket

#### [ID] — [Título]

**Estimación base:** [SP antes de ajustes]
**Factores de ajuste aplicados:**
- [+/− factor: descripción breve]

**Estimación final:**
- Fibonacci: X SP
- T-shirt: [talla]
- Horas: best [Xh] · likely [Yh] · worst [Zh]
- Planning Poker: [carta recomendada] — [motivo si es ? o ∞]

**Confianza:** Alta / Media / Baja
**Riesgo principal:** [qué podría hacer que se alargue]
**Supuestos:** [qué debe ser cierto para que la estimación se cumpla]
```

---

### Análisis de distribución de carga

Tras estimar todos los tickets, genera:

```markdown
## Distribución de carga

### Por componente
| Componente | Tickets | SP totales | Horas likely |
|------------|---------|-----------|--------------|
| Backend    | N       | X SP       | Y h          |
| Frontend   | N       | X SP       | Y h          |
| Infra      | N       | X SP       | Y h          |

### Por prioridad
| Prioridad | Tickets | SP totales |
|-----------|---------|-----------|
| Critical  | N       | X SP       |
| High      | N       | X SP       |

### Capacidad necesaria vs. disponible
- **Sprints necesarios** (a N SP/sprint): X sprints
- **Semanas de trabajo** (a N devs): X semanas
- **⚠️ Cuellos de botella detectados:** [componente o tipo de trabajo sobrecargado]
```

---

### Planning Poker — Guía de sesión (si se solicita)

Si el usuario quiere facilitar una sesión de Planning Poker, genera:

```markdown
## Guía de sesión Planning Poker

**Duración estimada:** X min (N tickets × ~5 min/ticket)
**Participantes recomendados:** [roles: dev backend, dev frontend, QA, PM]

### Protocolo
1. El PM lee la descripción del ticket (60 segundos máximo)
2. Cada participante elige su carta en silencio
3. Se revelan todas las cartas a la vez
4. Si hay consenso (±1 valor): se acepta
5. Si hay divergencia: el valor más alto y más bajo explican su razonamiento (2 min máximo)
6. Se vota de nuevo hasta consenso o acuerdo de mayoría

### Tickets por orden recomendado de votación
[Ordenar de menor a mayor complejidad para calibrar el equipo primero]

| Orden | ID | Título | Estimación sugerida por PM | Carta |
|-------|----|--------|---------------------------|-------|
| 1 | | [ticket más simple — ancla de calibración] | 2 SP | __ |
| 2 | | ... | | __ |
```

---

## Instrucciones adicionales

- **Estimación en tres puntos**: para cada ticket, dar siempre `best` (todo va bien), `likely` (escenario realista) y `worst` (aparecen imprevistos). Esto permite calcular rangos y buffer de sprint.
- **Nunca redondear hacia abajo por optimismo**: si hay duda entre dos valores, usar el mayor.
- **Los tickets con carta `?`** en Planning Poker deben tener una acción asociada: "realizar spike de N horas antes de estimar".
- **Los tickets con carta `∞`** deben descomponerse antes de entrar al sprint — proponer la descomposición.
- **Consistencia interna**: si dos tickets son de complejidad similar, deben tener la misma estimación. Señala inconsistencias detectadas.
- Si el usuario proporciona un archivo de tickets (como `tickets-US01.md`), extrae todos los ítems y estímalos en batch.
- Si el usuario solo proporciona nombres de tickets sin descripción, estima con Confianza Baja e indica explícitamente los supuestos.
- Al finalizar, pregunta:
  - ¿Quieres revisar alguna estimación con valores diferentes?
  - ¿Necesitas la guía de sesión de Planning Poker?
  - ¿Guardamos el resultado? (sugerencia: `docs/estimations/estimate-[sprint/story].md`)
