## Cuándo crear un issue
Se debe crear un issue cuando durante la revisión en pares

- un error funcional
- una falla de ejecución
- un problema de configuración
- una inconsistencia con el alcance de la tarea
- una desviación respecto a las convenciones del repositorio


## Convención de título
Formato sugerido:

`[BUG] <id-ticket> - <descripcion-corta>`

### Ejemplos
- `[BUG] 12312 - Login api returns invalid assertion`
- `[BUG] 45678 - Checkout flow missing validation`

## Contenido mínimo del issue
- ID de la tarea o HU
- descripción del problema
- comportamiento esperado
- comportamiento actual
- pasos para reproducir
- evidencia si aplica
- referencia al Pull Request relacionado

## Plantilla sugerida
### Título
`[BUG] 12312 - Login api no valida la estructura de la respuesta`

### Descripción
**Contexto:** Error detectado durante pair review.  
**Esperado:** La automatización valida correctamente el response del servicio de login.  
**Actual:** La prueba no esta validando la estructura del json que responde el servicio.  
**Pasos para reproducir:**
1. Ejecutar la suite de login
2. Revisar el escenario de login exitoso

**PR relacionado:** #12