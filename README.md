# GIT + GITHUB: TODO UN SISTEMA DE CONTROL DE VERSIONES DE CERO

> **Instructor:** Fernando Herrera

## Instalaciones

1. [Visual Studio Code](https://code.visualstudio.com/)
2. [Git](https://git-scm.com/)
3. [Warp](https://www.warp.dev/) (Opcional)

### Extensiones de VSCode

- Tokyo Night
- Material icon theme
- Flow Icons (Opcional)

## Sistema de Control de Versiones

Un Sistema de Control de Versiones (SCV o VCS) es un sofware que resgistra y administra los cambios realizados en los archivos de un proyecto a lo largo del tiempo. Permite guardar "instancias" de cada versión, consultar quién cambió qué y cuándo, y recuperar un estado anterior si algo sale mal.

### ¿Para qué sirve?

- **Mantiene un historial**: guarda cada modificación con autor, fecha y un mensaje que explica el cambio.
- **Permite volver atrás**: puedes restaurar un archivo o el proyecto completo a una versión anterior.
- **Facilitar el trabajo en equipo**: varias personas pueden editar el mismo proyecto y combinar sus cambios, detectando conflictos cuando existen.
- **Permite trabajar en paralelo**: mediante ramas, un equipo puede desarrollar una función nueva o corregir un error sin alterar la versión principal.
- **Reduce pérdidas de trabajo**: evita depender de copias como `proyecto_final_v2_definitivo.zip`, ya que todas las versiones están organizadas en un repositorio.

## .gitgnore

`.gitignore` es una archivo de texto que le indica al Git qué archivos o carpetas no deben rastrearse en un repositorio. Sirve para excluir archivos temporales, generados, personales o con datos sensibles, evitando que se incluyan en los commits.

## .gitkeep

`.gitkeep` es un archivo vacío de marcador que se coloca dentro de una carpeta para que Git pueda conservar esa carpeta en el respositorio.Git no rastrea directorios vacios: rastrea archivos, por lo que una carpeta sin contenido no se incluirá en un commit ni aparecerá al cloar el proyecto.

## Branch

Una Branch (rama) en Git es una línea independiente de desarrollo: te permite trabajar en una función, corrección o experimento sin modificar directamente la rama principal, normalmente `main`.

### Fast-Forward

Fast-forward en Git es una forma de fusionar ramas en la que Git simplemente mueve el puntero de la rama destino hacia el último commit de la rama que estás integrando. No crea un commit de fusión porque no hay divergencia entre las ramas.

### Unión automática

La unión automática en Git (merge automático) ocurre cuando Git puede combinar los cambios de dos ramas sin que una persona tenga que resolver conflictos. Git compara las líneas modificadas de cada rama y las integra si no se superponen.

### Merge con conflictos

Un merge con conflictos ocurre cuando Git intenta unir dos ramas, pero encuentra cambios incompatibles que no puede decidir automáticamente. Normalmente sucede cuando dos personas modifican las mimas líneas del mismo archivo, o cuando una modifica un archivo y otra la elimina.

Formas de evitar conflictos:

- **Git rebase**

`Git rebase` sirve para reaplicar los commits de tu rama actual sobre otra base, nomarmalmente la versión más reciente de `main`. A diferencia de `git merge` no crea necesariamente un commit de fusión: reorganiza tu historial para que parezca que trabajaste desde la base actualizada.

## Tags (Etiquetas)

Los tags en Git son etiquestas que marcan un punto específico del historial, normalmente para identificar una versión o release, como `v2.1.0`. A diferencia de una rama, un tag normalmente no se mueve: sique apuntando al mismo commit.

En `v2.1.0`, los números suelen seguir **_versionado semántico_** _(Sematic Versioning)_ (vMAJOR.MINOR.PATCH):

- **v** - Prefijo opcional de "versión"
- **2** - MAJOR: cambios que rompen compatibilidad (cambios grandes o incompatibles)
- **1** - MINOR: nuevas funciones compantibles (funciones nuevas)
- **0** - PATCH: correcciones de errores (bug fixes o correcciones pequeñas)

## Git stash

`git stash` sirve para guardar temporalmente cambios que aún no quieres confirmar y limpiar tu directorio de trabajo. Es útil cuando estás a mitad de una tarea y necesitas cambiar de rama, corregir un bug urgente o actualizar tu código sin hace un commit incompleto.

## Git rebase

`git rebase` sirve para mover o reaplicar los commits de tu rama actual sobre otra base, normalmente la versión más reciente de `main`. Su objetivo principal es mantener un historial lineal y limpio antes de fusionar o abrir un pull request.

**_NOTAS:_**

- Nunca hagas rebase de commits que ya compartiste con otros.
- El rebase es para tu rama local, antes del push.
- El merge es para lo que ya es público.

## Git rebase interactivo

El rebase interactivo `git rebase -i` permite revisar y modificar una serie de commits antes de aplicarlos: puedes cambiar mensajes, reordenarlos, unirlos, editar su contenido o eliminarlos. Es útil para limpiar una rama antes de hacer `push` o abrir un pull request.

**Acciones disponibles:**

- **pick** - Conservar el commit tal como está.
- **reword** - Conserva los cambios, pero permite cambiar el mensaje.
- **edit** - Pausa el rebase para modificar los archivos o dividir el commit.
- **squash** - Une el commit con el anterior y permite editar el mensaje final.
- **fixup** - Une el commit con el anterior y descarta su mensaje.
- **drop** - Elimina el commit.
- **exec** - Ejecuta un comando de terminal en ese punto.

## Git Commands

### Version

- Mostrar la versión

```sh
$ git --version
$ git -v
```

### Help

- Mostrar la documentación o ayuda de todo los comandos

```sh
$ git help
```

- Mostrar la documentación o ayuda de un comando

```sh
$ git --help <COMMAND>
$ git --help commit
## Tecla q: para salir
```

### Config

- Configuraciones iniciales

```sh
$ git config --global user.name "<YOUR_NAME>"
$ git config --global user.email "<YOUR_EMAIL>"
```

- Mostrar o cambiar el editor de texto

```sh
# Mostrar el text editor
$ git config --global core.editor

# Cambiar el text editor
$ git config --global core.editor "<TEXT_EDITOR>"
$ git config --global core.editor "nano" # Recomendado!!!
$ git config --global core.editor "vi"
$ git config --global core.editor "code --wait" # VSCode

# Ingresar al text editor (NANO) de las configuraciones
$ git config --global -e
## NANO:
### * CTRL + S - guardar cabios
### * CTRL + X - salir
## VI:
### * i - insertar texto antes del cursor
### * a - insertar texto después del cursor
### * h, j, k, l: izquierda, abajo, arriba, derecha
### * x - borrar el carácter bajo el cursor
### * dd - borrar la línea completa
### * ESC + :wq! - guardar y salir (forzado)
```

- Establecer una nueva rama predeterminada global

```sh
$ git config --global init.defaultBranch main
```

- Covierte automáticamente los saltos de línea (Warning especialmente de Windows).

```sh
$ git config core.autocrlf true
```

- Configurar para que `git pull` solo actualize la rama mediante fast-forward

```sh
$ git config --global pull.ff only
```

- Configurar para que `git pull` use rebase por defecto

```sh
$ git config --global pull.rebase true
```

### init

- Inicializar el repositorio

```sh
$ git init
```

### Branch

- Renombrar una rama

```sh
# Si te encuentras actualmente en la rama actual
$ git branch -M <BRANCH_NAME>
$ git branch -M main
```

### Status

- Muestra el estado actual del repositorio

```sh
$ git status
```

- Muestra el estado actual del respositorio (en formato corto)

```sh
$ git status -s
```

### ADD

- Agregar cambios al área de staging

```sh
# Agregar un archivo
$ git add <FILE>

# Agregar todos los archivos
$ git add .
```

### Reset

- Eliminar los cambios del área de staging

```sh
$ git reset <FILE>
```

- Eliminar todos los cambios del área de staging

```sh
$ git reset
```

- Deshacer el último commit (usa por defecto el modo --mixed)

```sh
$ git reset HEAD^
```

### Restore

- Eliminar los cambios del área de staging

```sh
$ git restore --staged <FILE>
```

### Commit

**feat:** Añade una nueva caracteristica o funcionalidad al proyecto.

**fix:** Corrige un error o bug en el código.

**docs:** Cambios exclusivos en la documentación (README, comentarios, etc).

**style:** Cambios que no afectan al significado del código (espacios en blanco, formato, punto y coma).

**refactor:** Refactorización del código que no corrige un bug ni añade una nueva caracteristica.

**perf:** Cambios orientados a mejorar el rendimiento.

**test:** Añadir tests nuevos o corregir los ya existentes.

**build:** Cambios en el sistema de compilación o dependencias externas.

**ci:** Cambios en los archivos de configuración y scripts de integración continua (CI/CD).

**chore:** Tareas de mantenimiento general que no modifican el código de producción ni los tests.

**revert:** Revierte un commit anterior.

Ejemplo:

```sh
# El mensaje del commit debe ser una `acción en el presente`
$ feat: agregar validación de correo en el formulario
```

- Registar los cambios en el repositorio

```sh
$ git commit -m "<MESSAGE>"
$ git commit -m "Initial commit"
```

- Renemobrar el nombre del commit

```sh
$ git commit --amend -m "NEW_MESSAGE"
```

- Agregar y guardar los cambios

```sh
$ git commit -am "MESSAGE"
```

### Restore

- Descartar todos los cambios locales no confirmados

```sh
$ git restore .
```

- Descartar los cambios de un archivo no confirmado

```sh
$ git restore <FILE>
$ git restore index.html
```

### Checkout

- Descartar todos los cambios no confirmados (No recomenado su uso!!!)

```sh
$ git checkout -- .
```

### Log

- Ver historial de cambios

```sh
$ git log
## :q - para salir

# Formato largo
$ git log -p

# Formato corto
$ git log --oneline

# Historial de confirmaciones (commits) con estadisticas de los archivos modificados
$ git log --stat

# De los últimos dos cambios
$ git log -2

# De hace 2 semanas
$ git log --since="2 weeks ago"

# De un usuario particular
$ git log --author='Adriano'

# A partir de un termino de busqueda
$ git log --grep="chore"

# De un archivo en específico
$ git log <PATH_FILE>
```

### Alias

- Crear un alias

```sh
# Alias para mostrar los estados de cambios en formato corto `git status -s`
$ git config --global.<ALIAS> "<COMMAND>"
$ git config --global.s "status -s"
```

- Usar el alias para mostar los estados de cambios en formato corto

```sh
$ git s
```

### Diff

- Mostrar las diferencias o cambios entre distintos estados

```sh
# Compara lo que tienes en el directorio de trabajo con el área de staging
$ git diff

# Compara los cambios que ya están en el área de preparación
$ git diff --staged
```

### Reset

- Deshacer commit(s) conservando cambios con state

```sh
# Deshacer los commits posteriores a HASH
$ git reset --soft HASH_ID

# Deshacer el último commit
$ git reset --soft HEAD^
$ git reset --soft HEAD~1
```

- Deshacer commit(s) conservando cambios sin stage

```sh
# Deshacer los commits posteriores a HASH
$ git reset --mixed HASH_ID

# Deshacer el último commit
$ git reset --mixed HEAD^
$ git reset --mixed HEAD~1
```

- Deshacer commit(s) descartando cambios (destructivo)

```sh
# Deshacer los commits posteriores a HASH
$ git reset --hard HASH_ID

# Deshacer un commit antes a HASH
$ git reset --hard HASH_ID^

# Deshacer el último commit
$ git reset --hard HEAD^
$ git reset --hard HEAD~1

# Deshacer los últimos cambios (sin confirmar)
$ git reset --hard
```

### Reflog

- Muestra el historila local de movimiento de HEAD y las ramas (commmit, cambios de rama, reset, merge, rebase y checkout)

```sh
$ git reflow
```

### Mv

- Mover o renombrar un archivo o carpeta ya rastreada

```sh
$ git mv CURRENT_FILE_PATH NEW_FILE_PATH
```

### Rm

- Eliminar archivos del área de staging y directorio de trabajo

```sh
$ git rm <FILE_PATH>
```

### Branch

- Listar todas las ramas

```sh
$ git branch
```

- Crear una nueva rama

```sh
$ git branch <BRANCH-NAME>
```

- Crear y cambiar de rama

```sh
$ git switch -c <BRANCH-NAME>
```

- Cambiar de rama

```sh
$ git switch <BRANCH-NAME>
```

- Fusionar o integrar los cambios de una raama a otra

```sh
$ git merge <BRANCH-NAME>
```

- Cancerlar la fusión (meger) en curso

```sh
$ git merge --abort
```

- Eliminar la rama

```sh
# Solo si ya fue fusionada
$ git branch -d <BRANCH-NAME>

# Si tiene cambios sin fusionar y los quieres descartar
$ git branch -D <BRANCH-NAME>
```

### Tag

- Crear un tag (Etiqueta)

```sh
# Tag que apunta al HEAD o último commit (sin semantic versioning)
$ git tag <TAG-NAME>

# Tag que apunta al HEAD o último commit (con semantic versioning)
$ git tag -a <TAG_VERSION> -m "<TAG MESSAGE>"
$ git tag -a v1.0.0 -m "Versión 1.0.0"

# Tag que a un past commit
$ git tag -a <TAG_VERSION> <COMMIT-HASH> -m "<TAG MESSAGE>"
$ git tag -a v1.0.0 ffb48f0 -m "Versión 1.0.0"
```

- Listar todos los tags

```sh
$ git tag
```

- Mostrar información detalla de un tag

```sh
$ git show <TAG_VERSION>
$ git show v1.0.0
```

- Eliminar un tag (localmente)

```sh
$ git tag -d <TAG_VERSION>
$ git tag -d v1.0.0
```

### Stash

- Guardar temporalmente los cambios

```sh
# Solo archivos rastreados
$ git stash

# También agrega los archivos no rastreados (untracked file)
$ git stash -u

# Añadiendo un mensaje descriptivo
$ git stash -u -m "<MESSAGE>"
$ git stash push -u -m "<MESSAGE>"
```

- Listar todos los cambios termporales guardados

```sh
$ git stash list
```

- Recuperar y eliminar un cambio temporal

```sh
# El último
$ git stash pop

# Uno específico
$ git stash pop <SHASH_INDEX>
$ git stash pop stash@{1}
```

- Recuperar y conservar un cambio temporal

```sh
# El último
$ git stash apply

# Uno específico
$ git stash apply <SHASH_INDEX>
$ git stash apply stash@{1}
```

- Eliminar un cambios temporales

```sh
# El último
$ git stash drop

# Uno específico
$ git stash drop <SHASH_INDEX>
$ git stash drop stash@{1}
```

- Borrar todos los cambios temporales

```sh
$ git stash clear
```

- Mostrar información detallade de un stash

```sh
# Más general
$ git show stash@{2}

# Más del stash
$ git stash show stash@{2}
```

### Rebase

- Tomar los commits de una rama y los vuelve a aplicar uno por uno encima de otra rama

```sh
$ git rebase <BRANCH-NAME>
```

- Abrir el modo interaactivo

```sh
$ git rebase -i HEAD~3

# Aciones principales
## pick   - conserva el commit tal como está
## reword - Conserva los cambios, pero permite editar el mensaje
## edit   - Pausa el rebase para modificar archivos o dividir el commit
## squash - Une el commit con el anterior y permite escribir un mensaje nuevo
## fixup  - Use los commit con el anterior y descarta su mensaje
## drop   - elimina el commit
```

- Continúa el proceso tras resolver un conflicto

```sh
$ git rebase --continue
```

- Cancelar el rebase y devuelve la rama a su estado anterior

```sh
$ git rebase --abort
```

## GitHub

GitHub es una plataforma en la nube para almacenar, compartir y colaborar en proyectos de sofware. Está construida sobre Git y permite gestionar el ciclo completo de desarrollo: planificar tareas, escribir código, revisar cambios, probar, desplegar y mantener aplicaciones.

Otras alternativas a GitHub:

- GitLab
- Gitbucket

### Qué permite hacer

- Guardar repositorios remotos de código, de modo que puedes acceder a ellos desde cualquier requipo y recuperar versiones anteriores.
- Colaborar con otras personas mediante ramas, pull, requests, revisiones de código y comentarios.
- Registrar incidentes (issues), asignar tareas y organizar el trabajo en proyectos o tableros.
- Automatizar pruebas, complilaciones y despliegues con GitHub Actions.
- Publicar versiones, documentación y releases de un proyecto.

### Release tags

Un release tag es un tag de Git usado para marcar una versión publicable de tu proyecto, por ejemplo `v1.0.0`. En GitHub, ese tag puede convertirse en un `Release`: una página pública con notas de versión, fecha y, si corresponde, archivos descargables.

### LICENSE

En el contexto de Git y plataformas como GitHub o GitLab, el archivo `LICENSE` (o LICENSE.md/ LICENSE.txt) es un documento de texto plano ubicado en la raíz del repositorio que define los términos legales bajo los cuales otras personas pueden usar, modificar y distribuir tu código.

Si un repositorio público no tiene un archivo LICENSE, aplican las leyes de derecho de autor por defecto ("todos los derechos reservados"): otros pueden ver él código, pero legalmente no tiene permiso para copiarlo ni usarlo.

#### Licencias más comunes

| **Licencia**        | **Tipo**        | **¿Qué permite?**                                                     | **Condición principal**                                                                               |
| :------------------ | :-------------- | :-------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------- |
| **_MIT_**           | Permisiva       | Uso comercial, modificacion, distribución y uso privado.              | Conserva el aviso de copyright y la licencia original.                                                |
| **_Apache 2.0_**    | Permisiva       | Igual que MIT, pero incluye concesión expresa de derechos de patentes | Conserva el aviso de copyright e indicar cambios realiazados.                                         |
| **_GPL v3_**        | Copyleft        | uso comercial, modificación y distribución.                           | Cualquier proyecto derivado que se distribuya debe usar la misma licencia y liberar su código fuente. |
| **_Unlicense CCO_** | Dominio público | Cualquier uso sin restricciones.                                      | Ninguna (renuncia a los derechos de autor).                                                           |

### Badges o Etiquetas de Shields.io

Las badges o etiquestas de Shields.io son pequeñas imágenes que meustras en el `README.md` de GitHub para comunicar información rápida: versión, licencia, estado de pruebas, lenguaje, frameworks o enlaces. Shields.io genera esas imágenes, normalmente en SVG, para incluirlas en archivos Markdown.

### Markdown

Markdown es un lenguaje de marcado ligero para dar formato a texto usando símbolos sencillos, como #, \*, - y backticks. Se usa mucho en GitHub para archivos README.md, documentación, issues, pull requests y notas.

#### Títulos

```markdown
# Título 1

## Título 2

### Título 3

#### Título 4

##### Título 5

###### Título 6
```

#### Énfasis en el texto

```markdown
**negrita**
Texto en negrita.

_cursiva_
Texto en cursiva.

~~tachado~~
Texto tachado.

`código`
Código en línea dentro de una frase.
```

#### Listas

```markdown
- item
- item
- item

Listar con viñetas (puede usar `-` o `*`).

1. item
2. item
3. item

Listas numeradas

- [] tarea
- [x] hecha

Casillas de tareas.
```

#### Enlaces e Imágenes

[texto](https://url)
Un enlace con el texto que quieras.

![alt](imange.png)
Insertar una imagen.

#### Citas, Líneas y Emojis

```markdown
> texto citado
> Cita en bloque, con barra lateral.

---

Linea horizontal separadora.

:rocket @usario #12
Emoji por código, mención a persona y enlace a un issue/PR.
```

#### Bloques de código

```js
const suma = (a, b) => a + b;
console.log(suma(2, 3));
```

#### Tablas

| Comando | Qué hace |
| ------- | -------- |
| add     | agregar  |
| commit  | guardar  |

#### Avisos

> [!NOTE]
> Información útil para el lector.

> [!WARNING]
> Algo que requiere atención.

También existen [!TIP], [!IMPORTANT] y [!CAUTION].

### GitHub Flow

El flujo de trabajo de GitHub (GitHub Flow) es un método ligero basado en ramas para colaborar en código, revisar cambios y desplegar con frecuencia manteniendo la rama pricipal `main` siempre estable.

#### Pasos del GitHub flow

1. **Crear una rama** desde `main` para una funcionalidad o correción.
2. **Haz cambios** en esa rama.
3. **Haz commmits** y súbelos a GitHub.
4. **Abre un pull request (PR)** para proponer que tus cambios se integren en `main`.
5. **Recibe revisión y comentarios;** realiza ajustes si son necesarios.
6. **Fusiona el PR** cuando esté aprobado.
7. **Elimina la rama** para mantener el repositorio limpio.

### GitHub Fork

Un Fork en GitHub es una copia de un repositorio de otra persona que queda en tu propia cuenta de GitHub. Sirve para experimentar, personalizar el proyecto o proponer cambios al repositorio original mediante un pull request, sin modificar directamente el proyecto ajeno.

### Pull Request

Un pull request (PR) es una propuesta para fusionar los cambios de una rama en otra, normalmente de una rama como `feature/login` hacia `main`. Permite que otras personas revisen, comenten y aprueben los cambios antes de integrarlos al proyecto.

### GitHub Issues

Los issues en GitHub son elementos para registrar, discutir y seguir tareas dentro de un repositorio: errores, ideas, mejoras, preguntas o trabajo pendiente. Funcionan como un sistema de seguimiento integrado en GitHub.

#### Palabras clave para cerrar issues

Incluye cualquier de estas palabras seguida del número del issue (por ejemplo, #42) en el mensaje de tu commit o descripción del pull request:

- close, closes, closed
- fix, fixes, fixed
- resolve, revolves, resolved

### GitHub Labels

Los labels en GitHub son etiquetas de colores que clasifican issues, pull request y discussions. Sirven para indicar rápidamente el tipo de trabajo, prioridad, estado o área afectada.

### GitHub Milestones

Los Milestones en GitHub son hitos que agrupan issues y pull request bajo un objetivo común, como lanzar la version `v1.0.0` o terminar el MVP. Permite ver el progreso, los elementos pendientes y una fecha límite opcional.

### GitHub Collaborators

Los colaboradores en GitHub son personas invitadas a trabajar directamente en un repositorio privado o personal. Recibe permisos de acceso, normalmente de escritura, para crear ramas, hacer commits, hacer push y participar en pull requests.

### GitHub Wikis

Las Wikis en GitHub son una sección de cada repositorio para crear y organizar documentación extensa: guías de uso, instalación, arquitectura, decisiones técnicas, tutoriales o preguntas frecuentes. Se editan con Markdown y pueden ser colaborativas.

### GitHub Projects

Los Projects en GitHub es la herramienta para planificar y hacer seguimiento del trabajo. Organiza issues, pull request y notas en tablas, tableros Kanban y roadmaps, conectándose automáticamente con la información de tus repositorios.

### GitHub Pages

Los GitHub Pages es un servicio gratuito de GitHub que publica un sitio web estático directamente desde un repositorio. Toma archivos HTML, CSS, JavaScript, opcionalmente los procesa con una compilación, y los publica como página web.

### Workflow

Un workflow en GitHub es un proceso automatizado, definido en un archivo YAML dentro de tu repositorio, que ejecuta uno o más trabajos (jobs) cuando ocurre un evento. Forma parte de GitHub Actions.

### Organization

Una organización en GitHub es una cuenta copartida donde un equipo, una empresa o un proyecto de código abierto colabora en muchos repositorios a la vez, con herramientas de seguridad y administración de acceso. Funciona como un contenedor para el trabajo compartido y le da un nombre y una marca propios.

#### Qué permite hacer

- **Repositorios compartios:** la organización es la propietaria, no una persona.
- **Miembros y roles:** puedes invitar a personas y asignarles distintos niveles de acceso.
- **Equipos:** agrupaciones de usuarios con acceso a ciertos repositorios; cada equipo puede tener acceso de lectura, escritura o administración.
- **Acceso granular:** administras por separado el accesso a repositorios, proyectos y aplicaciones.
- **Equipos anidados:** puedes reflehar la estructura del grupo, con permisos en cascada y menciones.

### GitHub Teams

Los teams de una organización de GitHub son grupos de miembros que reflejan la estructura de tu empresa o grupo, con mencioens y permisos de acceso en cascada. Los usas para da a verias personas el mismo acceso a repositorios en un solo paso, en lugar de configurarlo persona por persona.

### GitHub Gist

Un gist es una forma sencilla de compartir fragmentos de código con otras personas. Con una gist puedes compartir un solo archivo, partesd e un archivo o aplicaciones completas. Cada gistes, en realidad, un repositorio Git pequeño, así que también tiene historial de cambios.

## Commands (relacionado a GitHub)

### Remote

- Vincular tu repositorio local con un remoto (asigna el alias `origin` para no tener que escribir la URL completa)

```sh
$ git remote add origin git@github.com:<OWNER>/<REPOSITORY_NAME>.git
```

- Agregar el repositorio original (del que hiciste un fork) como un remoto llamdo upstream (descarga y sincroniza cambios recientes en el local)

```sh
$ git remote add upstream <REPOSITORY-URL>
```

- Mostrar los respositorios remotos configurados

```sh
$ git remote -v
```

### Push

- Subir por primera vez tu rama local `main` al remoto `origin`

```sh
$ git push <BRANCH-NAME>
$ git push -u oring main    # Solo por única y primera vez `-u origen`, luego lo obvimos
```

- Forzar la actualización del remoto (solo si nadie más ha subido cambios a esa rama desde el último fetch o pull)

```sh
$ git push --force-with-lease
```

- Subir tu rama local al remoto y las deja vinculadas (en el futuro puede usar `git push` y `git pull`)

```sh
$ git push --set-upstream origin <BRANCH-NAME>
```

- Subir tags

```sh
# Todos los tags
$ git push --tags

# Un tag en particular
$ git push origin v0.0.1
```

### Pull

- Descargar los cambios recientes desde el remoto (integra inmediatamente en tu rama actual)

```sh
$ git pull origin <BRANCH-NAME>     # Es opcional `origin <BRANCH-NAME>`
$ git pull
```

- Descargar los cambios más recietnes del repositorio original (upstream) y los fusiona directamente en tu local

```sh
$ git pull upstream main
```

### Clone

- Clonar un repositorio remoto en local

```sh
$ git clone <REPOSITORY-URL>

# En una carpeta específica
$ git clone <REPOSITORY-URL> <FOLDER-NAME>
```

### Fetch

- Descarga los cambios nuevos del remoto al local (sin tocar tu rama ni tus archivos)

```sh
$ git fetch
```

## GitHub CLI

GitHub CLI es la herramienta oficial de línea de comandos de GitHub, conocido como `gh`. Permite usar funciones de GitHub - repositorios, issues, pull requests, Actions y realeases - directamente desde la temrinal, sin abrir el navegador.

## Commnads (GitHub CLI)

### Versión

- Muestra la version de GitHub CLI

```sh
$ gh --version
```

## Auth

- Autenticar con GitHub CLI

```sh
$ gh auth login
```
