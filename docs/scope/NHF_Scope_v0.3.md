# n0m4dH Focus (NHF)
## Neurodivergent-friendly Project Management
### Scope v0.3

**Fecha:** 31/12/2026  
**Estado:** APROBADO (31/12/2026)  
**Versión anterior:** Scope v0.2

## 1. Definición fundacional

n0m4dH Focus (NHF) es un sistema de apoyo y compensación de las funciones ejecutivas, diseñado prioritariamente para perfiles AuTDAH, que combina externalización cognitiva, representación visoespacial, gestión dinámica de acciones e inteligencia artificial adaptativa, preservando la autonomía de la usuaria.

NHF se plantea como una webapp reutilizable por personas neurodivergentes con dificultades de gestión ejecutiva. No pretende normalizar su funcionamiento, maximizar su productividad ni exigir una organización neurotípica, sino adaptar la organización a su forma de funcionar.

## 2. Propósito y objetivos

Reducir la fricción entre la intención y la ejecución, facilitando la transformación de objetivos en acciones concretas, la selección de una acción viable, la gestión de cambios atencionales, la recuperación del contexto y la reanudación después de una interrupción. La capacidad operativa y la regulación percibida constituyen referencias transversales para adaptar el apoyo, sin asumir que determinen por sí solas la capacidad de actuar.

Objetivos funcionales:

- Externalizar proyectos, dependencias, prioridades y acciones para reducir la carga de memoria de trabajo.
- Representar visoespacialmente el estado de los proyectos y el flujo de acciones.
- Facilitar la iniciación, alternancia, finalización y reanudación de acciones.
- Adaptar la carga visible y las recomendaciones al modo operativo seleccionado.
- Situar Self-Care, la regulación y la sostenibilidad de la actividad en el núcleo de la organización personal.
- Compensar dificultades de memoria prospectiva, iniciación y continuidad mediante asistencia contextual activa a las rutinas.
- Incorporar retroalimentación voluntaria y análisis longitudinal para adaptar las sugerencias a patrones de funcionamiento individuales.
- Detectar posibles bloqueos sin penalizar el tiempo transcurrido.
- Conservar la decisión y el control efectivo en manos de la usuaria.

## 3. Modelo organizativo

La estructura de trabajo separa las acciones vinculadas a objetivos de las acciones independientes:

```text
ESPACIO PERSONAL
├── Áreas
│   └── Proyectos
│       ├── Hitos
│       └── Acciones (vinculables a hitos)
├── Stuff
│   └── Acciones independientes
└── Self-Care (sistema transversal permanente)
    ├── Acciones de cuidado y regulación
    ├── Rutinas y registros de ocurrencias
    └── Estado operativo percibido
```

Las acciones comparten un modelo común con identidad, descripción, estado, relaciones, etiquetas, información contextual e historial. Los hitos representan resultados intermedios; las acciones representan unidades ejecutables. Las dependencias permiten identificar qué acciones están disponibles y cuáles requieren resolver una condición previa.

**Stuff** es el espacio destinado a acciones que no justifican crear un proyecto ni un hito: gestiones, recados, recordatorios accionables o asuntos puntuales. Sus acciones participan en el mismo flujo que las vinculadas a proyectos.

## 4. Dashboard y Dynamic Focus

El dashboard constituye la interfaz operativa principal. Debe mostrar las acciones disponibles, su contexto y estado, sin obligar a visualizar simultáneamente todos los proyectos.

**Dynamic Focus** sustituye el monofoco rígido de la versión anterior. La usuaria puede disponer de varias acciones candidatas en TODAY y alternar entre ellas según su capacidad, estado de activación, interés, circunstancias y dependencias.

- Seleccionar una acción para trabajar en ella no anula las alternativas.
- Cambiar de acción no equivale a abandonarla ni a fracasar.
- La interfaz facilita identificar el siguiente movimiento y conservar el punto de reanudación.
- La cantidad de opciones visibles puede adaptarse al modo operativo.

Se distingue entre el conjunto de acciones disponibles y la acción que la usuaria decide abordar en un momento determinado, sin imponer que sólo exista una candidata.

## 5. Flujo de trabajo

