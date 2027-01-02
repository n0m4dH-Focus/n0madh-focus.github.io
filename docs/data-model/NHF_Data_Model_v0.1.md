# n0m4dH Focus (NHF)
## Data Model v0.1 — Modelo conceptual de datos

**Fecha:** 02/01/2027  
**Estado:** APROBADO (02/01/2027)  
**Referencias aprobadas:** Scope v0.4 y Architecture v0.2.  
**Ámbito:** NHF Basic y NHF Symbiotic.  
**Repositorio:** https://github.com/n0m4dH-Focus/n0madh-focus.github.io

## 1. Propósito

Definir las entidades, relaciones, estados e invariantes que permitirán a NHF conservar el contexto de trabajo, gestionar acciones y rutinas, interpretar voluntariamente metadatos de ejecución, y sostener la co-gestión ejecutiva consentida en Symbiotic.

Es un modelo conceptual: no selecciona SQL, NoSQL, Supabase, lenguaje, proveedor, topología, índices ni un esquema de almacenamiento físico. Los identificadores y atributos son propuestas lógicas para su validación. Los datos se mantienen bajo control de la usuaria y el modelo generativo no es fuente de verdad ni autoridad de escritura.

## 2. Principios y dominios

| Código | Dominio | Finalidad |
|---|---|---|
| D01 | Identity & Workspace | Identidad, espacio personal, perfil de producto y preferencias |
| D02 | Work & Focus | Áreas, proyectos, hitos, Stuff, acciones, dependencias y contexto |
| D03 | Self-Care | Acciones de cuidado y registros voluntarios de estado percibido |
| D04 | Routine & Support | Definiciones, ocurrencias, activadores, avisos y seguimiento |
| D05 | Analytics & Improvement | Metadatos de ejecución, hallazgos, propuestas y pruebas de mejora |
| D06 | Symbiotic Cooperation | Política, contexto autorizado, intervenciones contextuales y retroalimentación |
| D07 | Persistence, Sync & Governance | Operaciones, eventos, versiones, acceso, retención y auditoría mínima |

D01–D05 y D07 prestan capacidades comunes a Basic y Symbiotic. D06 es específico de Symbiotic y requiere habilitación explícita. Los metadatos sensibles de D03, D05 y D06 se someten a permisos por finalidad; su existencia no implica que deban compartirse con Intelligent Flow o con otro producto.

## 3. Modelo global de relaciones

```mermaid
erDiagram
    ACCOUNT ||--o{ WORKSPACE : owns
    WORKSPACE ||--|| PRODUCT_PROFILE : selects
    WORKSPACE ||--o{ AREA : organizes
    WORKSPACE ||--o{ PROJECT : organizes
    AREA o|--o{ PROJECT : groups
    PROJECT ||--o{ MILESTONE : defines
    WORKSPACE ||--o{ ACTION : owns
    PROJECT o|--o{ ACTION : groups
    MILESTONE o|--o{ ACTION : relates
    ACTION ||--o{ ACTION_DEPENDENCY : successor
    ACTION ||--o{ ACTION_DEPENDENCY : prerequisite
    WORKSPACE ||--o| CURRENT_FOCUS : selects
    ACTION ||--o{ FOCUS_CONTEXT : preserves
    ACTION o|--o| ROUTINE_OCCURRENCE : projects
    WORKSPACE ||--o{ ROUTINE : defines
    ROUTINE ||--o{ ROUTINE_OCCURRENCE : produces
    ROUTINE ||--o{ TRIGGER_RULE : configures
    ROUTINE_OCCURRENCE ||--o{ OCCURRENCE_RESPONSE : records
    ROUTINE_OCCURRENCE ||--o{ FOLLOWUP_RECORD : receives
    WORKSPACE ||--o{ PERCEIVED_STATE : records
    WORKSPACE ||--o{ CONSENT_RULE : authorizes
    WORKSPACE ||--o{ COOPERATION_POLICY : versions
    WORKSPACE ||--o{ COOPERATION_CONTEXT : records
    WORKSPACE ||--o{ EXECUTION_METADATA : records
    WORKSPACE ||--o{ ANALYTIC_FINDING : derives
    ANALYTIC_FINDING o|--o{ IMPROVEMENT_PROPOSAL : supports
    IMPROVEMENT_PROPOSAL ||--o{ IMPROVEMENT_TRIAL : evaluates
    WORKSPACE ||--o{ INTERVENTION_PROPOSAL : considers
    INTERVENTION_PROPOSAL ||--o| INTERVENTION : may_emit
    INTERVENTION ||--o{ INTERVENTION_RESPONSE : receives
    INTERVENTION ||--o{ DELIVERY_ATTEMPT : attempts
    WORKSPACE ||--o{ DOMAIN_EVENT : logs
```

