```markdown
# PRJ-EDU-HORARIOS — Módulos del Sistema

---

## Módulo 1 — Seguridad y Acceso

**Tablas:** `rol`, `permiso`, `rol_permiso`, `usuario`, `sesion`, `auditoria`

**Descripción:**
Gestiona la identidad, autenticación y autorización de todos los actores del sistema. Implementa RBAC
(Role-Based Access Control) granular con permisos por módulo, sesiones invalidables en tiempo real y trazabilidad completa de todas las operaciones.

**Justificación técnica:**
El modelo de amenazas STRIDE define 15 controles de seguridad obligatorios para el proyecto. Entre ellos, RBAC explícito, invalidación de tokens y
auditoría inmutable son los de mayor criticidad. La tabla `auditoria` incluye campos de copia (`usuario_documento`, `usuario_nombre`, `usuario_rol`)
para garantizar que el log histórico es autocontenido e inmutable incluso si el usuario es eliminado del sistema, cumpliendo los requisitos de
trazabilidad de la Ley 1581 de protección de datos colombiana. La tabla `sesion` permite desactivar accesos en tiempo real sin esperar expiración natural del token.

---

## Módulo 2 — Catálogos Base

**Tablas:** `sede`, `tipo_ambiente`, `tipo_contrato`, `jornada`, `parametro_sistema`

**Descripción:**
Contiene las entidades de configuración institucional que sirven como referencia para el resto del sistema. Define la geografía física (sedes), la clasificación de espacios (tipo de ambiente), las condiciones de vinculación docente (tipo de contrato), los rangos temporales de operación (jornada) y los parámetros operativos del motor de validación (parámetro_sistema).

**Justificación técnica:**
`sede` es el ancla geográfica del sistema: `instructor`, `ambiente`, `ficha` y `usuario` la referencian para impedir asignaciones entre sedes distintas sin lógica adicional en capa de aplicación. `tipo_contrato` incluye el campo `max_horas_semana` como decisión de modelado preventivo: el documento `kpi-baseline` registra como pregunta abierta diferida a MVP v1.1 si los contratistas tienen un máximo de horas semanales legal distinto al personal de planta. El campo se modela hoy para no romper el esquema cuando esa validación se active. `parametro_sistema` externaliza umbrales del motor de validación (como el porcentaje máximo de ocupación de ambientes) para que sean configurables por un administrador sin requerir redeploy.

---

## Módulo 3 — Programa Académico

**Tablas:** `programa_formacion`, `competencia`, `resultado_aprendizaje`, `competencia_resultado`, `programa_competencia`

**Descripción:**
Modela la estructura curricular del SENA. Define los programas de formación, las competencias que los componen, los Resultados de Aprendizaje del Programa (RAPs) y las relaciones entre ellos. Es la base que habilita la cuádruple restricción del motor de horarios.

**Justificación técnica:**
El levantamiento de requisitos identificó un problema crítico de duplicidad: el mismo resultado de aprendizaje (ej. *Inglés 1*) se registraba múltiples veces porque cada programa lo creaba por separado sin correlación entre sí. La tabla `resultado_aprendizaje` es el catálogo maestro único; los programas referencian ese catálogo a través de `competencia_resultado` en lugar de crear copias. La tabla `programa_competencia` es la fuente de datos de los KPI 2 (tasa de ocupación de ambientes) y KPI 3 (eficiencia del coordinador): sin saber cuántas horas lectivas tiene cada competencia en cada programa no es posible calcular si los ambientes están siendo usados eficientemente. También es la base de la cuarta restricción del motor: que el instructor asignado esté habilitado para esa competencia en ese programa específico.

---

## Módulo 4 — Instructores

**Tablas:** `instructor`, `instructor_competencia`

**Descripción:**
Gestiona el perfil profesional de los instructores y su habilitación para orientar competencias específicas dentro de programas de formación específicos. Es el módulo que implementa la regla de negocio más crítica levantada en la reunión de requisitos.

**Justificación técnica:**
La tabla `instructor` usa el patrón de perfil separado: `usuario` existe primero como entidad de acceso; el perfil de instructor se crea después con sus datos profesionales. La restricción `usuario_id UNIQUE` garantiza la relación 1:1 eliminando la referencia circular que existiría si `usuario` tuviera un `instructor_id`. La tabla `instructor_competencia` es la implementación directa de la regla de negocio levantada en la reunión de requisitos: *"un instructor solo puede ser asignado si existe un registro que lo vincule a esa competencia dentro de ese programa de formación específico"*. La clave única de tres columnas `(instructor_id, competencia_id, programa_id)` refleja que la habilitación es específica por instructor, competencia Y programa: el mismo instructor puede orientar Inglés en Multimedia pero no en Electrónica si no tiene el registro correspondiente.

---

## Módulo 5 — Ambientes

**Tablas:** `ambiente`, `recurso_ambiente`, `disponibilidad_ambiente`

**Descripción:**
Gestiona el inventario de espacios físicos del centro de formación: aulas, laboratorios, talleres y salas de sistemas. Registra sus recursos tecnológicos, capacidad y disponibilidad real por franja horaria.

**Justificación técnica:**
`ambiente` es una de las tres entidades de la triple restricción del motor de validación core definida en `idea-refined`. El JTBD del Administrador de Ambientes en ese documento es *"mantener actualizado el inventario de salones, laboratorios, su capacidad y los recursos tecnológicos que poseen"*: sin `recurso_ambiente` esa información sería texto libre no consultable. La tabla `disponibilidad_ambiente` resuelve un problema que no puede cubrirse solo con ausencia de registros en `horario`: los bloqueos por mantenimiento, reservas especiales o jornadas en que el ambiente no opera son estados explícitos que requieren su propia entidad. Los campos `fecha_desde` y `fecha_hasta` permiten bloqueos temporales sin afectar la disponibilidad general del ambiente. Esta tabla también habilita el Módulo 3 del alcance del MVP: el buscador en tiempo real de ambientes libres por fecha y franja.

---

## Módulo 6 — Fichas y Franjas Horarias

**Tablas:** `franja_horaria`, `ficha`, `extension_ficha`

**Descripción:**
Gestiona los grupos de aprendices (fichas) y los bloques temporales predefinidos sobre los que opera el motor de horarios. Incluye el proceso formal de extensión de vigencia de fichas.

**Justificación técnica:**
`ficha` es una de las tres entidades de la triple restricción del motor. La pregunta abierta bloqueante del documento `kpi-baseline` era: *"¿Cuál es el modelo exacto de definición de una franja horaria?"*. La tabla `franja_horaria` resuelve esa pregunta con un catálogo de franjas predefinidas por jornada, lo que elimina la posibilidad de franjas inconsistentes ingresadas manualmente y habilita el KPI 3 (menos de 30 segundos por bloque programado). El campo `fecha_fin_extendida` en `ficha` permite que una extensión formal actualice la vigencia sin borrar la fecha original; el motor valida contra `COALESCE(fecha_fin_extendida, fecha_fin)`. La tabla `extension_ficha` es el log inmutable de ese proceso formal: el levantamiento de requisitos estableció que *"la extensión tiene que registrarse explícitamente en el sistema antes de poder volver a programar, no es un bypass"*.

---

## Módulo 7 — Aprendices

**Tablas:** `aprendiz`, `aprendiz_ficha`

**Descripción:**
Gestiona el perfil de los aprendices y su matrícula en fichas de formación. Permite rastrear el recorrido académico individual de cada aprendiz incluyendo traslados entre fichas.

**Justificación técnica:**
Sin esta entidad el sistema solo conoce fichas como grupos anónimos y no puede responder preguntas individuales: ¿este aprendiz tiene cruce de horario si está matriculado en dos fichas simultáneas?, ¿cuántas horas de formación lleva acumuladas? El patrón es idéntico al de `instructor`: `usuario` existe primero como entidad de acceso; el perfil de aprendiz se crea después. La restricción `UNIQUE (aprendiz_id, ficha_id)` en `aprendiz_ficha` refleja que en el modelo del SENA un aprendiz pertenece a una ficha una sola vez. Si es trasladado, el `estado` cambia a `trasladado` y se crea un nuevo registro con la ficha destino, preservando el historial completo sin invalidar la restricción de unicidad.

---

## Módulo 8 — Motor de Horarios

**Tablas:** `horario`

**Descripción:**
Tabla central del sistema. Registra cada bloque de asignación académica y garantiza a nivel de base de datos la imposibilidad técnica de guardar un cruce temporal o físico.

**Justificación técnica:**
Las tres restricciones `UNIQUE` de esta tabla son la implementación técnica de la triple restricción del motor definida en `idea-refined`: mismo instructor, mismo ambiente, misma ficha, en la misma franja y fecha. PostgreSQL las aplica de forma atómica, garantizando la meta del KPI 1 a 90 días (0% de cruces) incluso ante operaciones concurrentes. La incorporación de `competencia_id` como FK directa en `horario` fue la decisión de diseño derivada del levantamiento de requisitos: habilita la cuarta restricción (que el instructor esté habilitado para esa competencia en el programa de la ficha) sin requerir joins adicionales en la validación crítica. El campo `created_by` vincula cada bloque al coordinador que lo creó para trazabilidad individual.

**Cuádruple restricción del motor:**

```
✅ Instructor libre en esa franja y fecha
✅ Ambiente libre en esa franja y fecha
✅ Ficha libre en esa franja y fecha
✅ Ficha vigente — fecha fin no vencida (COALESCE fecha_fin_extendida, fecha_fin)
✅ Instructor habilitado para esa competencia en ese programa específico
```

---

## Módulo 9 — Observaciones

**Tablas:** `observacion`, `observacion_estado`

**Descripción:**
Sistema de registro y seguimiento de problemas, conflictos e incidencias vinculados a horarios, instructores, ambientes o fichas. Es la fuente de datos del KPI 1.

**Justificación técnica:**
El KPI 1 de `kpi-baseline` se calcula directamente desde esta tabla: `(observaciones tipo=cruce / total franjas activas) * 100`. El riesgo 4 del mismo documento advierte que sin un sistema rápido de clasificación el módulo se convierte en un basurero inmanejable de texto libre. Los campos `severidad` (info / warning / critical) y `tipo` (cruce / queja / solicitud / incidencia) son exactamente los clasificadores que evitan ese escenario. Los campos FK nullable (`ficha_id`, `instructor_id`, `ambiente_id`, `horario_id`) permiten vincular la observación al contexto específico sin requerir todos los vínculos simultáneamente. La tabla `observacion_estado` convierte el estado en un log de eventos medible: sin historial de transiciones no es posible calcular el tiempo de resolución ni saber quién gestionó cada caso.

---

## Módulo 10 — Notificaciones

**Tablas:** `notificacion`

**Descripción:**
Sistema de notificaciones internas del sistema. Permite comunicar eventos relevantes a los usuarios directamente en la plataforma.

**Justificación técnica:**
El documento `idea-refined` define explícitamente que las notificaciones Push, SMS y WhatsApp están fuera del alcance del MVP. Sin embargo, los flujos internos del sistema generan eventos que deben comunicarse al usuario sin requerir que este consulte activamente: aprobación de una extensión de ficha, resolución de una observación, o detección de un conflicto potencial. Los campos `referencia_id` y `referencia_tabla` implementan el patrón de notificación navegable: el usuario hace clic y el sistema lo lleva directamente al registro que generó el evento, sin necesidad de buscar en múltiples módulos.

---

## Resumen de Módulos

| # | Módulo | Tablas | Fuente |
|---|--------|--------|--------|
| 1 | Seguridad y Acceso | 6 | Modelo STRIDE / Ley 1581 |
| 2 | Catálogos Base | 5 | `idea-refined`, `kpi-baseline` |
| 3 | Programa Académico | 5 | Levantamiento de requisitos |
| 4 | Instructores | 2 | Levantamiento de requisitos |
| 5 | Ambientes | 3 | `idea-refined` — JTBD Admin Ambientes |
| 6 | Fichas y Franjas | 3 | `kpi-baseline` — Pregunta bloqueante |
| 7 | Aprendices | 2 | Reglas de negocio SENA |
| 8 | Motor de Horarios | 1 | `idea-refined` — Core MVP |
| 9 | Observaciones | 2 | `kpi-baseline` — KPI 1 |
| 10 | Notificaciones | 1 | `idea-refined` — Fuera de alcance Push |
| | **Total** | **30** | |
```