| Columna | Función |
|---|---|
| TODAY | Espacio persistente de acciones disponibles y seleccionadas para el foco dinámico. No es una lista de obligaciones diarias. |
| TO-DO | Acciones pendientes que todavía no se han incorporado a TODAY. |
| BLOCKED | Acciones que no pueden o no conviene abordar en el contexto actual por dependencias, recursos, energía u obstáculos identificados. |
| DONE | Acciones completadas y evidencia del avance. |

TODAY conserva sus acciones al cambiar de día; no se vacía ni convierte automáticamente en una lista de incumplimientos. Una acción puede volver a TO-DO, pasar a BLOCKED o pasar a DONE cuando corresponda. Se preserva el contexto al mover o reanudar una acción.

La selección de TODAY no se convierte en un compromiso temporal. Las fechas reales o dependencias que la usuaria establezca pueden existir sin confundirlas con la pertenencia a TODAY.

## 6. Modos operativos

| Modo | Orientación |
|---|---|
| Base | Flujo habitual, con acceso a las alternativas, proyectos y acciones disponibles. |
| Reducido | Menor carga visible y recomendaciones más manejables; se priorizan acciones viables y regulación. |
| Mínimo | Interfaz simplificada y propuestas de movimientos mínimos, regulación o mantenimiento esencial. |

Los modos modifican la presentación y las recomendaciones, no el valor de las acciones ni la identidad de la usuaria. No borran el trabajo previo ni exigen recuperar después la productividad perdida. La usuaria selecciona el modo y conserva la posibilidad de cambiarlo. Intelligent Flow puede sugerir un modo compatible con el estado operativo percibido, pero no asignarlo de manera irrevocable. La regulación tiene prioridad en todos los modos, y la asistencia a las rutinas esenciales debe poder mantenerse en Mínimo.

## 7. Self-Care (Homeostatic Regulation)

**Self-Care** es la denominación pública del sistema interno de Homeostatic Regulation. Constituye un núcleo funcional transversal, permanente y prioritario, no un proyecto productivo que pueda cerrarse. Su prioridad expresa que la sostenibilidad de la actividad precede a la optimización del rendimiento.

Self-Care integra dos campos de actuación complementarios: favorecer la regulación y adaptar la actividad al estado presente. Esta relación constituye una hipótesis funcional de diseño: el estado de regulación influye en la capacidad de activación y control de la conducta, junto con otros factores personales y contextuales. NHF no presupone una correspondencia determinista ni una medición fisiológica.

### 7.1. Acciones de cuidado y regulación

Acciones concretas recurrentes o puntuales destinadas a sostener el bienestar, atender necesidades básicas y favorecer una regulación adecuada: alimentación, descanso, movimiento, meditación, autocuidado, regulación sensorial y ocio reparador, conforme a las preferencias personales.

Las acciones de Self-Care participan en el flujo común y conservan su prioridad. Las rutinas recurrentes se distinguen de las acciones puntuales: completar una ocurrencia no completa ni elimina la rutina que la origina.

### 7.2. Adaptación al estado operativo

Autoregistro voluntario y de baja fricción del estado percibido: energía disponible, estado anímico, sobrecarga, capacidad cognitiva y otras dimensiones que la usuaria decida registrar.

La información puede recogerse mediante un check-in breve, registros contextuales o seguimiento de rutinas. Intelligent Flow la utiliza para sugerir acciones compatibles con la capacidad disponible y para recomendar un modo Base, Reducido o Mínimo. Se consideran también dependencias, prioridades, circunstancias y preferencias.

No se estimará automáticamente un estado clínico. Los datos ausentes se tratarán como desconocidos; la usuaria podrá omitir registros, corregirlos, cambiar de modo y desactivar la adaptación.

## 8. Routine Assistant

Subsistema de asistencia ejecutiva activa integrado en Self-Care y en el flujo de NHF. Su propósito es externalizar parte de la memoria prospectiva, la iniciación y la supervisión de acciones habituales sin sustituir el criterio de la usuaria.

La asistencia se organiza como un ciclo:

```text
Rutina definida → Activación contextual → Impulso ejecutivo
      ↑                                         ↓
Adaptación de sugerencias ← Metadatos ← Seguimiento
```

Las rutinas tienen una definición persistente y ocurrencias individuales asociadas a un día, momento o evento. Cada ocurrencia mantiene su estado propio; confirmar una rutina no confirma otras ni las ocurrencias futuras.