La entidad WORKSPACE actúa como frontera lógica de propiedad. Las relaciones deberán verificar pertenencia al mismo espacio; un identificador facilitado por el cliente nunca basta para autorizar el acceso. El modelo no implica colaboración de equipos.

## 4. D01 — Identity & Workspace

| Entidad | Atributos conceptuales | Relaciones y reglas |
|---|---|---|
| Account | account_id, external_identity_ref, estado | Identidad local o referencia a proveedor autorizado. No replica contraseñas. |
| Workspace | workspace_id, owner_id, zona horaria, estado | Espacio personal, propietario único inicialmente. |
| ProductProfile | workspace_id, producto BASIC/SYMBIOTIC, version, selected_at, status | Elegir Symbiotic no equivale a habilitar automáticamente su marco de cooperación. |
| UserPreferences | idioma, opciones de interfaz, notificaciones, accesibilidad | Separadas de permisos de tratamiento y cooperación. |
| OperatingMode | workspace_id, modo BASE/REDUCED/MINIMAL, source, updated_at, version | Decisión explícita; una sugerencia de modo no modifica el estado. |
| ConsentRule | consent_id, finalidad, categorías de datos, permiso, ámbito, vigencia, versión | Granular, revisable, revocable; ausencia de permiso implica no usar los datos para esa finalidad. |

La eventual integración con n0m4dH Core se realiza a través de referencias de identidad y contratos de acceso. No se presupone que Core esté operativo ni que los datos NHF se compartan con otras webapps. Identidad, perfil de producto y consentimiento son conceptos distintos.

## 5. D02 — Work & Focus

| Entidad | Atributos conceptuales | Relaciones |
|---|---|---|
| Area | area_id, nombre, descripción, archive_status | Workspace 1:N Area |
| Project | project_id, area_id opcional, nombre, objetivo, status | Workspace 1:N Project |
| Milestone | milestone_id, project_id, nombre, condición de cierre | Project 1:N Milestone |
| Action | action_id, origin, project_id opcional, milestone_id opcional, título, descripción, next_step, columna, prioridad elegida, fecha opcional, version | Workspace 1:N Action |
| ActionDependency | predecessor_id, successor_id, tipo, condición | Action N:M Action; misma propiedad |
| Tag / ActionTag | tag_id, action_id, nombre | Etiquetas N:M; opcionales |
| CurrentFocus | workspace_id, selected_action_id, selected_at, version | 0..1 acción en ejecución seleccionada; varias candidatas TODAY |
| FocusContext | context_id, action_id, next_step, notas, saved_at, source | 0..N contextos de reanudación; sin seguimiento encubierto |
| ActionHistory | cambio, origen, timestamp, versión | Historial autorizado, no puntuación de productividad |

### 5.1. Origen y flujo

El atributo origin distingue PROJECT, STUFF, SELF_CARE y ROUTINE_PROJECTION. Una acción PROJECT requiere proyecto; un hito, si existe, debe pertenecer al mismo proyecto. Stuff no necesita proyecto. Self-Care no se convierte en proyecto que pueda cerrarse. Una proyección de rutina referencia una sola ocurrencia sin duplicar la verdad de su confirmación.

```mermaid
flowchart LR
    TOD[TO-DO] -->|seleccionar| T[TODAY]
    T -->|retirar| TOD
    T -->|obstáculo| B[BLOCKED]
    TOD -->|obstáculo| B
    B -->|revisar| TOD
    B -->|resolver y seleccionar| T
    T -->|confirmar| D[DONE]
    TOD -->|confirmar| D
    D -->|reabrir explícitamente| TOD
```

