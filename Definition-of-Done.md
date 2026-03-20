
La **Definition of Done** establece las condiciones que debe cumplir una tarea para ser considerada realmente terminada dentro del flujo de trabajo de QAX Real Experience.

Su objetivo es evitar que una tarea se marque como finalizada solo porque “ya se escribió código”, sin haber pasado por validación técnica, revisión en pares y aprobación final.

---

## Una tarea está Done cuando cumple con lo siguiente

- [ ] La automatización fue desarrollada según el alcance definido
- [ ] Se trabajó en la rama feature correspondiente
- [ ] Se respetó la convención de nombres de ramas
- [ ] Se realizaron commits claros y consistentes
- [ ] La solución fue validada localmente por el autor
- [ ] Se abrió Pull Request hacia `develop`
- [ ] Se realizó la revisión en pares
- [ ] El revisor dejó evidencia o comentario de revisión en el PR
- [ ] Si hubo hallazgos, se crearon y atendieron los issues correspondientes
- [ ] El TL de QA realizó la aprobación final
- [ ] El Pull Request fue mergeado correctamente a `develop`

---

## Qué significa Done en este flujo

Dentro de QAX Real Experience, una tarea en estado `Done` significa que:

> “La entrega ya fue revisada, aprobada e integrada a `develop`, quedando lista como parte válida del trabajo del sprint.”

---

## Qué NO significa Done

Una tarea **no** está Done si:

- solo se desarrolló localmente
- aún no tiene PR
- está pendiente de pair review
- está pendiente de aprobación del TL de QA
- todavía tiene observaciones abiertas
- aún presenta conflictos sin resolver
- no ha sido mergeada a `develop`

---

## Validaciones mínimas para considerar Done

### 1. Validación técnica
La automatización cumple lo solicitado por la tarea.

### 2. Validación colaborativa
La automatización ya pasó por revisión en pares o mentoría técnica.

### 3. Validación final
El TL de QA aprobó formalmente el PR.

### 4. Integración
El cambio ya fue incorporado a `develop`.

---

## Nota sobre la rama `main`

En este flujo, `Done` no significa necesariamente que el cambio ya fue promovido a `main`.

La promoción a `main` se considera un paso posterior de estabilización o release.

Por lo tanto:

- `Done` = ya está integrado y aceptado en `develop`
- `main` = versión estable o liberada del proyecto

---

## Responsables de validar el Done

- **Aprendiz:** desarrolla y entrega correctamente
- **Revisor par o mentor:** valida en revisión colaborativa
- **TL de QA:** da la aprobación final para merge
- **Responsable de integración:** asegura que el cambio quede incorporado en `develop`

---

## Ejemplo práctico

Una tarea puede pasar a `Done` cuando:

1. el aprendiz finaliza la automatización
2. abre PR hacia `develop`
3. otro aprendiz o mentor realiza pair review
4. si hay errores, se crean issues y se corrigen
5. el TL de QA revisa y aprueba
6. se hace merge a `develop`

Solo en ese momento la tarea se considera terminada.