### 8.1. Contextual Triggers

Recordatorios configurables por horario, recurrencia o eventos, tanto antes como después de una actividad. Un evento puede ser la confirmación de otra rutina, como finalizar el desayuno, la comida o la cena. Los eventos deben estar registrados o confirmados: NHF no presupone que una actividad haya ocurrido simplemente por la hora del día.

Ejemplo: después de confirmar el desayuno, Routine Assistant pregunta individualmente por la medicación X y la medicación Y, según el plan de recordatorios que la usuaria ha definido.

Para medicación, se distinguirá entre toma confirmada, toma declarada no realizada y estado desconocido («no recuerdo»); las respuestas permanecerán separadas por cada toma y ocurrencia. El sistema no deducirá que se ha tomado una medicación por haber terminado de comer, no recomendará repetir una toma incierta ni decidirá dosis, tratamiento o cambios de pauta. Su función es recordar y registrar, no ofrecer asistencia clínica.

### 8.2. Executive Activation Assistance (EAA) — modo Active Support

Active Support es la denominación pública de Executive Activation Assistance (EAA). Asistencia de iniciación destinada a reducir la inercia entre saber que hay que realizar una acción y comenzar a ejecutarla. EAA puede emplear mensajes directos, breves y contextualizados que reduzcan la deliberación y propongan un siguiente movimiento concreto.

Grados de firmeza configurables:

| Estilo | Ejemplo |
|---|---|
| Recordatorio | «Es la hora de meditar.» |
| Sugerencia | «¿Qué te parece si meditamos ahora?» |
| Directivo | «Es la hora de meditar. Son sólo diez minutos. No le des más vueltas y ponte a ello.» |
| Orden | «Deja lo que estás haciendo. Es hora de meditar. Empieza ahora.» |

**Principio de firmeza consentida:** la usuaria puede delegar voluntariamente parte de la iniciativa y la supervisión ejecutiva, determinando el grado de firmeza. Esta delegación será configurable y revocable en cualquier momento, sin culpabilización, infantilización, manipulación ni menoscabo de su autonomía.

Parámetros de asistencia: intensidad, persistencia, frecuencia e intervalos de seguimiento, rutinas autorizadas, adaptación al modo operativo y posibilidad de silenciar, posponer, rechazar o finalizar el seguimiento.

Una formulación tipo orden expresa un estilo comunicativo elegido, no otorga al asistente autoridad efectiva. No debe insistir frente a una negativa explícita ni convertir una rutina en una obligación artificial. La ausencia de respuesta nunca equivale a consentimiento ni a realización. Los límites de repeticiones y los periodos de silencio se definirán en el diseño posterior.

### 8.3. Routine Follow-up

Seguimiento contextual después de un intervalo configurable o de un evento de finalización. Puede utilizar preguntas simples y específicas, con posibilidad de omitirlas.

Ejemplo de meditación:

- ¿Has meditado? — Sí / No.
- Si se confirma: ¿Cómo ha ido? — Bien / Regular / Mal.
- ¿Cómo te sientes ahora? — Mejor / Igual / Peor.

Si no se ha realizado, el asistente puede sugerir reprogramar, simplificar o reconsiderar la acción; no registra una finalización inexistente. En caso de ausencia de respuesta se conserva el estado desconocido. Las preguntas y respuestas se ajustan a la clase de rutina, sin aplicar a la medicación las alternativas de duración o dosis propias de otras actividades.

### 8.4. Daily Review

Revisión de cierre del día en forma de asistencia guiada, configurable y de baja demanda ejecutiva:

- Repasar acciones realizadas, rutinas confirmadas y rutinas pendientes de confirmación.
- Identificar obstáculos o cambios de contexto sin culpabilización.
- Dar opción a registrar el estado de regulación percibido y los efectos subjetivos de las rutinas.
- Preservar el contexto para el siguiente día y aportar información para ajustes futuros.

Daily Review no vacía TODAY, no completa acciones automáticamente, no convierte pendientes en incumplimientos ni genera puntuaciones de productividad. También puede simplificarse u omitirse en modo Mínimo.

### 8.5. Routine Metadata