TODAY conserva contenido aunque cambie la fecha. Una condición no resuelta afecta disponibilidad efectiva pero no cambia por sí sola la columna. La separación entre columna, disponibilidad y foco evita considerar toda candidata como una obligación activa.

Las dependencias deben evitar ciclos de bloqueo y referencias cruzadas entre espacios. El cierre y la reapertura son operaciones explícitas y la historia conserva el contexto. Una acción archivada no se elimina silenciosamente ni continúa generando propuestas.

## 6. D03 — Self-Care

| Entidad | Atributos conceptuales | Reglas |
|---|---|---|
| SelfCareProfile | workspace_id, categorías de cuidado elegidas, preferencias | Dominio permanente; no condición de acceso al núcleo. |
| PerceivedState | state_id, reported_at, energía, ánimo, sobrecarga, capacidad percibida, source, consent_ref | Dimensiones opcionales; ausencia = desconocido. |
| SelfCareRecord | record_id, action_id u occurrence_id opcional, experiencia declarada, created_at, consent_ref | Registros voluntarios, corregibles y eliminables. |

Los registros son autorreportes funcionales, no medición fisiológica. Un estado antiguo no se considera necesariamente actual. Los rangos, escalas y vigencia se diseñarán y validarán posteriormente; no se asigna un índice clínico ni se deduce diagnóstico.

## 7. D04 — Routine & Support

```mermaid
erDiagram
    ROUTINE ||--o{ TRIGGER_RULE : defines
    ROUTINE ||--o{ ROUTINE_OCCURRENCE : generates
    TRIGGER_RULE o|--o{ ROUTINE_OCCURRENCE : triggers
    ROUTINE_OCCURRENCE ||--o{ OCCURRENCE_RESPONSE : receives
    ROUTINE_OCCURRENCE ||--o{ FOLLOWUP_RECORD : receives
    SUPPORT_POLICY ||--o{ INTERVENTION : bounds
    ROUTINE_OCCURRENCE o|--o{ INTERVENTION : relates
    INTERVENTION ||--o{ DELIVERY_ATTEMPT : attempts
    INTERVENTION ||--o{ INTERVENTION_RESPONSE : receives
    DAILY_REVIEW ||--o{ REVIEW_ITEM : references
```

| Entidad | Atributos conceptuales | Función |
|---|---|---|
| Routine | routine_id, categoría, nombre, definición, status, version | Patrón reutilizable. |
| TriggerRule | trigger_id, routine_id, tipo TIME/RECURRENCE/EVENT/RELATIVE, condición, zona horaria, enabled, version | Activador configurado por usuaria; eventos confirmados, no supuestos. |
| RoutineOccurrence | occurrence_id, routine_id, trigger_version, contexto/instante, idempotency_key, outcome, version | Instancia independiente de cada rutina. |
| OccurrenceResponse | response_id, occurrence_id, declared_outcome, reported_at, supersedes_ref | Respuestas individuales y correcciones. |
| FollowupRecord | followup_id, occurrence_id, pregunta/versión, respuesta, source, consent_ref | Seguimiento voluntario; preguntas condicionadas al resultado. |
| SupportPolicy | policy_id, rutinas/ámbitos elegibles, estilo máximo, horarios, límites, pause/revocation, version | Active Support común, configurable. |
| Intervention | intervention_id, origin BASIC_RULE/SYMBIOTIC_PROPOSAL, occurrence_id opcional, proposal_id opcional, policy_version, audience, type, status, expiry | Comunicación autorizada; no acción realizada. |
| DeliveryAttempt | attempt_id, intervention_id, channel, attempted_at, transport_status | Intento técnico; no prueba de lectura ni ejecución. |
| InterventionResponse | response_id, intervention_id, accept/decline/postpone/omit, feedback, source, recorded_at | Retroalimentación explícita, no confirmación implícita de acción. |
| DailyReview | review_id, local_date, zone, status, optional_note | Revisión voluntaria sin vaciar TODAY. |
| ReviewItem | review_id, action_id u occurrence_id, reference | Referencia a registros, no copia autoritativa del resultado. |

