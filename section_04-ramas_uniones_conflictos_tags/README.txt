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
        + Trabajar en ramas no es opcional
            * NOTA: No se recomienda nunca, nunca trabajar en la rama `main` pero si crear otras ramas a partir de la rama `main`.
            * Crear un archivo `robo-plan-01.md` en el directorio `planes/`.
            * Mostrar el estado actual de los cambios
                ```sh
                $ git status
                ```
            * Existe un archivo sin tracking (seguimiento) por lo tanto se puede crear y cambiar a una nueva rama.
            * Crear y cambiar a una nueva rama
                ```sh
                $ git switch -c rama-robo-plan
                ```
            * Agregar los cambios al stagin area
                ```sh
                $ git add .
                ```
            * Guardar o confirmar los cambios
                ```sh
                $ git commit -m "feat: agregar nuevo plan"
                ```
            * Descartaremos la funcionalid de la `rama-robo-plan` y continuamos con la rama `main`.
            * Cambiar de rama
                ```sh
                $ git switch main
                ```
            * Eliminar la rama
                ```sh
                $ git branch -d rama-robo-plan
                ```
            * NOTA: Error - the branch `rama-robo-plan` is not fully merged.
            * Eliminar la rama (Forzada)
                ```sh
                $ git branch -D rama-robo-plan
                ```
            * Listar todas las rama
                ```sh
                $ git branch
                ```
        + Merge: Union automática
            * Crear y cambiar a una nueva rama
                ```sh
                $ git switch -c rama-nuevos-villanos
                ```
            * Actualizos el contenido del archivo `villanos.md`.
            * Agregar y confirmar los cambios
                ```sh
                $ git commit -am "docs: actualizar docs" 
                ```
            * Actualizos el contenido del archivo `villanos.md`.
            * Agregar y confirmar los cambios
                ```sh
                $ git commit -am "feat: agregar Dark sied"
                ```
            * Mostrar la lista cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Cambiar de rama
                ```sh
                $ git switch main
                ```
            * NOTA: No se recomienda realizar modificaciones en la rama `main` (No recompendable!!!).
            * Actualir el archivo `robo-banco-metropolis.md`.
            * Agreger y confirmar los cambios
                ```sh
                $ git commit -am "feat: agregar dispositivo"
                ```
            * Mostrar la lista cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Se visualiza dos cambios en la rama `rama-nuevos-villanos` y un cambio en la rama `main` pero se modificó diferentes archivos.
            * Fusionar o integrar los cambios de una rama en otra
                ```sh
                $ git merge rama-nuevos-villanos
                ```
            * Se abré el `MERGE_MSG` (Open nano/vi editor) el cual permite modificar el mensaje y confirmar el commit.
            * Mostrar la lista cambios
                ```sh
                $ git log --oneline --graph
                ```
        + Merge: Uniones con conflictos
            * Crear y cambiar de rama
                ```sh
                $ git switch -c rama-conflicto
                ```
            * Actualizar el contenido del archivo `base-lunar.md`.
            * Agregar y guardar los cambios
                ```sh
                $ git commit -am "feat: agregar coordenadas y actualizar proyecto krypton v2.0"
                ```
            * Mostrar la lista de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Cambiar de rama
                ```sh
                $ git switch main
                ```
            * NOTA: No se recominda realizar cambios directamente en la rama `main`.
            * Actualizar el contenido del archivo `base-lunar.md`, modificamos la misma línea que la `rama-conflicto`.
            * Agregar y guardar los cambios
                ```sh
                $ git commit -am "chore: actualizar proyecto krypton a v3.0"
                ```
            * Fusionar o integrar los cambios de una rama en otra
                ```sh
                $ git merge rama-conflicto
                ```
            * Muestra: `CONFLICT (content): Merge conflict in FILE_NAME`.
            * Mostrar el estado de los cambios
                ```sh
                $ git status
                ```
            * Abrir el/los archivo(s) y resolver el/los conflicto(s) manualmente.
            * Agregar los cambos al staging area
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "fix: resolver conflicto - unir rama-conflicto con main"
                ```
            * Mostrar la lista de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Mostrar el estado de los cambios
                ```sh
                $ git 
            * Eliminar ramas
                ```sh
                $ git branch -d rama-conflicto rama-nuevos-villanos
                ```
        + Tags - Etiquestas
        + Git tag: Crear Etiquetas
            * Mostrar la lista de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Crear un tag sin semantic versioning (no recomenado)
                ```sh
                # Tag apunta al HEAD (último commit)
                $ git tag primer-tag
                ```
            * Mostrar la información detallada de un tag y commit asociado
                ```sh
                $ git show primer-tag
                ```
            * Eliminar un tag
                ```sh
                $ git tag -d primer-tag
                ```
            * Mostrar la lista de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Crear un tag anotado o semantic versioning (recomendado)
                ```sh
                $ git tag -a v1.0.0 -m "Versión 1.0.0 - Tamal"
                ```
            * Mostrar la lista de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Copiar un HASH de un commit.
            * Crear un tag con semantic versioning
                ```sh
                $ git tag -a v0.1.0 ffb48f0 -m "Versión 0.1.0 - Pre-Tamal"
                ```
            * Mostrar la lista de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Mostrar información detallada de un tag
                ```sh
                $ git show v0.1.0
                ```