Registros voluntarios, vinculados a cada ocurrencia y con procedencia identificable. Pueden incluir: tipo de rutina, horario o evento, momento de confirmación, intervención realizada, resultado declarado, estado percibido antes o después, obstáculos y preferencias de apoyo.

Los metadatos sirven para aprender de la experiencia declarada, no para vigilar a la usuaria. Deben diferenciar datos declarados, eventos registrados por el sistema e inferencias; un dato ausente no equivale a un resultado negativo. No se condicionará el acceso al núcleo de NHF a que la usuaria proporcione estos datos.

### 8.6. Regulation Analytics

Representación visoespacial y longitudinal del estado funcional percibido y de los patrones de rutina:

| Escala | Finalidad |
|---|---|
| Diaria | Comprender el estado registrado y adaptar el apoyo inmediato. |
| Semanal | Identificar patrones recurrentes y circunstancias favorables. |
| Mensual | Observar tendencias y valorar posibles ajustes. |
| Histórica | Comprender la evolución a largo plazo. |

Intelligent Flow puede sugerir ajustes de horarios, recordatorios, fragmentación u otras formas de apoyo a partir de los patrones observados, indicando el contexto que sustenta la sugerencia y sus limitaciones. Los registros no demuestran causalidad y no constituyen una evaluación clínica ni una medición fisiológica de la homeostasis. No se asignarán puntuaciones clínicas ni se inferirán diagnósticos. La usuaria podrá revisar, corregir, exportar, eliminar y desactivar el uso de estos datos.

## 9. Arquitectura funcional

### 9.1. Flow Engine

Núcleo determinista, responsable del funcionamiento esencial de NHF:

- Gestión de áreas, proyectos, hitos, acciones y Stuff.
- Estados, transiciones de columnas, etiquetas, dependencias e historial.
- Persistencia, recuperación de contexto y sincronización.
- Aplicación consistente de reglas de negocio y autorización de cambios.
- Registro de rutinas, ocurrencias, activadores y confirmaciones diferenciadas; gestión determinista de la programación y de las preferencias de asistencia.
- Persistencia de los registros autorizados de Self-Care y seguimiento, sin que una respuesta generativa altere sus estados.

NHF debe continuar siendo funcional sin Intelligent Flow. El estado operativo autoritativo pertenece a Flow Engine, no a un modelo generativo.

### 9.2. Intelligent Flow

Capa de inteligencia adaptativa subordinada a Flow Engine y a la decisión de la usuaria.

Funciones incluidas:

- Recomendar acciones disponibles y sugerir próximos movimientos.
- Adaptar recomendaciones a los modos Base, Reducido y Mínimo.
- Considerar dependencias, contexto autorizado, prioridad y regulación.
- Sugerir la descomposición de acciones demasiado amplias.
- Facilitar la recuperación de contexto y detectar posibles estancamientos.
- Explicar de forma comprensible las recomendaciones.
- Personalizar las intervenciones de Routine Assistant dentro de los límites consentidos, sugerir ajustes a partir de los metadatos autorizados y adaptar las recomendaciones al estado percibido.

La decisión efectiva pertenece a la usuaria. Intelligent Flow puede formular mensajes en estilo directivo o tipo orden sólo cuando se haya consentido expresamente ese estilo; estos mensajes no confieren al sistema autoridad de ejecución. No modifica autónomamente proyectos, prioridades, datos ni estados. Los cambios se realizan mediante operaciones autorizadas y verificadas por Flow Engine. Los recordatorios y seguimientos configurados se pueden ejecutar conforme a reglas deterministas, sin delegar su autorización al modelo generativo.

### 9.3. Intelligent Flow API

Se incorpora como línea de desarrollo propuesta una API propia, independiente de la interfaz y del proveedor concreto de inferencia. Su alcance abarca contratos de entrada/salida, algoritmos de recomendación, adaptación y detección, y la posibilidad futura de inferencia local. La API propia no presupone disponer de un modelo fundacional propio ni obliga a desarrollar o contratar inferencia en la primera versión.

La selección de proveedor, modelos, despliegue, contratos concretos y grado de integración queda pendiente de diseño y validación.

### 9.4. Focus Stagnation Detection (FSD)

Se incorpora como línea de desarrollo propuesta la detección de acciones posiblemente estancadas, especialmente por permanencia prolongada en TODAY sin avance verificable.

