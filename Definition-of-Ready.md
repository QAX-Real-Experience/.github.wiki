
La **Definition of Ready** establece las condiciones mínimas que debe cumplir una tarea antes de pasar al estado `Ready` y poder ser tomada por un aprendiz.

Su objetivo es asegurar que el trabajo tenga suficiente contexto, claridad y viabilidad antes de iniciar la automatización.

---

## Una tarea está Ready cuando cumple con lo siguiente

- [ ] Tiene un **ID de tarea, HU o ticket**
- [ ] Tiene un **título claro y breve**
- [ ] Su objetivo funcional está definido
- [ ] Se entiende qué comportamiento o flujo debe automatizarse
- [ ] Está indicado el **nivel correspondiente** (`APIs` o `Web`)
- [ ] Está definido el **framework o repositorio** en el que el aprendiz debe desarrollar la automatización
- [ ] Tiene criterios mínimos de validación o alcance esperado
- [ ] Puede ser asignada a un aprendiz sin depender de información crítica faltante

---

## Información mínima esperada en una tarea

Cada tarea debe incluir, como mínimo:

### 1. Identificación
- ID o ticket
- nombre o título de la feature

### 2. Contexto
- qué funcionalidad se va a automatizar
- por qué es importante dentro del sprint o del producto

### 3. Alcance
- qué debe cubrir la automatización
- qué no está incluido, si aplica

### 4. Nivel
- APIs
- Web

### 5. Repositorio o framework esperado
Va depender del framework y del nivel del aprendiz que será asignado
Ejemplos:
- Playwright - APIs
- Robot Framework - Web

### 6. Criterio de salida esperado
- qué evidencia o resultado mínimo se espera para considerar la entrega válida

---

## Qué NO debe pasar a Ready

Una tarea no debe moverse a `Ready` si:

- no tiene contexto suficiente
- no está claro qué se debe automatizar
- no se sabe en qué repositorio debe trabajarse
- depende de otra tarea crítica aún no resuelta
- requiere aclaraciones funcionales importantes
- no tiene un alcance mínimo definido

---

## Objetivo del estado Ready

El estado `Ready` significa que:

> “La tarea ya está lo suficientemente clara como para que el aprendiz pueda comenzar a trabajar sin bloqueos importantes desde el primer momento.”

---

## Responsables de asegurar el Ready

La validación para pasar una tarea a `Ready` corresponde a:

- TL de QA
- mentor
- responsable del sprint
- quien esté gestionando el backlog del proyecto

---

## Ejemplo de tarea Ready

### Título
`12312 - Login API`

### Contexto
Automatizar la validación del login exitoso y login inválido para el módulo de autenticación.

### Nivel
`APIs`

### Repositorio
`qax-real-exp-apis-pw`

### Alcance
- validar código de respuesta
- validar estructura del body
- validar mensaje esperado
- cubrir login válido e inválido

### Criterio mínimo esperado
La automatización debe ejecutarse correctamente en local y quedar lista para revisión mediante PR hacia `develop`.