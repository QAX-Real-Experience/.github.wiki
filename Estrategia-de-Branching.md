# Estrategia de Branching

Para los repositorios de automatización de QAX Real Experience se definen dos ramas principales:

- `main`
- `develop`

## Propósito de cada rama

### `main`
Contiene la versión estable y validada del proyecto.

### `develop`
Contiene la integración de las features aprobadas durante el sprint y es la rama base de trabajo colaborativo.

## Regla general de trabajo
Toda nueva tarea debe iniciar desde la rama `main`, creando una rama feature específica para la tarea asignada.

## Flujo base
1. Actualizar `main`
2. Crear una nueva rama feature desde `main`
3. Desarrollar la automatización correspondiente
4. Abrir Pull Request hacia `develop`
5. Solicitar pair review
6. Corregir observaciones si aplica
7. Solicitar aprobación final del TL de QA
8. Hacer merge hacia `develop`

<img width="1536" height="1024" alt="workflow-git" src="https://github.com/user-attachments/assets/8e7256f7-4de6-4663-bde7-a7a74e33e772" />