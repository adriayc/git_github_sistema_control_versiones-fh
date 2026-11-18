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
        