### 7.1. Tres dimensiones independientes

| Dimensión | Estados conceptuales |
|---|---|
| Resultado de ocurrencia | NO_CONFIRMADO, CONFIRMADO, NO_REALIZADO_DECLARADO, NO_RECUERDO |
| Seguimiento | PENDIENTE, COMPLETADO, OMITIDO, CANCELADO |
| Comunicación | PROPUESTA, AUTORIZADA, ENCOLADA, EMITIDA, CANCELADA, EXPIRADA, RECHAZADA |

El resultado no confirmado no significa que la acción no haya ocurrido. NO_RECUERDO es una incertidumbre explícita, diferenciada de ausencia de respuesta. Una confirmación puede corregirse de forma trazable. Los estados de transporte son independientes del resultado real.

En medicación, cada toma tiene ocurrencia y resultado propio. Confirmar desayuno, otra toma o entrega de un aviso no confirma la toma. El modelo no contiene un motor de dosificación ni genera recomendaciones de cambio de pauta o repetición de tomas inciertas.

### 7.2. Recurrencia

La identidad lógica de la ocurrencia deriva de la rutina y la instancia esperada (evento confirmado o franja nominal). Los reintentos, distintos dispositivos y avisos posteriores no deben generar otra ocurrencia equivalente. Versionar reglas no debe duplicar ocurrencias existentes. El detalle de la clave de unicidad y resolución de cambios de huso, horario de verano y recurrencia se concretará en el modelo lógico.

## 8. D05 — Analytics & Improvement

| Entidad | Atributos conceptuales | Función |
|---|---|---|
| ExecutionMetadata | metadata_id, action_id u occurrence_id, tipo, valor, source, recorded_at, consent_ref | Inicio, pausa, contexto, modo, obstáculos, experiencia voluntaria. |
| AnalyticFinding | finding_id, ámbito REGULATION/EXECUTION/COOPERATION, periodo, coverage, descripción, limitaciones, input_refs, computed_at, status | Hallazgo descriptivo, no causalidad ni puntuación clínica. |
| ImprovementProposal | proposal_id, finding_id opcional, target, propuesta, rationale, limitaciones, revisión, expiry, status | Cambio sugerido, no ejecutado. |
| ImprovementTrial | trial_id, proposal_id, user_confirmation, baseline_ref opcional, ajuste elegido, periodo, status | Prueba voluntaria, reversible cuando sea aplicable. |
| TrialFeedback | feedback_id, trial_id, perceived_utility, fricción, regulación, notas opcionales | Valora utilidad según criterios personales. |

```mermaid
flowchart LR
    A[Acciones y rutinas] --> M[Metadatos permitidos]
    S[Estado percibido] --> M
    M --> F[Regulation y Execution Analytics]
    F --> P[Propuesta de mejora]
    P --> U[Decisión de la usuaria]
    U -->|Acepta| T[Prueba voluntaria]
    U -->|Rechaza / aplaza| X[Sin cambio]
    T --> V[Valoración voluntaria]
    V --> M
```

Los metadatos distinguibles por procedencia (evento registrado, declaración, inferencia) no pueden sustituir la experiencia real. Una duración entre inicio y pausa no equivale al tiempo de trabajo efectivo. La recopilación no utiliza vigilancia del dispositivo ni seguimiento encubierto. El acceso a los datos originales se limita por finalidad; corregir, eliminar o retirar permisos obliga a invalidar o recalcular las derivaciones afectadas. No se deben incluir datos de otras usuarias en el aprendizaje individual.

## 9. D06 — Symbiotic Cooperation

```mermaid
erDiagram
    PRODUCT_PROFILE ||--o{ COOPERATION_POLICY : configures
    COOPERATION_POLICY ||--o{ COOPERATION_RULE : contains
    WORKSPACE ||--o{ COOPERATION_CONTEXT : owns
    WORKSPACE ||--o{ COOPERATION_OPPORTUNITY : receives
    COOPERATION_OPPORTUNITY ||--o{ INTERVENTION_PROPOSAL : suggests
    COOPERATION_POLICY ||--o{ INTERVENTION_PROPOSAL : constrains
    INTERVENTION_PROPOSAL ||--o| INTERVENTION : permits
    INTERVENTION ||--o{ INTERVENTION_RESPONSE : receives
```

