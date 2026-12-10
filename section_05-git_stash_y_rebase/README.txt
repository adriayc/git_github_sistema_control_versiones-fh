GIT STASH Y REBASE

* Inicializando
    - Tasks:
        + Git stash: Trabajos a medias
        + Git stash: list, pop y apply
            * Descargar y agregar el repositorio.
            * Crear un archivo `base-mar-rojo.md` en el directorio `guardias/`.
            * Mostrar el estado de los cambios
                ```sh
                $ git status 
                ```
            * Verificamos que el archivo `base-mar-rojo.md` esta en `untracked` (sin rastrear).
            * Guardar termporalmente los cambios
                ```sh
                # Guarda los arhivos nuevo (untracked file) con su mensaje [wip: working in progress]
                $ git stash -u -m "wip: base mar rojo"
                $ git stash push -u -m "wip: base mar rojo"
                ```
            * Actualizar el archivo `README.md`.
            * Agregar y guardar los cambios
                ```sh
                $ git commit -am "docs: actualizar contacto"
                ```
            * Listar todos los cambios termporalmente
                ```sh
                $ git stash list
                ```
            * Recuperar y eliminar el último cambio temporal
                ```sh
                $ git stash pop
                ```
            * Listar todos los cambios termporalmente
                ```sh
                $ git stash list
                ```
            * Guardar termporalmente los cambios
                ```sh
                # Archivos rastreados (sin mensaje)
                $ git stash

                # Archivos no trastreados (untracked file) [sin mensaje]
                $ git stash -u
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Verificamos que se agrego un mensaje por defecto a los cambio temporal guardado.
            * Recuperar y conservar el último cambio termporal
                ```sh
                $ git stash apply
                ```
            * Listar todos los cambios termporalmente
                ```sh
                $ git stash list
                ```
            * NOTA: Verificamos que el cambio temporal guardado no se elimino.
            * Agregar los cambios al steging area
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "feat: agregar base mar rojo"
                ```
            * Listar todos los cambios termporales
                ```sh
                $ git stash list
                ```
            * Eliminar el último cambio temporal
                ```sh
                $ git stash drop
                ```
        + Git stash: Conflictos y auto merge
            * Listar todos los cambios termporales
                ```sh
                $ git stash list
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Actualizamos la sección de "Estructura de la organización" del archivo `README.md`.
            * Guardar los cambios temporales
                ```sh
                $ git stash
                ```
            * Actualizamos la misma sección de "Estructura de la organización" del archivo `README.md`.
            * Agregar y confirmar los cambios
                ```sh
                $ git commit -am "docs: agregar nueva misiones"
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Recuperar y eliminar el cambios termporales
                ```sh
                $ git stash pop
                ```
            * WARNING: CONFLICT (content): Merge conflict in <FILE>
            * Resolver los conflictos manualmente!!!
            * Agregar y confirmar los cambios
                ```sh
                $ git commit -am "docs: actualizar readme con instrucciones" 
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Actualizar el texto "Estructura de la organización" del archivo `README.md`.
            * Guardar los cambios temporales
                ```sh
                $ git stash
                ```
            * Actualizamos el texto "El Consejo de Villanos" del archivo `README.md`.
            * NOTA: No se modificaron la misma línea de texto o código.
            * Agregar y confirmar los cambios
                ```sh
                $ git commit -am "docs: actualizar consejo de villanos" 
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Recuperar y eliminar el cambios termporales
                ```sh
                $ git stash pop
                ```
            * NOTA: Realiza un auto merge (sin conflictos)!!!
            * Agregar y confirmar los cambios
                ```sh
                $ git commit -am "docs: actualizar estructura de la organización" 
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
        + Git stash: Avanzado
            * Verifiques que `git stash` y `git status` esten limpios.
            * Actualizar los villanos del archivo `villanos.md`.
            * Guardar los cambios temporales
                ```sh
                $ git stash
                ```
            * Listar todos los cambios termporales
                ```sh
                $ git stash list
                ```
            * Actualizar nuevamente los villanos del archivo `villanos.md`.
            * Guardar los cambios temporales
                ```sh
                $ git stash
                ```
            * Actualizar nuevamente los villanos del archivo `villanos.md`.
            * Guardar los cambios temporales
                ```sh
                $ git stash
                ```
            * Actualizar nuevamente los villanos del archivo `villanos.md`.
            * Guardar los cambios temporales
                ```sh
                $ git stash
                ```
            * Listar todos los cambios termporales
                ```sh
                $ git stash list
                ```
            * NOTA: Vemos una lista de stash (del último al mas antiguo).
            * Mostrar la información detallade de un stash
                ```sh
                # En general
                $ git show stash@{2}

                # Más del stash
                $ git stash show stash@{2}
                ```
            * Recuperar y conservar un cambio temporal específico
                ```sh
                $ git stash apply stash@{2}
                ```
            * Guardar los cambios temporales
                ```sh
                $ git stash
                ```
            * Listar todos los cambios termporales
                ```sh
                $ git stash list
                ```
            * Eliminar un cambio temporal específico
                ```sh
                $ git stash drop stash@{2}
                ```
            * Recuperar y conservar un cambio temporal específico
                ```sh
                $ git stash apply stash@{2}
                ```
            * Guardar los cambios temporales
                ```sh
                $ git stash -m "wip: agregar bane"
                ```
            * Listar todos los cambios termporales
                ```sh
                $ git stash list
                ```
            * Mostrar la información detallade de un stash
                ```sh
                $ git show stash@{2}
                ```
            * Recuperar y eliminar el cambios termporales
                ```sh
                $ git stash pop
                ```
            * Borrar todos los guardados temporales
                ```sh
                $ git stash clear
                ```
            * Listar todos los cambios termporales
                ```sh
                $ git stash list
                ```
        + Git rebase: Introducción al comando
        + Git rebase: Actualizando ramas
            * Crear y cambiarse a la nueva rama
                ```sh
                $ git switch -c nuevos-planes
                ``` 
            * Crear un nuevo archivo `control-mental.md` en directorio `planes/`.
            * Agregar los cambios al staging area
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "feat: agregar plan de control mental"
                ```
            * Cambiar de rama
                ```sh
                $ git switch main
                ```
            * Crear un nuevo archivo `congelar-metropolis.md` en el directorio `planes/`.
            * Agregar los cambios al staging area
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "feat: agregar plan de congelar metrópolis"
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Cambiar de rama
                ```sh
                $ git switch nuevos-planes
                ```
            * Toma los commits de una rama y los vuelve a aplicar uno por uno encima de otra rama base
                ```sh
                # Aplica los commits de la rama actual encima de main
                $ git rebase main
                ```
            * Cambiar de rama
                ```sh
                $ git switch main
                ```
            * Fusionar o integrar los cambios de una rama en otra
                ```sh
                $ git merge nuevos planes
                ```
            * NOTA: El merge es de tipo `Fast-forward`.
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Eliminar una rama
                ```sh
                $ git branch -d nuevos-planes
                ```
        + Git rebase: Actualizando ramas
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Abrir el modo interactivo de los últimos 2 commists (para editar, reordenar, fusionar [squash] o eliminar)
                ```sh
                $ git rebase -i HEAD~2
                ```
            * NOTA: Funciona solo si no exite modificaron working directory y staging area!!!
            * Open window (nano)
                ```nano
                pick 6bfb41e # fix: title
                pick 173375e # docs: ejecutar rebase interativo

                # Commands:
                # p, pick <commit> = use commit
                # r, reword <commit> = use commit, but edit the commit message
                ...
                ```

                > Reemplazamos `pick` por `s` (squash) del último commit - realiza un commit, pero lo integra en el commit anterior.
                ```nano
                pick 6bfb41e # fix: title
                s 173375e # docs: ejecutar rebase interativo

                # Commands:
                # p, pick <commit> = use commit
                ...
                > CTRL + s (guardar) y CTRL + x (salir)
                
                > Open another window (nano) 
                ```nano
                # This is a combination of 2 commits.
                # This is the 1st commit message:

                fix: title

                # This is the commit message #2:

                docs: ejecutar rebase interativo
                ...
                ```
                > NOTA: No modificamos los mensajes de commit, mantenemos tal como esta.
                > CTRL + s (guardar) y CTRL + x (salir)
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * NOTA: Verficamos que el mensaje del 1st commit reemplazó a los commits.
        + Rebase interactivo - Reword
            * Abrir el modo interactivo de los últimos 4 commists (para editar, reordenar, fusionar [squash] o eliminar)
                ```sh
                $ git rebase -i HEAD~4
                ```
            * NOTA: Funciona solo si no exite modificaron working directory y staging area!!!
            * Open window (nano)
                ```nano
                pick 67a5c81 # Rebase interactivo - Squash
                pick 32a3bb9 # aac: commit#1
                pick 4b6dc40 # aac: commit#2
                pick f5dfd16 # aac: commit#3

                # Commands:
                # p, pick <commit> = use commit
                # r, reword <commit> = use commit, but edit the commit message
                ...
                ```
                
                > Reemplazamos `pick` por `r` (reword) del último y antepenúltimo commit - usa el commit, pero edita el mensaje del commit.
                ```nano
                pick 67a5c81 # Rebase interactivo - Squash
                r 32a3bb9 # aac: commit#1
                pick 4b6dc40 # aac: commit#2
                r f5dfd16 # aac: commit#3

                # Commands:
                ...
                ```
                > CTRL + s (guardar) y CTRL + x (salir)

                > Open another window (nano) 
                ```nano
                aac: commit#1 updated
                ...
                ```
                NOTA: Modificamos el mensaje del commit.
                > CTRL + s (guardar) y CTRL + x (salir)
                WARNING: Si sale del modo interactivo por error ejecuta `git rebase --continue` para continuar en ello.

                > Open another window (nano) 
                ```nano
                aac: commit#3 updated
                ...
                ```
                NOTA: Modificamos el mensaje del commit.
                > CTRL + s (guardar) y CTRL + x (salir)
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
        + Rebase interactivo - Edit
            * Actualizamos el contenido del archivo `control-mental.md` del directorio `planes/`.
            * Actualizamos el contenido del archivo `congelar-metropolis.md` del directorio `planes/`.
            * Agregar y guardar los cambios
                ```sh
                $ git commit -am "feat: actualizar planes de congelar y control"
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Abrir el modo interactivo de los últimos 4 commists (para editar, reordenar, fusionar [squash] o eliminar)
                ```sh
                $ git rebase -i HEAD~4
                ```
            * NOTA: Funciona solo si no exite modificaron working directory y staging area!!!
            * Open window (nano)
                ```nano
                pick 2a12720 # Git rebase: Actualizando ramas
                pick 0c32e71 # Rebase interactivo - Squash
                pick bd3561a # Rebase interactivo - Reword
                pick 3a38888 # feat: actualizar planes de congelar y control

                # Commands:
                # p, pick <commit> = use commit
                # r, reword <commit> = use commit, but edit the commit message
                ...
                
                > Reemplazamos `pick` por `e` (edit) del último commit - usa el commit, pero detiene para realizar modificaciones.
                ```nano
                pick 2a12720 # Git rebase: Actualizando ramas
                pick 0c32e71 # Rebase interactivo - Squash
                pick bd3561a # Rebase interactivo - Reword
                e 3a38888 # feat: actualizar planes de congelar y control

                # Commands:
                ...
                ```
                > CTRL + s (guardar) y CTRL + x (salir) | Se detien y sale del rebase interactivo!!!
            * Mostrar el estado de los cambios
                ```sh
                $ git status 
                ```
            * NOTA: Muestra `interactive rebase in progress; onto HASH_ID`
            * Deshacer el último commit (usa por defecto el modo --mixed)
                ```sh
                $ git reset HEAD^
                ```
            * Agregar los cambios de un archivo al stagin area
                ```sh
                $ git add planes/congelar-metropolis.md
                ```
            * Mostrar el estado de los cambios (modo corto)
                ```sh
                $ git status -s
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "feat: agregar pasos para congelar metrópolis"
                ```
            * Agregar y guardar los cambios
                ```sh
                $ git commit -am "feat: agregar pasos para el plan de control mental"
                ```
            * Continúa el proceso tras resolver un conflicto
                ```sh
                $ git rebase --continue
                ```
            * Mostrar el estado de los cambios
                ```sh
                $ git status
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * NOTA: Muestra los 2 commits separados del anterior unico commit.