FSD presenta una señal no punitiva y alternativas:

- Mantener la acción en TODAY.
- Fragmentarla en movimientos más pequeños.
- Retirarla a TO-DO.
- Trasladarla a BLOCKED si existe un obstáculo.

La duración por sí sola no demuestra un bloqueo. La usuaria confirma qué hacer; no se aplican traslados silenciosos ni penalizaciones. Los umbrales, señales y frecuencia de avisos se definirán y probarán posteriormente.

```text
                       USUARIA
                   decisión y control
                          │
                       Dashboard
                          │
          ┌──────────── SELF-CARE ────────────┐
          │ Cuidados · Estado · Rutinas       │
          │ Routine Assistant · Analytics    │
          └───────────────┬──────────────────┘
                          │
          Flow Engine ←───┴───→ Intelligent Flow
    reglas, registro y          recomendaciones,
    sincronización              EAA, FSD, API propia*
          │                          │
          └────→ Dynamic Focus ←─────┘
               TODAY / TO-DO / BLOCKED / DONE

* API propia y FSD: líneas incorporadas al alcance, pendientes de concreción técnica.
Self-Care es transversal; la autoridad de cambios reside en Flow Engine bajo control de la usuaria.
```

## 10. Alcance técnico y seguridad por diseño

- Webapp responsive, modular, accesible y utilizable en diferentes tamaños de pantalla.
- Soporte de persistencia y recuperación de contexto, con sincronización multidispositivo contemplada en el alcance.
- Ajustes individuales de presentación y comportamiento.
- Separación entre interfaz, reglas de negocio, persistencia e inteligencia.
- Integración futura con n0m4dH Core como posibilidad arquitectónica por validar; no se presupone que el backend ya esté implementado.
- Autenticación y autorización, aislamiento de datos por usuaria cuando exista persistencia multiusuaria, minimización de datos, gestión segura de credenciales y secretos y protección de comunicaciones.
- Intelligent Flow recibe únicamente el contexto autorizado y necesario para su función. Las respuestas de IA son no confiables hasta su validación por la capa determinista; sin autoridad directa para ejecutar acciones.
- Privacidad y control de los datos; diseño de mecanismos de exportación, eliminación y recuperación sujeto a especificación técnica.
- Separación de los registros sensibles de Self-Care, minimización, permisos específicos y elección voluntaria del uso de esos datos en Intelligent Flow y Analytics; evitar exponer información de medicación o estado personal en notificaciones visibles salvo elección expresa de la usuaria.
- Asistencia y recordatorios básicos operativos sin IA; diseño de programación, notificaciones, deduplicación, zonas horarias, sincronización entre dispositivos y gestión de fallos. No se promete entrega garantizada ni se concibe NHF como sistema crítico de medicación.
- Consentimiento granular para EAA, con controles de pausa y revocación fáciles de localizar; registro de preferencias y límites, sin represalias por desactivar la asistencia.
- Interfaz sin gamificación coercitiva, mensajes culpabilizadores, vigilancia o estímulos innecesarios. Configuración de carga visual y reducción de interrupciones.

## 11. Fuera de alcance de esta versión

- Gestión colaborativa de equipos, organizaciones y supervisión de terceras personas.
- Diagnóstico, evaluación clínica, tratamiento o monitorización sanitaria.
- Gamificación y métricas orientadas a competir o penalizar.
- Automatización autónoma de decisiones o acciones en nombre de la usuaria. Los avisos y seguimientos preconfigurados sí están dentro del alcance.
- Prescripción, recomendación de dosis, decisiones sobre tomas inciertas o cambios de tratamiento; monitorización fisiológica y evaluación clínica automatizada.
- Vigilancia coercitiva, puntuaciones de cumplimiento personal o uso de datos de regulación para penalizar o supervisar a terceras personas.
- Integraciones automáticas con servicios externos y calendarios.
- Monetización y sistemas de pagos.
- Aplicaciones nativas para sistemas móviles o de escritorio.
- Entrenamiento de un modelo fundacional propio como condición para disponer de Intelligent Flow.

## 12. Criterios de validación

El alcance funcional de esta versión podrá considerarse satisfecho cuando:

1. Una usuaria pueda representar áreas, proyectos, hitos, dependencias y acciones independientes.
2. TODAY conserve su contenido y permita alternar acciones sin perder contexto.
3. Sea posible mover acciones entre las cuatro columnas conforme a las reglas de negocio.
4. Los tres modos puedan adaptar la carga de la interfaz sin destruir estado ni generar obligaciones artificiales.
5. Self-Care sea permanente, prioritario y transversal; sus registros de cuidado y estado percibido permitan proponer actividad compatible con los modos operativos sin imponerlos.
6. Sea posible cerrar y recuperar una sesión de trabajo; la sincronización contemplada no debe causar pérdida ni mezcla de datos.
7. Intelligent Flow, cuando esté habilitado, sugiera acciones sin imponer cambios y mantenga operativo el núcleo si falla o se desactiva.
8. FSD, cuando esté habilitado, ofrezca alternativas no punitivas, respetando la decisión de la usuaria.
9. La interfaz permita comprender qué está disponible, qué está bloqueado y cuál es el siguiente movimiento.
10. Routine Assistant permita definir rutinas y ocurrencias, activar avisos antes o después de horarios/eventos configurados y registrar cada respuesta de manera independiente, incluida la incertidumbre; no se confirmen tomas por inferencia ni se dupliquen avisos de forma inadvertida.
11. EAA permita elegir y revocar grado de firmeza, persistencia e intervalos de seguimiento; una negativa detenga la intervención y una ausencia de respuesta no registre cumplimiento.
12. Routine Follow-up y Daily Review permitan recoger información voluntaria, omitir preguntas y cerrar el día sin alterar TODAY ni falsear estados.
13. Regulation Analytics represente los datos disponibles a escala diaria, semanal, mensual e histórica, diferenciando observaciones de inferencias y sin convertirlos en mediciones clínicas.
14. La usuaria pueda modificar preferencias, desactivar personalización y asistencia, y consultar, corregir, exportar o eliminar registros sensibles; el núcleo de NHF permanezca utilizable.

La utilidad se contrastará primero mediante un piloto de uso personal y, posteriormente, si se abre el proyecto a otras personas, con participantes voluntarias y perfiles diversos. No se presupone que una misma configuración sirva a todas.

## 13. Control de cambios respecto a v0.2

| Cambio respecto a v0.2 | Estado en v0.3 |
|---|---|
| Definición fundacional, Dynamic Focus, TODAY persistente, Stuff y cuatro columnas | Conservados |
| Modos Base / Reducido / Mínimo | Conservados; adaptación al estado percibido |
| Homeostatic Regulation → Self-Care | Denominación pública validada; concepto interno conservado |
| Self-Care como núcleo central y transversal | Incorporado conforme a la decisión de alcance |
| Dos campos: favorecer la regulación y adaptar la actividad | Incorporados |
| Routine Assistant | Concepto validado |
| Contextual Triggers y seguimiento individual de rutinas | Funciones incorporadas; nomenclatura y diseño técnico pendientes de validación |
| Daily Review | Función incorporada |
| Routine Metadata y Regulation Analytics | Funciones incorporadas; nombres técnicos y métricas por validar |
| EAA / modo Active Support | Asistencia activa, firmeza consentida y denominación pública Active Support validadas; parámetros detallados abiertos |
| Flow Engine / Intelligent Flow | Conservados; ampliación a rutinas y adaptación |
| Intelligent Flow API propia y FSD | Conservados como líneas de desarrollo; diseño pendiente |

**Notas de alcance:** quedan abiertos la selección de tecnologías, los contratos de la API, algoritmos de recomendación, definición detallada de eventos, ocurrencias y notificaciones, umbrales de FSD, métricas y visualizaciones de Analytics, límites de asistencia, permisos, retención y sincronización de datos, y eventuales contratos con n0m4dH Core. Las denominaciones técnicas propuestas podrán ajustarse durante el diseño; Active Support queda validada como denominación pública de EAA. Esta versión define qué debe resolver NHF y sus límites; no determina el alcance concreto del primer prototipo ni autoriza su publicación.

**Siguiente paso:** elaborar la arquitectura funcional y el modelo de datos, separando las funciones del núcleo determinista, Self-Care, Routine Assistant e Intelligent Flow.

