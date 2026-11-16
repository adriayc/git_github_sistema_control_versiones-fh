RAMAS, UNIONES, CONFLICTOS Y TAGS

* Inicializando
    - Tasks:
        + Introducción ramas, uniones y conflictos
            * Definción de una rama, tipos de uniones y evitar conflictos.
        + Preparar respositorio - Legion del mal
            * Descargar y agregar el repositorio.
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
        + Merge: Fast-Forward
            * Crear un archivo `villanos.md` en el directorio `miembros/`.
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Listar todas las ramas
                ```sh
                $ git branch
                ```
            * Mostrar el estado actual de los cambios
                ```sh
                $ git status
                ```
            * Crear un nueva rama
                ```sh
                $ git branch rama-villanos
                ```
            * Listar todas las ramas
                ```sh
                $ git branch
                ```
            * Cambiar de rama
                ```sh
                $ git switch rama-villanos
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Agregar los cambios al staging area
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "feat: agregar villanos"
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Cambiar de ramas
                ```sh
                # Cambia a la rama `main`
                $ git switch main

                # Cambiar a la rama `rama-villanos`
                $ git switch rama-villanos
                ```
            * Actualizar los villanos en `villanos.md`.
            * Mostrar el estado actual de los cambios
                ```sh
                $ git status
                ```
            * Guardar los cambios
                ```sh
                $ git commit -am "feat: agregar Joker y Harle Quinn"
                ```
            * Mostrar el estado actual de los cambios (Forma corta)
                ```sh
                $ git status -sb
                ```
            * Cambiar de rama
                ```sh
                $ git switch main
                ```
            * Fusionar o integrar los cambios de una rama en otra
                ```sh
                $ git merge rama-villanos
                # Fast-forward: fusión de avance rápido o combinación de avance rápido.
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * NOTA: Una vez que se una una rama debe eliminarse.
            * Eliminar la rama
                ```sh
                $ git branch -d rama-villanos
                ```
        