| Entidad | Atributos conceptuales | Función |
|---|---|---|
| CooperationPolicy | policy_id, workspace_id, version, status DISABLED/ACTIVE/PAUSED/REVOKED, allowed_scope, effective_at, consent_refs | Marco explícito de co-gestión; inactivo por defecto. |
| CooperationRule | rule_id, policy_version, ámbito, eventos, finalidad, acceso a datos, estilo permitido, frecuencia, ventana temporal, canales | Habilitación granular de tipos de intervención. |
| CooperationContext | context_id, tipo, contenido mínimo, fuente, actual_at, expires_at, purpose, consent_ref | Preferencias, objetivos, compromisos, contexto y hechos voluntarios. |
| CooperationOpportunity | opportunity_id, event_id, ámbito, created_at, expires_at, eligibility | Oportunidad real; no observación continua. |
| InterventionProposal | proposal_id, opportunity_id, policy_version, type, text, constraints, evidence_refs, uncertainty, expires_at, validation_status | Salida no confiable del modelo hasta validación determinista. |
| CooperationFeedback | feedback_id, intervention_id, utilidad, intrusión, efecto percibido, source, consent_ref | Aprendizaje adaptativo, no otorgamiento automático de permisos. |

### 9.1. Tipos y autoridad

Tipos propuestos: ACTIVATION, REGULATION, REORIENTATION, CONTINUITY, REINFORCEMENT, CHECK_IN, ABSTAIN. Sólo una propuesta validada y vigente puede producir intervención; ABSTAIN o ausencia de propuesta no emite mensaje.

La versión de política asociada a la propuesta permite detectar obsolescencia. Al emitir, Intervention Gateway revalida ámbito, finalidad, destinataria, contexto permitido, límites de frecuencia, silencios, estilo, negativa, expiración y política vigente. La revocación cancela intervenciones futuras afectadas y pendientes no emitidas. Una comunicación emitida no puede deshacerse, pero se detiene el seguimiento posterior.

La respuesta de la usuaria puede autorizar una operación concreta por Flow Engine; no equivale a consentir otras operaciones, más frecuencia o mayor firmeza. La aceptación de una intervención tampoco implica realización. No se atribuye al modelo acceso al sistema límbico, consciencia o conocimiento de datos no declarados.

### 9.2. Ejemplo de instancia (ficticio)

| Entidad | Ejemplo |
|---|---|
| CooperationOpportunity | Transición de trabajo registrada y autorización de comprobación vigente |
| InterventionProposal | CHECK_IN: «¿Cómo está tu nivel de activación?» |
| InterventionResponse | «Estoy hiperactivada y necesito una pausa» (declaración voluntaria) |
| PerceivedState | Registro opcional con procedencia autodeclarada |
| InterventionProposal | REGULATION: «Guardemos el contexto y hagamos una pausa» |
| InterventionResponse | Acepta, aplaza o rechaza |
| FocusContext | Guardado sólo por operación confirmada |
| CooperationFeedback | Valoración opcional tras la pausa |

Basic no requiere entidades activas de cooperación. Al pasar de Symbiotic a Basic se inhabilita la política de cooperación; los datos comunes se conservan y la usuaria puede gestionar el contexto específico, incluida eliminación. Volver a Symbiotic exige habilitación expresa.

## 10. D07 — Persistence, Sync & Governance

| Entidad | Atributos conceptuales | Finalidad |
|---|---|---|
| OperationRequest | operation_id, actor_ref, workspace_id, target_ref, expected_version, idempotency_key, parameters | Solicitud de cambio validable, no ejecutada por IA. |
| OperationResult | operation_id, status, applied_version, reason_code, timestamp | Confirmación autoritativa, rechazo o conflicto. |
| DomainEvent | event_id, workspace_id, entity_ref, event_type, entity_version, correlation_id, occurred_at | Hecho registrado; no orden. |
| SyncCheckpoint | device_ref pseudónimo, workspace_id, version/cursor, sync_status | Continuidad entre dispositivos y detección de conflictos. |
| PrivacyRequest | request_id, finalidad export/correct/delete/withdraw, scope, status | Gestión del ciclo de vida de datos. |
| AuditRecord | actor_ref, operation_id, object_ref, result, timestamp | Evidencia mínima de operaciones sensibles; sin contenidos privados por defecto. |

