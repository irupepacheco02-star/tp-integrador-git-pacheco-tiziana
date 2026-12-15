```markdown
# Apuntes Técnicos y Notas de Trabajo - Git y GitHub

## 1. Las Tres Zonas de Git
- **Working Directory**: Espacio de trabajo local donde se crean y modifican los archivos.
- **Staging Area**: Área de preparación donde se seleccionan los cambios antes de ser confirmados (`git add`).
- **Repository**: Registro permanente en el historial del proyecto mediante puntos de control (`git commit`).

## 2. Comandos Relevantes y Utilidad
- `git reset`: Permite quitar archivos del Staging Area sin perder las modificaciones locales en el archivo.
- `git pull`: Descarga e integra en el repositorio local los commits creados o fusionados en el repositorio remoto.

## 3. Buenas Prácticas de Versionado
- Realizar commits pequeños y frecuentes orientados a una sola tarea.
- Redactar mensajes de commit claros y en modo imperativo.
- Desarrollar nuevas funcionalidades o correcciones en ramas secundarias antes de integrarlas a la rama principal (`main`).