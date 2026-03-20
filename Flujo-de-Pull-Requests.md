# Flujo de Pull Requests

## Flujo oficial de entrega

1. El aprendiz recibe una feature o tarea asignada.
2. Actualiza la rama `main`.
3. Crea una rama feature desde `main`.
4. Desarrolla la automatización en su rama.
5. Valida localmente su trabajo.
6. Abre un Pull Request hacia `develop`.
7. Solicita revisión en pares.
8. El revisor ejecuta o valida la entrega.
9. Si encuentra errores, crea un issue.
10. El autor corrige lo necesario.
11. El revisor deja comentario en el pull request indicando que realizó la revisión.
12. Con la aprobación del TL de QA, se realiza merge a `develop`.
13. En la review se hace el paso de `develop` a `main` y se ejecuta el CI/CD 

## Regla importante
Ningún PR debe ser aprobado directamente por el TL de QA sin haber pasado primero por revisión en pares o feedback adicional

<img width="1024" height="1536" alt="workflow-aprendiz" src="https://github.com/user-attachments/assets/1d17fd6f-e1d9-43d0-bf8a-e77579c90b48" />
