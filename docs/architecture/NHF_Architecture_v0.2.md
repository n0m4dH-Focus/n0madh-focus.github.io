# n0m4dH Focus (NHF)
## Neurodivergent-friendly Project Management
### Architecture v0.2 — Arquitectura funcional y lógica

**Fecha:** 31/12/2026  
**Estado:** APROBADO (02/01/2027)  
**Referencia:** [Scope v0.4 — aprobado](../scope/NHF_Scope_v0.4.md)  
**Versión anterior:** Architecture v0.1 (borrador revisado)  
**Base histórica:** [Scope v0.3](https://github.com/n0m4dH-Focus/n0madh-focus.github.io/blob/main/docs/scope/NHF_Scope_v0.3.md)

## 1. Propósito y límites

Este documento materializa el Scope v0.4 aprobado en un diseño funcional: qué componentes existen, qué responsabilidades tienen, cómo colaboran y quién tiene autoridad sobre los datos y las decisiones. Conserva los requisitos aprobados del v0.3 y desarrolla las ampliaciones del v0.4.

NHF es un sistema personal de gestión y apoyo a funciones ejecutivas con dos líneas: NHF Basic (gestión convencional) y NHF Symbiotic (co-gestión ejecutiva humano-IA voluntaria, prioritariamente para personas divergentes). Ambas comparten un núcleo funcional; no corresponden a niveles de suscripción. La co-gestión emplea iniciativa comunicativa acotada de la IA, no autoridad sobre la persona ni ejecución autónoma de decisiones. Su finalidad es reducir la fricción entre intención y ejecución, adaptar el apoyo a la capacidad operativa percibida y facilitar la continuidad, no maximizar el rendimiento ni medir clínicamente el estado de la persona.

La regulación es transversal. Self-Care influye sobre la selección y presentación de acciones, pero no sustituye la decisión de la usuaria. La relación entre regulación percibida y capacidad de actuación se utiliza como hipótesis de adaptación, no como una determinación fisiológica.

La arquitectura es lógica, no una arquitectura física de despliegue. No se seleccionan todavía frameworks, bases de datos, proveedores de IA, mecanismos de notificación ni infraestructura. Se propone comenzar con un núcleo modular cohesionado, con interfaces explícitas, sin imponer microservicios ni distribuciones prematuras. La evolución hacia componentes desplegados de forma independiente queda abierta.

## 2. Principios de arquitectura

1. **User in Control:** la usuaria decide, corrige, confirma, rechaza y revoca.
2. **Self-Care First:** el cuidado y la regulación forman parte del funcionamiento ordinario.
3. **Deterministic Core:** las operaciones y reglas esenciales son verificables y no dependen de IA.
4. **Advisory Intelligence:** la inteligencia propone; no adquiere autoridad para ejecutar.
5. **Graceful Degradation:** perder una capacidad auxiliar no debe destruir el trabajo ni impedir utilizar las restantes.
6. **Privacy & Security by Design:** permisos mínimos, aislamiento, límites de confianza y protección específica de registros sensibles.
7. **Cognitive Accessibility:** reducir demanda ejecutiva y ruido sin ocultar el control a la usuaria.
8. **Continuity:** conservar contexto, historial y resultados al cambiar de foco, dispositivo, modo o día.
9. **Consent-Based Assistance:** la firmeza y frecuencia de Active Support se eligen y revocan.
10. **Non-punitive Feedback:** no convertir tendencias, tiempos o acciones pendientes en calificaciones o juicios personales.
11. **Adaptive Execution:** analizar metadatos de rutinas y acciones para identificar oportunidades de mejora, proponer un cambio concreto, permitir probarlo voluntariamente y recoger su utilidad, sin convertir la observación en vigilancia ni la propuesta en obligación.
12. **Executive Symbiosis:** complementar capacidades mediante co-gestión voluntaria; reconocer a la persona como autoridad efectiva y permitir iniciativa comunicativa contextual únicamente bajo un marco explícito y revocable.
13. **Product Independence:** Basic debe seguir siendo plenamente utilizable sin Symbiotic; no exigir diagnóstico, IA, monitorización ni adhesión relacional para utilizar el núcleo.
14. **Regulation before Demand:** una intervención puede impulsar, detener, reorientar, reconocer avances o abstenerse; nunca se optimiza la ejecución a costa de la autonomía o la regulación.

## 3. Visión global

```mermaid
flowchart TB
    U[Usuaria] --> UI[Dashboard y espacios]
    UI --> PP[Perfil de producto y preferencias]
    PP --> B[Basic: apoyo convencional]
    PP --> S[Symbiotic: co-gestión voluntaria]
    UI --> GW[Interfaz de operaciones]
    UI --> Q[Consultas y vistas]
    GW --> FE[Flow Engine: núcleo determinista]
    FE --> W[Workspace · Dynamic Focus · Self-Care]
    FE --> RA[Routine Assistant]
    RA --> CT[Contextual Triggers]
    CT --> AS[Active Support: reglas autorizadas]
    FE --> DS[(Persistencia e historial)]
    DS --> Q
    DS --> AN[Regulation y Execution Analytics]
    AN --> Q
    FE --> CP[Contexto filtrado y autorizado]
    AN --> CP
    CP --> IF[Intelligent Flow: recomendaciones]
    IF --> IA[Intelligent Flow API / inferencia opcional]
    IA --> IF
    IF --> VAL[Validación de propuestas]
    VAL --> UI
    S --> PF[Symbiotic Framework: política de cooperación]
    PF --> CO[Cooperation Coordinator]
    CP --> MC[Contexto de cooperación permitido]
    MC --> CO
    CT --> CO
    CO --> IF
    VAL --> CO
    AS --> G[Intervention Gateway: autorización vigente]
    CO --> G
    PF --> G
    G --> N[Canal de comunicación y notificación]
    N --> U
```

El camino de una modificación del estado atraviesa siempre la interfaz de operaciones y Flow Engine. Las recomendaciones retornan como propuestas y sólo pueden materializarse mediante operaciones autorizadas. El modelo generativo no dispone de acceso directo a la persistencia ni a los canales de emisión.

Basic conserva el apoyo programado y las recomendaciones solicitadas o explícitamente configuradas. En Symbiotic, el coordinador puede solicitar propuestas de intervención según eventos reales y contexto autorizado. Un control determinista de emisión verifica consentimiento y límites actuales, también antes de entregar avisos pendientes. En ausencia de autorización o contexto suficiente, no se emite una intervención no permitida.

Los componentes son módulos lógicos, no servicios físicos obligatorios. Se propone un núcleo modular común y políticas de producto separadas. Un modo operativo Base/Reducido/Mínimo no equivale a elegir Basic/Symbiotic, ni a conceder autorización para una intervención.

## 4. Capas y límites de responsabilidad

| Capa | Responsabilidad | No debe hacer |
|---|---|---|
| Presentation Layer | Dashboard, espacios, formularios, confirmaciones, accesibilidad y visualización | Aplicar reglas autoritativas de negocio o tratar una sugerencia como autorización |
| Application Layer | Operaciones, consultas, coordinación, control de acceso y validación de entradas | Convertir resultados de IA en cambios automáticos |
| Domain Layer / Flow Engine | Reglas de negocio, acciones, dependencias, Self-Care, rutinas, modo, consentimiento y transiciones | Depender de un servicio generativo para funcionar |
| Intelligence Layer | Evaluación contextual, recomendaciones, FSD adaptativo, explicación, propuestas de asistencia | Escribir directamente en los registros de dominio ni adquirir credenciales de ejecución |
| Cooperation Layer (Symbiotic) | Orquestación de oportunidades de intervención, contexto individualizado y política de co-gestión | Habilitar permisos por inferencia, diagnosticar, ejecutar cambios sin la usuaria o emitir fuera de la política |
| Infrastructure Layer | Persistencia, sincronización, transporte, programación, entrega y observabilidad | Definir el comportamiento personal o el significado de los estados |

Las consultas de lectura producen vistas específicas para una usuaria. El flujo de escritura es explícito, autenticado y autorizado. Una respuesta generativa carece de autoridad por sí misma.

## 5. Componentes funcionales propuestos

Los identificadores son provisionales y facilitan la futura trazabilidad con activos, amenazas, pruebas y decisiones.

| ID | Componente | Responsabilidad principal |
|---|---|---|
| NHF-F01 | Dashboard | Espacio operativo y vistas adaptadas al estado |
| NHF-F02 | Workspace Management | Áreas, proyectos, hitos, Stuff, acciones y dependencias |
| NHF-F03 | Dynamic Focus | Selección, alternancia, punto de reanudación y columnas |
| NHF-F04 | Self-Care | Cuidados prioritarios y regulación percibida |
| NHF-F05 | Routine Assistant | Definición y seguimiento de rutinas y ocurrencias |
| NHF-F06 | Contextual Triggers | Programación horaria y activación por eventos confirmados |
| NHF-F07 | Active Support (EAA) | Impulso ejecutivo con intensidad y límites consentidos |
| NHF-F08 | Routine Follow-up / Daily Review | Seguimiento posterior y cierre diario |
| NHF-F09 | Regulation Analytics | Tendencias basadas en registros voluntarios |
| NHF-F10 | Flow Engine | Reglas, autorización, estado autoritativo y coordinación |
| NHF-F11 | Intelligent Flow | Recomendaciones adaptativas no autoritativas |
| NHF-F12 | Focus Stagnation Detection | Posibles bloqueos y alternativas de actuación |
| NHF-F13 | Intelligent Flow API | Contrato de inteligencia desacoplado de la inferencia |
| NHF-F14 | Persistence & Sync | Persistencia, historial, multidispositivo y recuperación |
| NHF-F15 | Personal Settings & Access | Identidad, aislamiento, modos, privacidad y consentimientos |
| NHF-F16 | Notification Gateway | Entrega acotada de avisos y registro técnico de intentos |
| NHF-F17 | Execution Analytics | Analizar metadatos de ejecución de acciones y rutinas para identificar oportunidades de mejora |
| NHF-F18 | Product Profile & Cooperation Policy | Diferenciar líneas, configurar consentimiento y ámbitos, pausa y revocación |
| NHF-F19 | Symbiotic Cooperation Coordinator | Gestionar oportunidades reales, solicitar y validar propuestas de intervención contextual |
| NHF-F20 | Cooperation Context | Mantener información individualizada autorizada, procedencia, vigencia y memoria revisable |
| NHF-F21 | Intervention Gateway | Verificar determinísticamente elegibilidad, límites y política antes de emitir por un canal autorizado |

## 6. Presentation Layer

### 6.1 Dashboard

Propuesta de distribución funcional, no de diseño visual definitivo:

```text
┌──────────────────────────────────────────────────────────┐
│ Self-Care · estado percibido · modo · apoyo configurable  │
├─────────────────────────────────┬────────────────────────┤
│ Active focus                    │ Routine Assistant      │
│ siguiente movimiento / retomar  │ avisos y seguimiento   │
├─────────────┬─────────────┬─────┴─────────┬──────────────┤
│ TODAY       │ TO-DO       │ BLOCKED       │ DONE         │
├─────────────┴─────────────┴───────────────┴──────────────┤
│ Áreas / proyectos / Stuff · Self-Care · Analytics        │
└──────────────────────────────────────────────────────────┘
```

En pantallas pequeñas, se utilizarán vistas o secciones accesibles sin forzar cuatro columnas estrechas. La prioridad es identificar qué puede hacerse ahora y poder retomar la acción elegida, sin obligar a analizar todo el espacio de trabajo.

### 6.2 Modos operativos

| Modo | Presentación y sugerencias |
|---|---|
| Base | Opciones, navegación completa, contexto y recomendaciones habituales |
| Reducido | Menos elementos visibles; prioridad a propuestas de baja demanda |
| Mínimo | Siguiente movimiento accesible, cuidados y rutinas esenciales seleccionadas |

El modo es una configuración reversible, distinta del grado de firmeza de Active Support. No cambia por sí mismo fechas, columnas, prioridades registradas ni estados de finalización. Puede sugerirse otro modo, pero la usuaria decide aplicarlo. La interfaz mantiene acceso a los datos que la simplificación no muestra inicialmente.

### 6.3 Perfiles de producto

| Capacidad | Basic | Symbiotic |
|---|---|---|
| Núcleo y funciones de organización | Sí | Sí |
| Self-Care, rutinas y Analytics | Sí | Sí |
| Intelligent Flow consultivo | Disponible, opcional y con solicitudes/reglas explícitas | Disponible, opcional y contextual |
| Active Support | Programación determinista y seguimiento de reglas | También propuestas de intervención contextual |
| Symbiotic Framework | Inactivo | Opt-in granular y revocable |
| Contexto de cooperación a largo plazo | No requerido; contexto funcional mínimo | Voluntario, limitado y editable |
| Intervención iniciada según contexto no predefinido como recordatorio concreto | No | Sólo si existe oportunidad real y autorización vigente |

La selección inicial propone Basic como estado seguro por defecto; Symbiotic exige una acción de habilitación explícita del marco. El cambio de producto no borra los datos comunes. Desactivar Symbiotic no desactiva necesariamente los recordatorios Basic que mantengan su consentimiento; las preferencias específicas, memoria y registros de cooperación se conservan o eliminan según la elección de la usuaria y las reglas de retención. El acceso a sus datos, exportación y borrado permanecen disponibles.

## 7. Workspace Management y Dynamic Focus

### 7.1 Organización

Los proyectos agrupan acciones y pueden tener hitos. Stuff recoge acciones sin proyecto. Las acciones de Self-Care forman parte del flujo común y preservan su identidad de cuidado. Las dependencias describen condiciones de disponibilidad; no otorgan a la IA facultad para modificar acciones.

La pertenencia a una columna y la disponibilidad real son conceptos distintos. Disponibilidad considera dependencias y restricciones; el campo de foco actual identifica lo que la usuaria ha elegido abordar. No se fuerza una única candidata en TODAY.

### 7.2 Flujo y continuidad

```mermaid
flowchart LR
    T[TO-DO] -->|seleccionar| H[TODAY]
    H -->|retirar| T
    H -->|obstáculo| B[BLOCKED]
    T -->|obstáculo| B
    B -->|revisar y resolver| T
    B -->|revisar y seleccionar| H
    H -->|confirmar finalización| D[DONE]
    T -->|confirmar finalización| D
    D -->|reapertura explícita| T
```

Estas transiciones se proponen como base a concretar en el modelo de datos y las reglas de negocio. La reapertura requiere una operación explícita y conserva la historia. Una dependencia no resuelta impide recomendar la ejecución como disponible; si aparece una dependencia nueva, se recalcula la disponibilidad y se presenta una alternativa sin trasladar la acción silenciosamente.

TODAY es persistente y no depende del cambio de fecha. Dynamic Focus conserva el identificador de la acción elegida, el siguiente movimiento y notas de reanudación que la usuaria decida registrar. Reanudar no significa crear otra acción ni marcar automáticamente una anterior como finalizada.

## 8. Self-Care: regulación y adaptación

Self-Care es un dominio central y permanente, no un proyecto productivo ni una columna del tablero.

```mermaid
flowchart LR
    C[Acciones de cuidado] --> R[Experiencia y registros voluntarios]
    S[Check-in de estado percibido] --> R
    R --> P[Contexto autorizado]
    P --> I[Intelligent Flow]
    I --> A[Propuestas compatibles con estado y modo]
    A --> U[Decisión de la usuaria]
    U --> C
```

### 8.1 Cuidado activo

Gestiona acciones puntuales y rutinas recurrentes de regulación, descanso, alimentación, movimiento, meditación y otras necesidades definidas por la usuaria. Integra sus acciones en el espacio de trabajo; una ocurrencia completada no cierra la rutina que la origina.

### 8.2 Estado operativo

Puede recoger energía, estado anímico, sobrecarga y capacidad cognitiva en escalas simples por definir. La frescura del dato, su procedencia y la ausencia de respuesta son relevantes. No se impone el registro, no se interpreta como medición homeostática clínica y no se presume que un nivel determinado implica una capacidad exacta.

La usuaria puede cambiar o corregir el estado percibido. Los datos se utilizan sólo para las finalidades autorizadas.

## 9. Routine Assistant

### 9.1 Modelo funcional de rutina y ocurrencia

Una rutina define un patrón de actuación; una ocurrencia representa una instancia concreta de ese patrón. Cada instancia tiene horario o contexto, estado de seguimiento, resultado declarado e historial independiente.

Para evitar confundir avance con confirmación, se propone que el ciclo técnico del aviso y el resultado de la actividad sean dimensiones separadas:

| Dimensión | Ejemplos |
|---|---|
| Ciclo de aviso | Programado, disponible, emitido, silenciado, cancelado |
| Resultado declarado | Confirmado, declarado no realizado, no recuerdo, no respondido |
| Seguimiento | Pendiente, completado, omitido, cancelado |

La emisión, recepción o apertura de un aviso no demuestra realización. Una ausencia de respuesta es un resultado desconocido. Una ocurrencia puede reflejarse como acción visible sin duplicar la verdad del registro: en ese caso se usa una proyección o referencia y la confirmación pasa por la misma operación de dominio. No se copian estados incompatibles entre el tablero y la rutina.

Los registros de medicación son confirmaciones de la usuaria por toma y ocurrencia, no instrucciones de dosificación. Nunca se deducen tomas del cumplimiento de una actividad relacionada ni se recomienda repetir una toma incierta.

### 9.2 Contextual Triggers y programación

Los activadores son reglas configuradas por la usuaria:

- Horarios, recurrencias y fechas.
- Eventos explícitos, como la confirmación del desayuno.
- Intervalos relativos a eventos ya registrados o a la entrega de una intervención, según la regla configurada.

Un aviso anterior a una comida puede basarse en su horario previsto; anticipar un evento todavía desconocido no equivale a certificar que ocurrirá. Los disparadores posteriores a eventos no se ejecutan sin un evento registrado. El modelo debe rechazar dependencias circulares de activadores o limitar su expansión para evitar bucles.

El programador determinista crea o recupera ocurrencias con identidad estable, calcula los vencimientos y consulta las preferencias vigentes antes de emitir. El transporte de notificaciones no determina estados de negocio.

### 9.3 Active Support — Executive Activation Assistance (EAA)

Active Support reduce la inercia ejecutiva mediante intervención breve y directa. Distingue cuatro estilos consentidos: Recordatorio, Sugerencia, Directivo y Orden. El estilo tipo orden es un modo de comunicación, no una autorización de ejecución.

La política de asistencia determina, como mínimo:

- Rutinas sobre las que puede intervenir.
- Grado de firmeza permitido y modalidad de aviso.
- Frecuencia, persistencia, intervalos y periodos de silencio.
- Adaptación al modo, posibilidad de pausar y límites de insistencia.
- Derecho a rechazar, posponer, omitir o revocar en cualquier momento.

**Basic:** las reglas autorizadas funcionan con mensajes deterministas aun sin IA; se activan en los horarios, eventos o intervalos que la usuaria ha definido. **Symbiotic:** además, Cooperation Coordinator puede solicitar intervenciones contextuales autorizadas, con objetivos de activación, regulación, reorientación o refuerzo. Las intervenciones pueden recomendar detenerse y preservar el contexto; no se limitan a impulsar actividad. Intelligent Flow puede proponer formulaciones o ajustes, sometidos a restricciones de estilo, privacidad y contenido. Si no se puede validar una respuesta generativa, se utiliza una plantilla compatible o se omite la propuesta. Antes de emitir un aviso o seguimiento ya encolado se vuelve a comprobar la política vigente y se cancela si dejó de estar autorizado.

Una negativa explícita detiene el seguimiento de esa intervención; la repetición sólo se permite según las preferencias y límites consentidos. Intervention Gateway comprueba nuevamente la versión vigente de la política, los presupuestos de frecuencia, silencios y permisos de datos antes de notificar, en las dos líneas. Un mensaje de IA nunca se envía directamente al canal. La usuaria conserva los controles visibles incluso en modo Mínimo.

### 9.4 Routine Follow-up

Tras una confirmación o intervalo previamente establecido, puede presentarse un cuestionario breve. En una rutina de meditación: realización Sí/No, calidad percibida y cambio subjetivo del estado. Las preguntas posteriores se omiten cuando no corresponden a la respuesta o clase de rutina.

No se deduce cumplimiento ni cambio de estado si faltan respuestas. Los datos se almacenan con su procedencia y su finalidad consentida.

### 9.5 Daily Review

Consulta agregada de acciones y ocurrencias de un día local, con revisión opcional de contexto y obstáculos. Sus confirmaciones emplean las operaciones de Flow Engine; no cambia estados por el mero hecho de cerrar el día, no borra TODAY y no exige registrar datos de Self-Care.

## 10. Analytics: regulación y ejecución

Se propone una arquitectura analítica común con dos ámbitos funcionales complementarios, no dos fuentes de verdad ni necesariamente dos servicios desplegados. Regulation Analytics estudia el estado percibido; Execution Analytics examina las condiciones y dificultades de ejecución. Las dos proporcionan resultados consultivos a Intelligent Flow.

### 10.1 Regulation Analytics

Componente de lectura y visualización que trabaja con metadatos voluntarios y autorizados. Agrega y muestra registros por día, semana, mes e histórico, indicando cobertura, ausencias, periodos y origen de la información. Los datos individuales no se exponen a terceras usuarias.

Sus salidas consisten en hechos agregados, patrones descriptivos e hipótesis exploratorias claramente diferenciadas. No se establecen inferencias causales ni puntuaciones clínicas; una falta de registro no se contabiliza como falta de cumplimiento. Las medidas y visualizaciones concretas se diseñarán y validarán con uso personal voluntario.

Intelligent Flow puede usar un subconjunto autorizado de estos resultados para proponer un ajuste concreto y explicar su fundamento. Las agregaciones deben poder recalcularse si se corrigen o eliminan los registros originales.

### 10.2 Action & Routine Metadata

Se amplía el registro propuesto a acciones de proyectos, Stuff, Self-Care y rutinas, para que NHF pueda comprender no sólo qué se ha realizado, sino en qué circunstancias y con qué apoyo ha sido posible realizarlo. Los datos se recogen únicamente cuando son necesarios para una finalidad elegida y autorizada; no se exige realizar cuestionarios tras cada acción.

| Categoría | Metadatos posibles | Precaución |
|---|---|---|
| Acción y contexto | Tipo, proyecto/Stuff/Self-Care, dependencias, siguiente movimiento, tamaño percibido | No leer contenido privado innecesario |
| Secuencia de ejecución | Inicio explícito, pausa, reanudación, finalización declarada y cambios de foco registrados | El tiempo transcurrido no demuestra tiempo de trabajo efectivo |
| Condiciones | Franja horaria, modo elegido, energía y estado percibidos cuando se opta por registrarlos | No inferir el estado fisiológico ni localizar a la usuaria |
| Fricción | Dificultad de iniciación, obstáculos declarados, interrupciones y motivo de aplazamiento voluntario | Una demora no demuestra bloqueo |
| Apoyo | Intervención autorizada, estilo, aceptación, rechazo, posposición | El rechazo no es fracaso |
| Resultado y experiencia | Finalización declarada, facilidad/dificultad percibida, efecto subjetivo, utilidad del apoyo | Ausencia de dato no equivale a resultado negativo |

Los registros explícitos del sistema se diferencian de los autorregistros y de las inferencias. El registro de inicio o pausa, cuando se habilite, no implica vigilancia automática del dispositivo ni actividad efectiva durante todo el intervalo. El diseño no contempla grabación de pulsaciones, capturas, seguimiento externo, geolocalización ni monitorización encubierta.

### 10.3 Execution Analytics

Identifica patrones descriptivos de iniciación, continuidad, reanudación y cierre, comparando condiciones de acciones suficientemente similares cuando existan datos adecuados. Se podrán explorar relaciones entre tamaño de la acción, franjas, modo, estado percibido, dependencias, apoyo recibido y facilidad declarada.

El análisis produce hallazgos con indicadores de cobertura, periodo, origen de información, ejemplos o referencias que la usuaria pueda revisar, incertidumbre y limitaciones. Se evitarán conclusiones causales y comparaciones engañosas cuando los registros sean escasos o heterogéneos.

No se construyen rankings de productividad ni perfiles clínicos. El objetivo es identificar configuraciones y apoyos que puedan reducir la fricción y mejorar la sostenibilidad de la ejecución según los criterios de la propia usuaria. Los algoritmos, escalas y mínimos de evidencia quedan pendientes de validación.

### 10.4 Execution Improvement Loop

Intelligent Flow convierte los hallazgos autorizados en propuestas concretas, explicables y reversibles:

1. Identificar un patrón basado en metadatos suficientes.
2. Presentar el patrón observado y sus limitaciones, sin etiquetar a la persona.
3. Proponer un cambio de ejecución y el movimiento concreto con el que probarlo.
4. La usuaria decide aceptar, modificar, rechazar o aplazar la propuesta.
5. Si acepta un cambio de estado, Flow Engine valida y registra la operación. También puede probar una estrategia sin cambiar ningún dato permanente.
6. Recoger voluntariamente la experiencia de la prueba; valorar si el ajuste resultó útil y, si procede, conservarlo, modificarlo o revertirlo.

```mermaid
flowchart LR
    M[Action & Routine Metadata] --> A[Execution Analytics]
    R[Regulation Analytics] --> I[Intelligent Flow]
    A --> I
    I --> P[Propuesta de mejora explicada]
    P --> U[Decisión de la usuaria]
    U -->|Acepta| F[Prueba voluntaria / operación autorizada]
    U -->|Rechaza o aplaza| X[Sin cambio]
    F --> V[Valoración voluntaria de utilidad]
    V --> M
```

Ejemplos ilustrativos, no resultados medidos:

| Patrón observado | Propuesta a explorar |
|---|---|
| Acciones extensas permanecen más tiempo en TODAY y se declara dificultad para iniciarlas | Fragmentar en un primer movimiento pequeño y concreto |
| Interrupciones dificultan reanudar proyectos | Guardar el siguiente movimiento antes de cambiar de foco |
| Determinada clase de acción parece más manejable en ciertas franjas | Probar otra franja, teniendo en cuenta preferencias y restricciones reales |
| En modo Reducido se declaran dificultades con acciones de elevada demanda | Mostrar alternativas compatibles o dividir la acción; no exigir terminar más |
| Una intervención de Active Support se declara útil o intrusiva | Probar una formulación, firmeza o momento distintos dentro de los límites consentidos |
| Se repiten obstáculos asociados a una dependencia | Proponer resolver o revisar la dependencia antes de retomar la acción |

No se aplican ajustes automáticamente a horarios, estructura, prioridades, modo o políticas de asistencia. Las propuestas relativas a medicación nunca recomiendan cambios de dosis, tratamiento, repetición de tomas inciertas ni cambios de pauta. La evaluación de un ajuste utiliza utilidad subjetiva, facilidad y continuidad, no cuotas de productividad. Si se elimina la información original o se revoca su uso, las agregaciones y nuevas propuestas deben respetarlo; se invalida o recalcula la información derivada cuando corresponda.

En Symbiotic, la retroalimentación autorizada también puede identificar qué intervenciones han sido útiles, intrusivas o innecesarias. Intelligent Flow propondrá ajustes de cooperación, nunca ampliará su propio ámbito de acceso, firmeza o frecuencia ni interpretará una alta tasa de respuesta como consentimiento. Basic conserva análisis y propuestas sin mantener una memoria relacional específica.

## 11. Flow Engine: núcleo determinista

Flow Engine es la fuente de decisión operativa autoritativa. Sus módulos controlan:

1. Gestión de áreas, proyectos, hitos y acciones.
2. Columnas, dependencias, foco y contexto de reanudación.
3. Estado de Self-Care, modo, rutinas y ocurrencias.
4. Consentimiento, políticas de apoyo, activadores y programación.
5. Validación de comandos, identidad, propiedad del dato, precondiciones y transiciones.
6. Persistencia consistente, historial autorizado y eventos de dominio.

### 11.1 Contrato de operaciones

Estos ejemplos son nombres lógicos de operación, no rutas ni firmas definitivas:

| Familia | Ejemplos |
|---|---|
| Workspace | CreateAction, MoveAction, CompleteAction, ReopenAction |
| Focus | SelectFocus, SaveResumeContext |
| Self-Care | RecordPerceivedState, SetOperatingMode |
| Routine | DefineRoutine, ConfirmOccurrence, RecordUnknownOutcome |
| Assistance | SetSupportPolicy, RevokeSupport, DeclineIntervention |
| Review | SubmitFollowUp, CompleteDailyReview |
| Privacy | UpdateConsent, CorrectRecord, ExportData, DeleteData |
| Product / Cooperation | SelectProduct, EnableCooperation, UpdateCooperationPolicy, PauseCooperation, ResumeCooperation, RevokeCooperation, DeclineIntervention, RecordInterventionFeedback |

En cada comando se verifica identidad, recurso, permiso, versión/precondición, integridad semántica y política aplicable. La autorización se valida en el componente confiable que materializa el cambio; el cliente no constituye autoridad.

Las operaciones devuelven un resultado explícito de éxito, rechazo, conflicto o indisponibilidad. No se presenta una modificación como guardada antes de confirmación autoritativa; los cambios pendientes de sincronización se distinguen claramente.

### 11.2 Eventos de dominio

Eventos lógicos como ActionCompleted, FocusSelected, RoutineOccurrenceConfirmed, SupportRevoked y OperatingModeChanged informan a los módulos interesados. Un evento de dominio expresa un hecho registrado; no es una orden generativa. Identidad, causalidad, versión y deduplicación se concretarán en el modelo de datos.

## 12. Intelligent Flow

Intelligent Flow es la capa de recomendación adaptativa. Se propone una primera línea determinista capaz de filtrar acciones viables, considerar prioridades y modo, y ofrecer explicaciones básicas. Se añade razonamiento generativo opcional para contexto lingüístico, descomposición o personalización consentida. No se presupone que una puntuación particular sea eficaz.

### 12.1 Pipeline de recomendación

```mermaid
flowchart LR
    FE[Estado autorizado] --> P[Filtrar contexto y permisos]
    P --> C[Acciones candidatas viables]
    C --> R[Motor de recomendación]
    R --> V[Validar propuesta y vigencia]
    V --> U[Presentar propuesta]
    U -->|Aceptar| F[Comando validado por Flow Engine]
    U -->|Rechazar / ignorar| N[Sin cambios]
```

La construcción de contexto es una función confiable; el modelo recibe únicamente datos necesarios y permitidos. Las propuestas caducan o se recalculan si cambian dependencias, modo, permisos o contexto relevante. Un modelo no dispone de acceso directo a la base de datos, credenciales de ejecución, herramientas operativas o autorización para modificar estados.

Intelligent Flow también recibe patrones autorizados de Execution Analytics y Regulation Analytics para elaborar propuestas de mejora de ejecución, indicando observación, referencias suficientes, limitaciones, ajuste sugerido y forma de comprobar voluntariamente su utilidad. No confunde una correlación con una causa ni convierte preferencias inferidas en reglas automáticas.

### 12.2 Intelligent Flow API

Se propone una API lógica propia que abstraiga el motor de recomendación y cualquier proveedor de inferencia. Las llamadas pueden incluir contexto autorizado, operación de recomendación, versión de estado, preferencias relevantes y restricciones. La respuesta se ajustará a un contrato estructurado: propuesta, justificación, tipo, referencias a datos permitidos y limitaciones.

La API no permite instrucciones arbitrarias de ejecución. El contrato, esquema, validadores, límites de exposición, implementación local o remota y estrategia de inferencia quedan pendientes de diseño. Se prevé un adaptador reemplazable para no acoplar la experiencia de la usuaria a un proveedor específico.

### 12.3 Focus Stagnation Detection (FSD)

Analiza señales configurables — permanencia en TODAY, avances registrados, obstáculos declarados, dependencias — para producir una alerta de posible estancamiento, no un diagnóstico ni una evaluación disciplinaria.

Ofrece mantener, fragmentar, retirar a TO-DO o trasladar a BLOCKED. La usuaria confirma acciones y el Flow Engine valida el cambio. Los umbrales, frecuencia, condiciones de pausa y forma de explicar la alerta quedan abiertos. Ante falta de datos, FSD no puede concluir que la usuaria ha fracasado.

### 12.4 Symbiotic Framework: co-gestión ejecutiva

Esta capacidad es específica de Symbiotic. No es un modelo clínico ni una conexión neuronal; es una arquitectura de interacción humano-IA para complementar las funciones ejecutivas. Implementa un acuerdo de cooperación explícito y revisable.

**Product Profile & Cooperation Policy (F18).** Conserva el producto seleccionado y un conjunto de permisos versionados: ámbitos (iniciación, memoria prospectiva, foco, inhibición/reorientación, regulación, continuidad, evaluación), eventos y contextos autorizados, datos disponibles por finalidad, modalidades y canales, ventanas temporales, estilo máximo, frecuencia, condiciones de pausa y revocación. Ningún modelo generativo puede concederse permisos ni alterar la política. Se propone tratar el consentimiento como condición de habilitación independiente de la configuración de identidad; el silencio no habilita nada.

**Cooperation Coordinator (F19).** Recibe oportunidades reales (horario configurado, evento confirmado, cambio voluntario de estado, sesión o transición de trabajo registrada con autorización, reflexión iniciada por la usuaria). Comprueba si procede solicitar una propuesta y prepara sólo el contexto permitido. No presume actividad fuera de NHF, no rastrea el dispositivo, no establece un temporizador ficticio ni infiere activación por ausencia de respuesta.

**Cooperation Context (F20).** Mantiene preferencias, objetivos, compromisos, contexto de reanudación, historial relevante de intervenciones y experiencia declarada. Puede incluir preferencias de comunicación acordadas para lograr continuidad reconocible, no una pretensión de conciencia, acceso a mente o relación exclusiva. Diferencia eventos verificables, declaraciones, hipótesis e inferencias; aplica caducidad, minimización, corrección, procedencia, permisos por finalidad y revocación. Un estado antiguo o desconocido no se convierte en estado presente. No se transmiten notas sensibles completas por defecto al proveedor de inferencia.

**Intervention Gateway (F21).** Control determinista de comunicaciones. Recibe una propuesta estructurada, no una instrucción ejecutable. Verifica destinataria, producto, consentimiento vigente, ámbito, finalidad, contexto fresco y permitido, límites de estilo, frecuencia, periodo de silencio, estado de intervención, ausencia de negativa y deduplicación. Revalida al momento de emisión; cancela lo pendiente si ya no está autorizado. El registro de entrega no es evidencia de lectura ni ejecución. El canal puede ser interno o notificación configurada según capacidades disponibles.

```mermaid
flowchart TD
    E[Evento real / interacción / horario autorizado] --> P[Política vigente y perfil de producto]
    P -->|No autorizado / pausa| X[No intervención]
    P -->|Autorizado| C[Contexto mínimo autorizado]
    C --> I[Intelligent Flow]
    I --> V[Propuesta estructurada y validación]
    V -->|Inválida o insuficiente| X
    V -->|Admisible| G[Intervention Gateway: comprobar política otra vez]
    G -->|Revocada / límite alcanzado| X
    G -->|Autorizada| U[Comunicación a la usuaria]
    U -->|Acepta acción| F[Operación explícita de Flow Engine]
    U -->|Rechaza / aplaza / omite| D[Sin cambios o registro elegido]
    U --> R[Valoración voluntaria]
    R --> A[Analytics y propuestas de ajuste]
    A --> C
```

### 12.5 Tipos de intervención simbiótica

| Tipo | Objetivo | Ejemplo |
|---|---|---|
| Activación | Reducir la inercia de iniciación | «No le des más vueltas. Empieza por el primer movimiento.» |
| Regulación | Reducir exigencia, detener o proponer pausa cuando la usuaria lo necesita | «Vamos a guardar el contexto y detenernos aquí.» |
| Reorientación | Recuperar el objetivo y el siguiente movimiento | «Estamos abriendo otra rama. ¿Retomamos la acción elegida?» |
| Continuidad | Preservar el contexto para reanudar | «¿Registramos el siguiente movimiento antes de cerrar?» |
| Refuerzo | Reconocer avance sin presión | «Ya está hecho. Reconoce ese avance.» |
| Comprobación | Obtener información mínima antes de recomendar | «¿Cómo está tu nivel de activación?» |
| Abstención | Evitar intervenir si no es pertinente, autorizado o suficientemente informado | Ningún mensaje |

La clasificación orienta la propuesta, no diagnostica el estado. Un requerimiento de acción externo puede ser útil para algunas usuarias, pero el sistema no presupone su efecto ni insiste ante rechazo. La IA no recibe herramientas de ejecución directa, no modifica estados por sí misma ni asume capacidad clínica. Para medicación se restringe a recordatorios y registro según plan explícito; no propone modificación de dosis o pautas, ni repetición incierta.

### 12.6 Contrato conceptual de propuesta de intervención

Campos provisionales: identificador, producto, evento/origen, versión de política y estado, finalidad/ámbito, tipo de intervención, contexto mínimo referenciado y procedencia, texto propuesto, estilo solicitado, restricciones, justificación, incertidumbre, vencimiento, alternativa de no intervenir. El generador puede devolver «sin propuesta». La capa confiable decide elegibilidad y forma final; no confía en que un campo de salida generativa pruebe autorización.

El ciclo de retroalimentación permite valorar utilidad, intrusión, facilidad, regulación y continuidad. Las propuestas de mejora que cambien una política requieren confirmación explícita; el sistema no amplía automáticamente permisos. En ausencia de IA, Symbiotic puede mostrar el núcleo común y conservar avisos Basic consentidos, sin presentar una plantilla como si fuese una intervención contextual analizada.

## 13. Flujos operativos representativos

### 13.1. Selección y reanudación

```mermaid
sequenceDiagram
    participant U as Usuaria
    participant D as Dashboard
    participant F as Flow Engine
    participant I as Intelligent Flow
    U->>D: Abre NHF / selecciona modo
    D->>F: Solicita acciones y contexto
    F-->>D: Vista autorizada y estado actual
    opt Inteligencia habilitada
        F->>I: Contexto filtrado de acciones viables
        I-->>F: Propuestas estructuradas
        F-->>D: Propuestas validadas
    end
    U->>D: Selecciona acción
    D->>F: SelectFocus + versión vigente
    F-->>D: Resultado y contexto de reanudación
```

### 13.2. Rutina activada por un evento confirmado

```mermaid
sequenceDiagram
    participant U as Usuaria
    participant F as Flow Engine
    participant R as Routine Assistant
    participant N as Notification Gateway
    U->>F: Confirma desayuno
    F-->>R: Evento registrado
    R->>F: Generar ocurrencias asociadas sin duplicados
    F-->>R: Ocurrencias + políticas vigentes
    R->>N: Aviso autorizado, identificador estable
    N-->>U: Aviso, si puede entregarse
    U->>F: Confirma X / no recuerda Y
    F-->>U: Resultados individuales registrados
```

Si no se confirma nada, los resultados continúan desconocidos. El aviso no se convierte en confirmación. El mismo evento repetido no debe originar una segunda ocurrencia equivalente.

### 13.3. Revisión y adaptación

```mermaid
flowchart LR
    R[Daily Review] --> M[Registros voluntarios]
    M --> A[Analytics: cobertura y patrones]
    A --> I[Intelligent Flow]
    I --> P[Propuesta de ajuste de rutina / apoyo]
    P --> U[Usuaria]
    U -->|Confirma| F[Flow Engine valida y registra]
    U -->|Rechaza| X[Configuración conservada]
```

### 13.4 Co-gestión de regulación: ejemplo de ensayo

```mermaid
sequenceDiagram
    participant U as Usuaria
    participant E as Evento autorizado
    participant C as Cooperation Coordinator
    participant I as Intelligent Flow
    participant G as Intervention Gateway
    E->>C: Transición de trabajo registrada
    C->>I: Contexto mínimo y política vigente
    I-->>C: Propuesta de comprobación de activación
    C->>G: Solicitar comunicación autorizada
    G-->>U: ¿Cómo está tu nivel de activación?
    U->>C: Declara hiperactivación y dificultad para desconectar
    C->>I: Estado autodeclarado y compromiso de cuidado autorizado
    I-->>C: Proponer guardar contexto y hacer una pausa
    C->>G: Solicitar intervención de regulación
    G-->>U: Vamos a guardar el contexto y detenernos aquí
    U->>C: Acepta, rechaza o aplaza
    Note over U,C: Guardar contexto requiere confirmación explícita
```

Ejemplo de mensaje: «Es la hora de meditar. No le des más vueltas, son diez minutos. Después valoramos juntas si retomamos el trabajo». El mensaje sólo es pertinente si existe una rutina o compromiso autorizado y el estilo está dentro de la configuración. Si la usuaria declara que necesita descansar quince minutos, la intervención puede apoyar ese objetivo en lugar de insistir en la rutina. La aplicación no observa la actividad física ni conoce por sí sola el estado fisiológico.

### 13.5 Pausa, rechazo y revocación

La usuaria puede detener una interacción desde el aviso o el dashboard. Flow Engine actualiza la política o estado de intervención; el coordinador cancela futuras oportunidades afectadas y Gateway comprueba la versión vigente antes de cada emisión. Los eventos tardíos y propuestas generadas con una política anterior se descartan o reevalúan. Al salir de Symbiotic se mantiene el núcleo Basic, con los avisos convencionales aún autorizados, sin reutilizar el contexto específico para nuevas intervenciones.

## 14. Persistence & Sync

Se propone persistencia autoritativa por espacio personal, con consultas autorizadas y almacenamiento de las entidades y sus relaciones. El diseño físico se decidirá posteriormente.

Requisitos funcionales para la sincronización:

- Una identidad estable para cada acción, rutina, ocurrencia, registro y operación.
- Historial de cambios relevante y versiones para detectar conflictos, incluidas versiones de política de cooperación y su revocación.
- Separar datos comunes y contexto específico de Symbiotic mediante permisos explícitos, finalidad y reglas de retención; distinguir propuestas, intervenciones, resultados declarados y eventos técnicos.
- Idempotencia de operaciones reintentadas y deduplicación de ocurrencias/avisos lógicos.
- Resolución explícita de conflictos: no sobrescribir silenciosamente confirmaciones divergentes ni cambios simultáneos de políticas.
- Representación de fecha local, zona horaria, recurrencia e instante de eventos; tratamiento definido de cambios de huso y horario de verano.
- Estado visible de sincronización, reconexión y recuperación. Si se implementa una cola offline, los cambios se muestran como pendientes hasta su aceptación por el componente autoritativo.
- Posibilidad de restaurar contexto y exportar/eliminar datos conforme a reglas de seguridad y retención.

No se promete funcionamiento offline completo ni entrega de avisos con la webapp cerrada en cualquier plataforma. Las capacidades de programación en segundo plano, transporte y notificaciones se evaluarán según la tecnología elegida. No se presenta la entrega como garantizada, y no se usa el sistema como mecanismo crítico de medicación.

## 15. Personal Settings, Access y n0m4dH Core

Se propone una interfaz lógica de identidad y acceso para mantener el dominio de NHF independiente del proveedor concreto de autenticación. Su futuro acoplamiento a n0m4dH Core queda condicionado a la validación del Trust Core, autenticación, permisos, aislamiento y sincronización. No se afirma que Core esté operativo.

Los datos funcionales de NHF pertenecen al dominio NHF. Compartir identidad o sincronización no significa compartir libremente registros de Self-Care con otras aplicaciones. Las finalidades, permisos, derechos de acceso y límites de datos deben definirse antes de integrar un backend común.

El diseño debe garantizar controles de acceso sobre todas las operaciones y consultas, no sólo en la interfaz visible.

## 16. Límites de confianza preliminares

La finalidad de esta sección es identificar superficies para el Threat Modeling, no certificar seguridad.

| ID | Frontera | Control previsto en el diseño |
|---|---|---|
| TB-01 | Navegador / entorno de ejecución confiable | Autenticación, autorización, validación de entradas, sesiones y protección del transporte |
| TB-02 | Operaciones / persistencia | Propiedad del recurso, restricciones de acceso, integridad, aislamiento por usuaria |
| TB-03 | Datos sensibles de Self-Care / resto del dominio | Minimización, permisos y consentimiento específicos, protección de registros |
| TB-04 | Núcleo / Intelligent Flow | Contexto filtrado, ausencia de autoridad de escritura y validación de propuestas |
| TB-05 | Intelligent Flow / proveedor de inferencia | Salida controlada de datos, credenciales protegidas, respuesta no confiable |
| TB-06 | Programación / canal de notificación | Revalidación de consentimiento, deduplicación, minimización de contenido visible |
| TB-07 | Dispositivos / sincronización | Autorización por cuenta, resolución de conflictos, sesiones y versiones |
| TB-08 | NHF / eventual n0m4dH Core | Contrato de identidad y acceso, aislamiento de aplicaciones, permisos explícitos |
| TB-09 | Núcleo común / capacidades Symbiotic | Selección explícita de producto, consentimiento granular, separación de contexto y revocación |
| TB-10 | Propuestas de cooperación / emisión | Validación de tipo, destinataria, política, contexto, frecuencia, estilo, deduplicación y pausa; sin canal directo desde IA |

Se diferenciarán las categorías conceptuales de datos de trabajo, datos sensibles de Self-Care, metadatos de ejecución y asistencia (potencialmente sensibles), preferencias y consentimiento, credenciales y metadatos técnicos. No se incluirán datos sensibles o secretos en logs, URLs, ejemplos públicos o notificaciones visibles por defecto. Retención, borrado propagado a agregados, backups, cifrado, observabilidad y controles verificables se especificarán antes del despliegue.

## 17. Comportamiento ante fallos

| Fallo | Comportamiento previsto |
|---|---|
| IA no disponible o respuesta inválida | Mantener el núcleo, los recordatorios deterministas y la gestión manual; no ejecutar propuestas inválidas |
| Faltan datos de regulación | Mostrar dato desconocido; mantener modo elegido y opciones de trabajo |
| Notificación no entregada | Conservar estado de resultado desconocido; no fingir recepción ni finalización |
| Consentimiento revocado | Cancelar futuros envíos y recomendaciones afectados, comprobar intervenciones pendientes |
| Error de sincronización | Conservar los cambios pendientes distinguibles; no afirmar persistencia hasta confirmación |
| Conflicto en confirmaciones | Exponer el conflicto y solicitar resolución cuando no sea seguro reconciliarlo |
| Datos insuficientes para Analytics | Mostrar cobertura y no producir inferencias concluyentes |
| Contexto ausente, antiguo o ambiguo | No presumir estado; comprobación breve sólo si autorizada o abstención |
| Propuesta Symbiotic generada con política revocada | Cancelar; revalidar antes de cualquier envío; conservar Basic según permisos vigentes |
| Cambio de producto | Conservar datos comunes y gestionar explícitamente el contexto específico; no reactivar co-gestión de forma implícita |

## 18. Trazabilidad respecto al Scope v0.4

| Requisito de Scope | Componentes que lo cubren | Evidencia futura |
|---|---|---|
| Áreas, proyectos, Stuff y flujo de cuatro columnas | F01–F03, F10 | Crear, mover, completar y retomar acciones |
| TODAY persistente y modos operativos | F01, F03, F15, F10 | Cambio de día, cambio de foco/modo sin pérdida de estado |
| Self-Care y adaptación | F04, F09, F11, F15 | Check-in voluntario; recomendación explicable; opción de rechazo |
| Rutinas, eventos y confirmaciones | F05, F06, F10, F16 | Ocurrencias independientes; evento repetido; estado desconocido |
| Active Support, seguimiento y revisión | F07, F08, F15 | Rechazo, revocación, límites y cierre diario sin vaciar TODAY |
| Intelligent Flow API y FSD | F11–F13, F10 | Propuestas validadas; rechazo; IA indisponible |
| Multidispositivo | F14, F15 | Conflictos, restauración de contexto, aislamiento |
| Privacidad y control | F09, F10–F17 | Consentimiento y acceso; corrección, exportación y borrado |
| Mejora de ejecución a partir de metadatos | F04, F09–F11, F17 | Patrones descriptivos; propuestas explicadas; aceptación, prueba voluntaria y valoración; rechazo sin cambios |
| Dos líneas, núcleo compartido y transición voluntaria | F01–F17, F18 | Basic independiente; consentimiento requerido para Symbiotic; datos comunes conservados |
| Co-gestión e iniciativa comunicativa revocable | F18–F21, F07, F11 | Oportunidad autorizada; emisión restringida; negativa, pausa, revocación y propuestas obsoletas sin envío |
| Modelo contextual individualizado y aprendizaje de cooperación | F20, F09, F11, F17 | Revisar, corregir, retirar información; procedencia, datos ausentes y prueba voluntaria de ajustes |
| Activación, regulación, reorientación, refuerzo y abstención | F04, F07, F19, F21 | Selección contextual explicable, intervención de pausa, rechazo respetado, ausencia de diagnóstico |

Estas evidencias son objetivos de pruebas futuras; no se han ejecutado ni se considera validada la implementación.

## 19. Decisiones de diseño pendientes de validación

- A01: arquitectura modular lógica con núcleo determinista cohesionado y capa de inteligencia opcional.
- A02: Self-Care como dominio transversal y los modos como preferencias reversibles, no estados de proyecto.
- A03: separación de rutina, ocurrencia y ciclo del aviso; integración con el tablero mediante referencia/proyección, no duplicación de estado.
- A04: eventos de dominio y programador determinista, con políticas revalidadas antes de enviar.
- A05: API de inteligencia consultiva y validación previa a mostrar o aceptar recomendaciones.
- A06: autoridad de persistencia, conflictos, estrategia de sincronización y posible operación offline.
- A07: integración de identidad/acceso con n0m4dH Core y separación de datos por aplicación.
- A08: tecnología, programación en segundo plano, límites de notificaciones, métricas de Analytics, límites de FSD, retención y seguridad física de despliegue.
- A09: Action & Routine Metadata y Execution Analytics incorporados al Scope v0.4 aprobado; validar nomenclatura, categorías, minimización, métricas y reglas de suficiencia.
- A10: Basic y Symbiotic sobre un núcleo común, con políticas de producto y transición voluntaria; validar reparto técnico y experiencia de onboarding.
- A11: Symbiotic Framework con Cooperation Policy, Coordinator, Cooperation Context e Intervention Gateway; validar contratos, eventos, vigencia, retención, controles de emisión y semántica de revocación.
- A12: criterios de evaluación de co-gestión: utilidad percibida, reducción de fricción, facilidad de reanudación, regulación y autonomía; validar protocolos de pruebas voluntarias, no puntuaciones de productividad.

## 20. Secuencia inicial de desarrollo (propuesta)

No redefine el Scope ni establece todavía el MVP definitivo.

1. Núcleo de Workspace Management, acciones, Dynamic Focus y persistencia.
2. Self-Care, preferencias, modos y rutinas con eventos y seguimiento manual.
3. Programación determinista, Active Support, notificaciones y Daily Review.
4. Regulation Analytics y Execution Analytics descriptivos, metadatos autorizados y sincronización, conforme al diseño de privacidad.
5. Intelligent Flow, Intelligent Flow API, FSD y ciclo de propuestas de mejora de ejecución, con degradación al núcleo determinista.
6. Incorporar Symbiotic Framework, contexto limitado y coordinación de intervenciones, en piloto voluntario; validar pausa, revocación y aislamiento antes de habilitar capacidades proactivas.
7. Validación integrada de Basic y Symbiotic con pruebas funcionales, seguridad, privacidad, accesibilidad cognitiva y utilidad percibida. El orden permite probar el núcleo y los avisos convencionales sin depender de IA; no define un MVP definitivo.

El Threat Modeling debe realizarse y revisarse antes de implementar o exponer cada capacidad y repetirse tras decisiones relevantes de diseño. El orden definitivo dependerá de la arquitectura técnica y los riesgos.

**Siguiente paso:** elaborar el modelo conceptual de datos y el inventario de activos y flujos para Threat Modeling. Las decisiones técnicas, contratos concretos, límites y despliegue permanecen abiertos.
