## Datos del estudiante: Pacheco Tiziana Irupé

## Curso: Git y GitHub para Proyectos Digitales - Nodo Teccnológico.

## Registro de Comandos Utilizados
1. **Configuración y Navegación**: `git config --global user.name`, `pwd`, `ls`, `cd`, `mkdir`.
2. **Inicialización y Estado**: `git init`, `git status`.
3. **Gestión del Staging Area y Commits**:
   - `git add README.md`: Agrega el archivo al Staging Area.
   - `git add docs/notas.md`: Prepara el archivo de notas.
   - `git reset docs/notas.md`: Se utilizó para quitar el archivo del Staging Area y verificar que volvió al estado sin preparar.
   - `git commit -m`: Para registrar puntos de control con mensajes descriptivos.
   - `git log --oneline`: Para consultar el historial de versiones resumido.
4. **Conexión Remota y Sincronización**:
   - `git remote add origin`: Para conectar el repositorio local con GitHub.
   - `git remote -v`: Para verificar la URL del servidor remoto.
   - `git push -u origin main`: Para publicar la rama principal en la nube.
   - `git pull`: Utilizado para traer al repositorio local los cambios y fusiones realizados en GitHub.
5. **Manejo de Ramas**:
   - `git switch -c mejora-documentacion`: Creación y cambio a la primera rama secundaria.
   - `git switch -c correccion-documentacion`: Creación de la rama para subsanar observaciones.
   - `git switch main`: Regreso a la rama principal.

# Reporte de Entrega - Trabajo Práctico Integrador

## 👤 Datos del Estudiante
- **Nombre y Apellido:** Tiziana Pacheco
- **Curso:** Introducción a Git y GitHub para la Gestión de Proyectos Digitales

## 🔗 Enlaces del Proyecto
- **Repositorio Público:** https://github.com/Tiziana/tp-integrador-git-pacheco-tiziana
- **Issue Vinculada:** #2 (Completar documentación en README.md, notas.md y ampliar ENTREGA.md)
- **Pull Request:** [Se generará al integrar la rama correccion-documentacion]

## 🛠️ Registro de Comandos Utilizados
1. **Configuración y Navegación**: `git config --global user.name`, `pwd`, `ls`, `cd`, `mkdir`.
2. **Inicialización y Estado**: `git init`, `git status`.
3. **Gestión del Staging Area y Commits**:
   - `git add README.md`: Agrega el archivo al Staging Area.
   - `git add docs/notas.md`: Prepara el archivo de notas.
   - `git reset docs/notas.md`: Se utilizó para quitar el archivo del Staging Area y verificar que volvió al estado sin preparar.
   - `git commit -m`: Para registrar puntos de control con mensajes descriptivos.
   - `git log --oneline`: Para consultar el historial de versiones resumido.
4. **Conexión Remota y Sincronización**:
   - `git remote add origin`: Para conectar el repositorio local con GitHub.
   - `git remote -v`: Para verificar la URL del servidor remoto.
   - `git push -u origin main`: Para publicar la rama principal en la nube.
   - `git pull`: Utilizado para traer al repositorio local los cambios y fusiones realizados en GitHub.
5. **Manejo de Ramas**:
   - `git switch -c mejora-documentacion`: Creación y cambio a la primera rama secundaria.
   - `git switch -c correccion-documentacion`: Creación de la rama para subsanar observaciones.
   - `git switch main`: Regreso a la rama principal.

## Descripción del Proceso
1. **Inicialización Local**: Se creó la estructura de directorios (`docs/`) y los archivos iniciales, e inicializó el repositorio con `git init`.
2. **Práctica del Staging Area**: Se probó el uso del comando `git reset` agregando `docs/notas.md` al Staging Area y removiéndolo antes del commit para comprender el flujo entre el Working Directory y la preparación de cambios.
3. **Publicación Remota**: Se creó el repositorio público en GitHub y se vinculó mediante `git remote add origin`.
4. **Flujo con Ramas y Pull Requests**: Se abrieron ramas secundarias de trabajo (`mejora-documentacion` y `correccion-documentacion`), en las cuales se completó la documentación y se enviaron commits a GitHub vinculados a Issues.

## Problemas Encontrados y Soluciones
- **Error de Protocolo / URL Remota (`remote: Repository not found`)**: Ocurrió por caracteres extra en la URL o una discrepancia de usuario.  
  *Solución*: Se ejecutó `git remote remove origin` para eliminar la configuración errónea y se reconfiguró con la URL exacta usando `git remote add origin`.
- **Error de Permisos y Archivo de Bloqueo (`Permission denied / index.lock`)**: Ocurrió al tener archivos o ramas retenidos por procesos en segundo plano.  
  *Solución*: Se finalizó la tarea retenida y se eliminó el archivo `.git/index.lock`, reanudando las operaciones normales desde la terminal.

## Reflexión Final
El uso de Git y GitHub me permitió comprender la importancia de contar con un historial organizado de versiones. Las ramas brindan la seguridad de experimentar sin alterar la rama estable (`main`), mientras que las Issues y Pull Requests estructuran el trabajo colaborativo.
