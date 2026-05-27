```markdown
# PRJ-EDU-HORARIOS — Modelo Relacional
**30 tablas | PostgreSQL | 3FN | UUID | Español | Singular**

---

## GRUPO 1 — CATÁLOGOS BASE

### 1. sede
```
id           UUID PK
nombre       VARCHAR
direccion    VARCHAR
ciudad       VARCHAR
activo       BOOLEAN
created_at   TIMESTAMP
updated_at   TIMESTAMP
```
**Justificación:** El SENA opera por sedes regionales. `instructor`, `ambiente`, `ficha` y `usuario` referencian `sede` para garantizar que las asignaciones respetan la geografía física. Sin esta tabla no se puede validar que un instructor de la Sede Norte no sea asignado a un ambiente de la Sede Sur.

---

### 2. tipo_ambiente
```
id           UUID PK
nombre       VARCHAR
descripcion  TEXT
created_at   TIMESTAMP
updated_at   TIMESTAMP
```
**Justificación:** El administrador de ambientes necesita diferenciar entre un aula estándar y un laboratorio especializado. Normalizar el tipo evita valores de texto libre inconsistentes en `ambiente`.

---

### 3. tipo_contrato
```
id                UUID PK
nombre            VARCHAR
max_horas_semana  INTEGER
created_at        TIMESTAMP
updated_at        TIMESTAMP
```
**Justificación:** El campo `max_horas_semana` se modela ahora en el catálogo para no romper el esquema cuando la validación de horas máximas por tipo de vinculación se active. Es el patrón correcto: modelar el dato hoy, activar la validación después.

---

### 4. jornada
```
id           UUID PK
nombre       VARCHAR
hora_inicio  TIME
hora_fin     TIME
created_at   TIMESTAMP
updated_at   TIMESTAMP
```
**Justificación:** Normalizar la jornada en su propia tabla permite que `franja_horaria` y `ficha` la referencien sin duplicar los rangos de tiempo. También permite agregar jornadas especiales sin tocar el esquema.

---

### 5. parametro_sistema
```
id           UUID PK
clave        VARCHAR UNIQUE
valor        TEXT
descripcion  TEXT
created_at   TIMESTAMP
updated_at   TIMESTAMP
```
**Justificación:** Permite externalizar configuraciones del motor de validación sin requerir redeploy. Es práctica estándar en sistemas institucionales donde los parámetros operativos los gestiona un administrador, no un desarrollador.

---

## GRUPO 2 — SEGURIDAD Y ACCESO

### 6. rol
```
id           UUID PK
nombre       VARCHAR UNIQUE
descripcion  TEXT
created_at   TIMESTAMP
updated_at   TIMESTAMP
```
**Justificación:** Exige RBAC explícito. Los roles del sistema están definidos en el PRD: Coordinador Académico, Instructor, Administrador. Sin esta tabla `rol` es solo una etiqueta de texto en `usuario` sin control real sobre qué acciones puede ejecutar cada perfil.

---

### 7. permiso
```
id           UUID PK
codigo       VARCHAR UNIQUE
descripcion  TEXT
modulo       VARCHAR
created_at   TIMESTAMP
updated_at   TIMESTAMP
```
**Justificación:** Sin permisos granulares, RBAC se reduce a verificar el nombre del rol, lo que obliga a cambiar código cuando las reglas de acceso evolucionan. Con esta tabla el sistema verifica en cada endpoint si el rol tiene el código de permiso requerido, sin tocar lógica de negocio.

---

### 8. rol_permiso
```
id           UUID PK
rol_id       UUID FK → rol.id
permiso_id   UUID FK → permiso.id
created_at   TIMESTAMP
UNIQUE (rol_id, permiso_id)
```
**Justificación:** Tabla puente N:M entre `rol` y `permiso`. Requerida por 3FN. La restricción UNIQUE evita duplicar la asignación del mismo permiso al mismo rol.

---

### 9. usuario
```
id               UUID PK
documento        VARCHAR UNIQUE
nombre           VARCHAR
apellido         VARCHAR
correo           VARCHAR UNIQUE
contrasena_hash  VARCHAR
rol_id           UUID FK → rol.id
sede_id          UUID FK → sede.id
activo           BOOLEAN
created_at       TIMESTAMP
updated_at       TIMESTAMP
```
**Justificación:** Entidad central de seguridad. Referenciada por `instructor`, `aprendiz`, `auditoria`, `sesion` y `notificacion`. La columna `contrasena_hash` almacena exclusivamente el hash, nunca la contraseña en claro. La FK a `rol` establece el perfil de acceso. La FK a `sede` permite restringir la visibilidad de datos por sede sin lógica adicional.

---

### 10. sesion
```
id           UUID PK
usuario_id   UUID FK → usuario.id
token_hash   VARCHAR
ip_origen    VARCHAR
user_agent   VARCHAR
activa       BOOLEAN
expires_at   TIMESTAMP
created_at   TIMESTAMP
updated_at   TIMESTAMP
```
**Justificación:** Sin esta tabla no existe mecanismo para invalidar tokens cuando un usuario es desactivado o su rol cambia en tiempo real. El campo `token_hash` guarda solo el hash del token, nunca el valor en claro.

---

### 11. auditoria
```
id                 UUID PK
tabla_afectada     VARCHAR
registro_id        UUID
accion             VARCHAR
datos_anteriores   JSONB
datos_nuevos       JSONB
usuario_id         UUID NULL FK → usuario.id  (SET NULL on DELETE)
usuario_documento  VARCHAR
usuario_nombre     VARCHAR
usuario_rol        VARCHAR
ip_origen          VARCHAR
created_at         TIMESTAMP
```
**Justificación:** Los campos de copia (`usuario_documento`, `usuario_nombre`, `usuario_rol`) garantizan que el log es autocontenido e inmutable incluso si el usuario es eliminado. La FK `usuario_id` es nullable con SET NULL on DELETE para no perder el registro histórico. El tipo JSONB permite consultas sobre el estado anterior y posterior de cualquier registro sin esquema fijo adicional.

---

## GRUPO 3 — PROGRAMA ACADÉMICO

### 12. programa_formacion
```
id               UUID PK
nombre           VARCHAR
codigo           VARCHAR UNIQUE
nivel_formacion  VARCHAR
duracion_meses   INTEGER
activo           BOOLEAN
created_at       TIMESTAMP
updated_at       TIMESTAMP
```
**Justificación:** Entidad raíz del dominio académico del SENA. `ficha`, `instructor_competencia` y `programa_competencia` dependen de ella. El campo `codigo` es UNIQUE porque el SENA asigna códigos de programa oficiales que son la llave de identificación institucional.

---

### 13. competencia
```
id           UUID PK
codigo       VARCHAR UNIQUE
nombre       VARCHAR
descripcion  TEXT
activo       BOOLEAN
created_at   TIMESTAMP
updated_at   TIMESTAMP
```
**Justificación:** El SENA evalúa por competencias. Esta es la entidad maestra del catálogo académico. Un instructor solo puede ser asignado si existe un registro que lo vincule a esa competencia dentro de ese programa de formación específico. Sin esta entidad como catálogo independiente esa validación no es posible.

---

### 14. resultado_aprendizaje
```
id           UUID PK
codigo       VARCHAR UNIQUE
nombre       VARCHAR
descripcion  TEXT
activo       BOOLEAN
created_at   TIMESTAMP
updated_at   TIMESTAMP
```
**Justificación:** Catálogo maestro único de RAPs. Evita que el mismo resultado se registre múltiples veces porque cada programa lo crea por separado. Cada programa referencia este catálogo a través de `competencia_resultado`, no crea copias.

---

### 15. competencia_resultado
```
id              UUID PK
competencia_id  UUID FK → competencia.id
resultado_id    UUID FK → resultado_aprendizaje.id
created_at      TIMESTAMP
UNIQUE (competencia_id, resultado_id)
```
**Justificación:** Tabla puente N:M entre `competencia` y `resultado_aprendizaje`. Una competencia agrupa varios RAPs y un RAP puede pertenecer a varias competencias. La restricción UNIQUE evita registrar la misma relación dos veces.

---

### 16. programa_competencia
```
id              UUID PK
programa_id     UUID FK → programa_formacion.id
competencia_id  UUID FK → competencia.id
horas_lectivas  INTEGER
activo          BOOLEAN
created_at      TIMESTAMP
UNIQUE (programa_id, competencia_id)
```
**Justificación:** Define qué competencias componen cada programa y cuántas horas lectivas tiene cada una. Habilita el cálculo de KPIs de ocupación y eficiencia. También es la base para validar que el instructor asignado está habilitado para esa competencia en ese programa específico.

---

## GRUPO 4 — INSTRUCTORES

### 17. instructor
```
id                UUID PK
usuario_id        UUID UNIQUE FK → usuario.id
documento         VARCHAR UNIQUE
nombre            VARCHAR
apellido          VARCHAR
correo            VARCHAR UNIQUE
telefono          VARCHAR
tipo_contrato_id  UUID FK → tipo_contrato.id
sede_id           UUID FK → sede.id
activo            BOOLEAN
created_at        TIMESTAMP
updated_at        TIMESTAMP
```
**Justificación:** La restricción `usuario_id UNIQUE` garantiza la relación 1:1 con `usuario`. El usuario existe primero como entidad de acceso; el perfil de instructor se crea después con sus datos profesionales específicos. La FK a `tipo_contrato` habilita la futura validación de horas máximas semanales por tipo de vinculación.

---

### 18. instructor_competencia
```
id              UUID PK
instructor_id   UUID FK → instructor.id
competencia_id  UUID FK → competencia.id
programa_id     UUID FK → programa_formacion.id
fecha_inicio    DATE
fecha_fin       DATE
activo          BOOLEAN
created_at      TIMESTAMP
updated_at      TIMESTAMP
UNIQUE (instructor_id, competencia_id, programa_id)
```
**Justificación:** Implementa la regla de negocio: un instructor solo puede ser asignado si existe un registro que lo vincule a esa competencia dentro de ese programa específico. La clave única de tres columnas refleja que la habilitación es específica por instructor, competencia Y programa. Los campos `fecha_inicio` y `fecha_fin` permiten habilitaciones temporales o por contrato.

---

## GRUPO 5 — AMBIENTES

### 19. ambiente
```
id                UUID PK
codigo            VARCHAR UNIQUE
nombre            VARCHAR
capacidad         INTEGER
ubicacion         VARCHAR
sede_id           UUID FK → sede.id
tipo_ambiente_id  UUID FK → tipo_ambiente.id
activo            BOOLEAN
created_at        TIMESTAMP
updated_at        TIMESTAMP
```
**Justificación:** Una de las tres restricciones del motor de validación core del MVP. El `codigo` UNIQUE es el identificador físico del SENA. La `capacidad` permite validación futura contra `numero_aprendices` de la ficha. La FK a `sede` impide asignar un ambiente de otra sede.

---

### 20. recurso_ambiente
```
id           UUID PK
ambiente_id  UUID FK → ambiente.id
nombre       VARCHAR
cantidad     INTEGER
created_at   TIMESTAMP
updated_at   TIMESTAMP
```
**Justificación:** Sin esta tabla la descripción de recursos es texto libre no consultable. Con ella el coordinador puede buscar ambientes que tengan los recursos tecnológicos requeridos para su ficha.

---

### 21. disponibilidad_ambiente
```
id              UUID PK
ambiente_id     UUID FK → ambiente.id
dia_semana      SMALLINT
franja_id       UUID FK → franja_horaria.id
disponible      BOOLEAN
motivo_bloqueo  VARCHAR NULL
fecha_desde     DATE NULL
fecha_hasta     DATE NULL
created_at      TIMESTAMP
updated_at      TIMESTAMP
```
**Justificación:** Sin esta tabla el sistema solo puede inferir disponibilidad por ausencia de `horario`, lo que no contempla bloqueos por mantenimiento o reservas especiales. Los campos `fecha_desde` y `fecha_hasta` permiten bloqueos temporales sin afectar la disponibilidad general del ambiente.

---

## GRUPO 6 — FICHAS Y FRANJAS

### 22. franja_horaria
```
id           UUID PK
nombre       VARCHAR
hora_inicio  TIME
hora_fin     TIME
jornada_id   UUID FK → jornada.id
activo       BOOLEAN
created_at   TIMESTAMP
updated_at   TIMESTAMP
```
**Justificación:** El coordinador selecciona una franja del catálogo en lugar de ingresar horas manualmente, lo que elimina franjas inconsistentes y es lo que habilita el KPI de tiempo por bloque programado.

---

### 23. ficha
```
id                   UUID PK
codigo               VARCHAR UNIQUE
programa_id          UUID FK → programa_formacion.id
sede_id              UUID FK → sede.id
jornada_id           UUID FK → jornada.id
fecha_inicio         DATE
fecha_fin            DATE
fecha_fin_extendida  DATE NULL
numero_aprendices    INTEGER
activo               BOOLEAN
created_at           TIMESTAMP
updated_at           TIMESTAMP
```
**Justificación:** Una de las tres restricciones del motor de validación core. Una ficha con fecha fin vencida no puede recibir nuevas asignaciones de horario. El campo `fecha_fin_extendida` permite que una extensión formal actualice este valor sin borrar la fecha original. El motor valida contra `COALESCE(fecha_fin_extendida, fecha_fin)`.

---

### 24. extension_ficha
```
id                  UUID PK
ficha_id            UUID FK → ficha.id
fecha_fin_anterior  DATE
fecha_fin_nueva     DATE
motivo              TEXT
usuario_id          UUID FK → usuario.id
created_at          TIMESTAMP
```
**Justificación:** La extensión de fecha fin debe registrarse explícitamente en el sistema antes de poder volver a programar. No es un bypass, es un proceso formal. Esta tabla es el log inmutable de ese proceso: quién extendió, cuándo, por qué y desde qué fecha hasta cuál.

---

## GRUPO 7 — APRENDICES

### 25. aprendiz
```
id           UUID PK
usuario_id   UUID UNIQUE FK → usuario.id
documento    VARCHAR UNIQUE
nombre       VARCHAR
apellido     VARCHAR
correo       VARCHAR UNIQUE
telefono     VARCHAR
sede_id      UUID FK → sede.id
activo       BOOLEAN
created_at   TIMESTAMP
updated_at   TIMESTAMP
```
**Justificación:** Sin esta entidad el sistema solo conoce fichas como grupos anónimos y no puede individualizar al aprendiz para validar cruces de horario o acumular horas de formación. La restricción `usuario_id UNIQUE` garantiza la relación 1:1.

---

### 26. aprendiz_ficha
```
id               UUID PK
aprendiz_id      UUID FK → aprendiz.id
ficha_id         UUID FK → ficha.id
fecha_matricula  DATE
estado           VARCHAR
created_at       TIMESTAMP
updated_at       TIMESTAMP
UNIQUE (aprendiz_id, ficha_id)
```
**Justificación:** Tabla puente con historial entre `aprendiz` y `ficha`. Si el aprendiz es trasladado, el `estado` cambia a `trasladado` y se crea un nuevo registro con la ficha destino, preservando el historial completo.

---

## GRUPO 8 — HORARIOS

### 27. horario
```
id                 UUID PK
ficha_id           UUID FK → ficha.id
instructor_id      UUID FK → instructor.id
ambiente_id        UUID FK → ambiente.id
competencia_id     UUID FK → competencia.id
franja_horaria_id  UUID FK → franja_horaria.id
fecha              DATE
estado             VARCHAR
created_by         UUID FK → usuario.id
created_at         TIMESTAMP
updated_at         TIMESTAMP
UNIQUE (instructor_id, franja_horaria_id, fecha)
UNIQUE (ambiente_id,   franja_horaria_id, fecha)
UNIQUE (ficha_id,      franja_horaria_id, fecha)
```
**Justificación:** Tabla central del sistema. Las tres restricciones UNIQUE son la implementación técnica de la triple restricción del motor de validación. PostgreSQL garantiza la imposibilidad técnica de guardar un cruce a nivel de base de datos (KPI 1: 0% de cruces). La FK a `competencia_id` habilita la cuádruple restricción: que el instructor esté habilitado para esa competencia en el programa de la ficha.

---

## GRUPO 9 — OBSERVACIONES

### 28. observacion
```
id               UUID PK
tipo             VARCHAR
severidad        VARCHAR
descripcion      TEXT
estado           VARCHAR
ficha_id         UUID NULL FK → ficha.id
instructor_id    UUID NULL FK → instructor.id
ambiente_id      UUID NULL FK → ambiente.id
horario_id       UUID NULL FK → horario.id
reportado_por    UUID FK → usuario.id
resuelto_por     UUID NULL FK → usuario.id
fecha_resolucion TIMESTAMP NULL
created_at       TIMESTAMP
updated_at       TIMESTAMP
```
**Justificación:** El KPI de conflictos se mide desde esta tabla. Los campos nullable permiten que una observación se vincule al contexto específico sin requerir todos los vínculos. Los campos `severidad` y `tipo` son los clasificadores que evitan que el módulo se convierta en un basurero inmanejable.

---

### 29. observacion_estado
```
id               UUID PK
observacion_id   UUID FK → observacion.id
estado_anterior  VARCHAR
estado_nuevo     VARCHAR
comentario       TEXT NULL
usuario_id       UUID FK → usuario.id
created_at       TIMESTAMP
```
**Justificación:** Sin historial de estados no es posible calcular el tiempo de resolución de una observación ni saber quién la gestionó. Esta tabla convierte el estado en un log de eventos medible y auditable.

---

## GRUPO 10 — NOTIFICACIONES

### 30. notificacion
```
id               UUID PK
usuario_id       UUID FK → usuario.id
titulo           VARCHAR
mensaje          TEXT
tipo             VARCHAR
leida            BOOLEAN
referencia_id    UUID NULL
referencia_tabla VARCHAR NULL
created_at       TIMESTAMP
```
**Justificación:** Los campos `referencia_id` y `referencia_tabla` permiten que la notificación sea navegable: el usuario puede hacer clic y llegar directamente al horario, observación o ficha que generó el evento.

---

## Mapa de Relaciones entre Grupos

```
sede ──────────────┬──── ambiente ──── tipo_ambiente
                   ├──── instructor ── tipo_contrato
                   ├──── ficha
                   ├──── aprendiz
                   └──── usuario ───── rol ──── rol_permiso ──── permiso

