
El tablero de QAX Real Experience permite visualizar el avance de cada tarea o feature dentro del flujo de trabajo de automatización.

Cada tarjeta debe avanzar de forma ordenada por los siguientes estados:

- `Backlog`
- `Ready`
- `In Progress`
- `In Review`
- `In Review TL`
- `Done`
- `Released`

---

## 1. Backlog

### Descripción
Estado inicial donde se registran las tareas, historias de usuario o features pendientes por trabajar.

### Qué significa
La tarea existe, pero todavía no está preparada para ser tomada por un aprendiz.

### Características
- aún no ha sido asignada formalmente
- puede requerir refinamiento o definición adicional
- no debe iniciarse trabajo técnico todavía

### Responsable
TL de QA, mentor o responsable del sprint.

---

## 2. Ready

### Descripción
La tarea ya está suficientemente clara y lista para ser asignado a un aprendiz.

### Qué significa
La feature tiene el contexto mínimo necesario para comenzar la automatización.

### Criterios para estar en Ready
- la tarea está definida
- existe alcance claro
- se conoce el nivel al que corresponde (`APIs` o `Web`)
- está identificado el repositorio o framework aplicable
- puede ser asignada a un participante

### Responsable
TL de QA, mentor o responsable del sprint.

---

## 3. In Progress

### Descripción
El aprendiz ya comenzó el desarrollo de la automatización en su rama feature.

### Qué significa
La tarea está siendo ejecutada activamente.

### Actividades típicas en este estado
- creación de rama feature
- implementación de la automatización
- validaciones locales
- preparación de evidencia o documentación técnica si aplica

### Criterios para mover a In Progress
- la tarea fue asignada
- el aprendiz ya inició trabajo técnico
- existe una rama creada para la tarea

### Responsable
Aprendiz asignado.

---

## 4. In Review

### Descripción
La automatización ya fue entregada mediante Pull Request hacia `develop` y está en revisión en pares.

### Qué significa
El trabajo del aprendiz ya está listo para ser revisado por otro aprendiz o por un mentor, antes de pasar a validación final.

### Actividades típicas en este estado
- revisión de ejecución
- validación de alcance
- revisión de estructura y resultados
- comentarios de feedback
- creación de issues si se detectan errores

### Criterios para mover a In Review
- el Pull Request fue creado hacia `develop`
- se solicitó pair review
- el trabajo ya no está en desarrollo activo inicial

### Resultado esperado
- aprobación de la revisión en pares
- o generación de issues / solicitudes de corrección

### Responsable
Revisor par o mentor.

---

## 5. In Review TL

### Descripción
La revisión en pares ya fue completada y ahora el Pull Request está pendiente de validación final por parte del TL de QA.

### Qué significa
La entrega ya superó la validación colaborativa y está lista para revisión técnica final antes del merge.

### Actividades típicas en este estado
- revisión técnica final
- verificación de cumplimiento del flujo
- confirmación de que el PR está listo para integrarse a `develop`

### Criterios para mover a In Review TL
- pair review completado
- comentario de revisión registrado en el PR
- issues resueltos o aclarados
- el PR está listo para aprobación final

### Responsable
TL de QA.

---

## 6. Done

### Descripción
La tarea ya fue aprobada, integrada correctamente y está lista como entrega terminada del sprint para futura promoción a `main`.

### Qué significa
La automatización ya pasó por el flujo de revisión y quedó aceptada en `develop`.

### Criterios para estar en Done
- PR aprobado por el TL de QA
- merge realizado hacia `develop`
- sin bloqueos pendientes
- lista para formar parte de una futura salida estable hacia `main`

### Nota importante
En este flujo, `Done` no significa necesariamente que ya está en `main`, sino que ya quedó finalizada y validada como entrega aceptada en `develop`, lista para promoción estable.

### Responsable
TL de QA o responsable de integración.

---

## Flujo visual recomendado

`Backlog → Ready → In Progress → In Review → In Review TL → Done`

---

## Reglas generales del tablero

- una tarea no debe saltarse estados sin justificación
- `In Review` corresponde a revisión en pares
- `In Review TL` corresponde únicamente a la revisión final del TL de QA
- solo las tareas validadas y con merge a `develop` pueden pasar a `Done`
- si durante una revisión se detectan errores, la tarea puede volver temporalmente a `In Progress`

---

## Casos especiales

### Si la revisión en pares encuentra errores
La tarea puede:
- quedarse en `In Review` mientras se documentan observaciones
- o volver a `In Progress` si requiere retrabajo del aprendiz

### Si el TL de QA solicita ajustes
La tarea vuelve a `In Progress` hasta que el aprendiz realice los cambios necesarios y actualice el PR

### Si el PR ya fue mergeado a `develop`
La tarea puede pasar a `Done`