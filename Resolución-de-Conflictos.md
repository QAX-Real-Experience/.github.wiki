
## Cómo evitar conflictos
Para reducir conflictos entre ramas:

- actualizar la rama `main` antes de crear una nueva feature branch
- hacer commits pequeños y claros
- abrir PRs a tiempo, sin acumular demasiados cambios
- mantener sincronizada la rama feature si el trabajo se extiende
- respetar naming conventions y estructura del proyecto
- antes de enviar el PR a `develop` realizar un `pull` y si hay algun cambio nuevo realizar un merge en su rama `feature`

## Qué hacer si aparece un conflicto
Si el Pull Request presenta conflictos con `develop`, el autor de la rama debe resolverlos antes de solicitar aprobación final.

## Flujo sugerido
1. Actualizar ramas remotas
2. Cambiar a la rama feature
3. Traer cambios recientes de `develop`
4. Resolver conflictos localmente
5. Validar que todo siga funcionando
6. Hacer commit de la resolución
7. Volver a subir la rama
8. Notificar en el PR que el conflicto fue resuelto

## Regla importante
El conflicto debe ser resuelto por el autor del PR, no por el revisor ni por el TL de QA.

## Buenas prácticas
- no resolver conflictos sin volver a ejecutar el proyecto
- revisar imports, helpers, data providers y archivos de configuración
- validar que no se haya sobrescrito trabajo ajeno