usuario ───────────┬──── sesion
                   ├──── auditoria
                   ├──── notificacion
                   ├──── instructor (usuario_id UNIQUE)
                   └──── aprendiz   (usuario_id UNIQUE)

programa_formacion ┬──── programa_competencia ──── competencia
                   │                                    └──── competencia_resultado ──── resultado_aprendizaje
                   ├──── ficha
                   └──── instructor_competencia

ficha ─────────────┬──── extension_ficha
                   ├──── horario
                   └──── aprendiz_ficha ──── aprendiz

horario ───────────┬──── instructor
                   ├──── ambiente
                   ├──── franja_horaria ──── jornada
                   └──── observacion

ambiente ──────────┬──── recurso_ambiente
                   └──── disponibilidad_ambiente ──── franja_horaria

observacion ───────└──── observacion_estado
```

---

## Restricciones Únicas del Motor — Resumen

```
horario:
  UNIQUE (instructor_id, franja_horaria_id, fecha)    ← instructor no puede estar en dos lugares
  UNIQUE (ambiente_id,   franja_horaria_id, fecha)    ← ambiente no puede tener dos grupos
  UNIQUE (ficha_id,      franja_horaria_id, fecha)    ← ficha no puede tener dos bloques

aprendiz_ficha:
  UNIQUE (aprendiz_id, ficha_id)                      ← aprendiz no se matricula dos veces en la misma ficha

rol_permiso:
  UNIQUE (rol_id, permiso_id)                         ← no se duplica la asignación de permisos

programa_competencia:
  UNIQUE (programa_id, competencia_id)                ← una competencia aparece una sola vez por programa

instructor_competencia:
  UNIQUE (instructor_id, competencia_id, programa_id) ← habilitación específica por programa

competencia_resultado:
  UNIQUE (competencia_id, resultado_id)               ← un RAP no se vincula dos veces a la misma competencia
```

---

## Cuádruple Restricción — Motor de Validación

```
ANTES (triple)                        AHORA (cuádruple + vigencia)
──────────────────────────────────    ────────────────────────────────────────────────────
✅ Instructor libre                   ✅ Instructor libre
✅ Ambiente libre                     ✅ Ambiente libre
✅ Ficha libre                        ✅ Ficha libre
                                      ✅ Ficha vigente (fecha fin no vencida)
                                      ✅ Instructor habilitado para esa competencia
                                         en ese programa específico
```
```