Se distingue el dato operativo de la telemetría técnica, del dato de análisis y del contexto de cooperación. El ciclo de vida de la auditoría deberá permitir minimización y retención limitada; un historial no justifica guardar indefinidamente datos sensibles ni recrearlos tras un borrado.

## 11. Invariantes de datos y aceptación

| ID | Invariante |
|---|---|
| INV-01 | Toda entidad personal pertenece a un workspace autorizado. Las relaciones no atraviesan usuarias. |
| INV-02 | TODAY no se reinicia por fecha ni por cambio de modo. |
| INV-03 | Un foco actual no elimina candidatas ni presume avance. |
| INV-04 | Las ocurrencias y respuestas de una rutina son independientes. No hay duplicación por reintento. |
| INV-05 | Comunicar, entregar o abrir un aviso no confirma una acción. |
| INV-06 | Los datos ausentes son desconocidos; no se interpretan negativamente. |
| INV-07 | La IA sólo propone. Todo cambio autoritativo atraviesa operaciones validadas. |
| INV-08 | Symbiotic requiere perfil elegido y consentimiento activo; la política versionada limita cada intervención. |
| INV-09 | Pausa, rechazo y revocación invalidan emisiones pendientes afectadas. |
| INV-10 | La adaptación de cooperacion no concede automáticamente permisos ni amplía la firmeza. |
| INV-11 | Una corrección/retiro de metadatos invalida derivaciones afectadas; no se reutilizan datos revocados. |
| INV-12 | Sin IA o sin permiso para Analytics, el núcleo y los avisos convencionales aún autorizados siguen operativos. |
| INV-13 | Los cambios concurrentes se detectan; no se sobrescriben silenciosamente confirmaciones divergentes ni políticas. |
| INV-14 | El cierre diario no altera por sí solo el flujo, las confirmaciones ni el foco. |

Se validarán con casos de prueba de dominio, privacidad, aislamiento, recurrencia, reintentos, concurrencia, datos ausentes, revocación durante la cola de envío, correcciones y transición de producto. No se han ejecutado pruebas.

## 12. Inventario preliminar de activos

Identificación inicial para Threat Modeling, no evaluación definitiva de criticidad ni afirmación de controles implementados. Los niveles se proponen por impacto potencial sobre confidencialidad (C), integridad (I), disponibilidad (D) y autonomía (A).

| ID | Activo | Dominio | Impacto principal / prioridad preliminar |
|---|---|---|---|
| AST-01 | Identidad y sesiones | D01 | C/I — alta |
| AST-02 | Workspace, proyectos, acciones, foco y contexto | D02 | C/I/D — alta |
| AST-03 | Estado percibido y registros de cuidado/medicación | D03/D04 | C/I — muy alta |
| AST-04 | Rutinas, ocurrencias y confirmaciones | D04 | I/D — alta; privacidad sensible |
| AST-05 | Políticas de apoyo y consentimiento | D01/D04/D06 | I/A — muy alta |
| AST-06 | Metadatos y hallazgos analíticos | D05 | C/I/A — alta; inferencias potencialmente sensibles |
| AST-07 | Contexto individualizado Symbiotic | D06 | C/I/A — muy alta |
| AST-08 | Propuestas, intervenciones y respuestas | D04/D06 | I/A — muy alta |
| AST-09 | Flow Engine y reglas de autorización | D07 | I/D/A — muy alta |
| AST-10 | Intelligent Flow API y configuración de validación | D05/D06 | I/C/A — alta |
| AST-11 | Persistencia, sincronización y recuperación | D07 | C/I/D — muy alta |
| AST-12 | Tokens, credenciales y canales de notificación | D07 | C/I — muy alta |
| AST-13 | Historial mínimo y eventos operativos | D07 | C/I — alta |
| AST-14 | Registros de exportación, eliminación y revocación | D07 | I/A — alta |

Se revisará la clasificación una vez definidos los criterios de impacto, proveedor, despliegue y flujos reales. La clasificación interna no equivale a certificación ni determina por sí sola un riesgo legal.

## 13. Inventario preliminar de flujos

| ID | Origen → destino | Datos / finalidad | Frontera arquitectónica |
|---|---|---|---|
| DF-01 | Navegador → interfaz de operaciones | Autenticación, comandos y versiones | TB-01 |
| DF-02 | Flow Engine → persistencia | Entidades y resultados autorizados | TB-02 |
| DF-03 | Persistencia → dashboard | Vistas del workspace y foco | TB-01/02 |
| DF-04 | Self-Care → registro/consulta autorizada | Estado percibido, rutinas sensibles | TB-03 |
| DF-05 | Registros permitidos → Analytics | Metadatos minimizados, procedencia y cobertura | TB-03/04 |
| DF-06 | Flow Engine/Analytics → Intelligent Flow | Contexto filtrado, recomendaciones | TB-04 |
| DF-07 | Intelligent Flow ↔ proveedor opcional | Entrada mínima, salida no confiable | TB-05 |
| DF-08 | Routine Assistant/Coordinator → Gateway → canal | Aviso, política, destinataria, deduplicación | TB-06/10 |
| DF-09 | Usuaria → Flow Engine | Respuestas, confirmaciones, rechazo y revocación | TB-01/02 |
| DF-10 | Dispositivo ↔ sincronización | Operaciones versionadas, conflictos | TB-07 |
| DF-11 | NHF ↔ n0m4dH Core (futuro) | Identidad, permisos y sincronización aprobada | TB-08 |
| DF-12 | Núcleo → Cooperation Context/Coordinator | Oportunidad autorizada, contexto mínimo | TB-09 |
| DF-13 | Propuesta → Intervention Gateway | Tipo, límites, evidencia, versión y caducidad | TB-10 |
| DF-14 | Privacidad → almacenamiento/Analytics/contexto | Corrección, exportación, eliminación, revocación | TB-02/03/04/09 |

```mermaid
flowchart TB
    U[Usuaria / dispositivo] -->|DF-01, DF-09| F[Flow Engine]
    F <-->|DF-02, DF-03| P[(Datos personales)]
    F --> S[Self-Care y rutinas]
    S -->|DF-04| P
    P -->|DF-05| A[Analytics]
    A -->|DF-06| I[Intelligent Flow]
    F -->|DF-06| I
    I <-->|DF-07| M[Proveedor opcional]
    F -->|DF-12| C[Cooperation Coordinator]
    I -->|DF-13| G[Intervention Gateway]
    C --> G
    S --> G
    G -->|DF-08| U
    U <-->|DF-10| Y[Sync]
    Y <--> F
    F <-.->|DF-11 futuro| N[n0m4dH Core]
    U -->|DF-14| F
```

El DFD es lógico y preliminar; las flechas de lectura no otorgan acceso directo a la persistencia desde el cliente o el modelo. El inventario se revisará en Threat Modeling con zonas de confianza, actores, almacenes, permisos y protocolos reales.

## 14. Decisiones abiertas y siguiente paso

- Dominios, entidades, cardinalidades, estados y reglas de origen de acciones: validados el 02/01/2027.
- Definir estructura lógica y constraints de pertenencia, idempotencia, integridad, políticas versionadas y retención.
- Validar acceso a datos sensibles por finalidad y fuentes de inferencia.
- Revisar criterios y criticidad de activos, DFD, trust boundaries y amenazas.
- Desarrollar estrategia segura de sincronización, recuperación y notificaciones.
- Evaluar opciones de tecnología y relación con n0m4dH Core tras el diseño de seguridad.

**Siguiente movimiento:** elaborar el inventario formal de activos, DFD y Threat Modeling, usando los inventarios preliminares de los apartados 12 y 13 como punto de partida. No se ha comenzado la implementación.
