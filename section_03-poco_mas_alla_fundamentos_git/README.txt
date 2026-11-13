UN POCO MÁS ALLÁ DE LOS FUNDAMENTOS DE GIT

* Inicializando
    - Tasks:
        + Git diff - cambios en archivos
            * Crear el archivo `README.md` y agregar contenido.
            * Crear un nuevo repositorio
                ```sh
                $ git init
                ```
            * Muestra el estao actual del áre staging en formato corto
                ```sh
                $ git status -s
                ```
            * Agregar todos los cambios al staging
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "First commit"
                ```
            * Mostra el historial de los cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Agrear y texto del archivo `README.md`.
            * Mostrar los cambios realizados entre working tree y staging area
                ```sh
                $ git diff
                ```
            * Agregar todos los cambios al staging
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "docs: añadir miembros al README"
                ```
            * Actualizar el contenido del archivo `README.md`.
            * Mostrar los cambios realizados entre working tree y staging area
                ```sh
                $ git diff
                ```
            * Agregar todos los cambios al staging
                ```sh
                $ git add .
                ```
            * Mostrar los cambios realizados entre working tree y staging area
                ```sh
                # No muestra los cambios porque ya esta en el área staging
                $ git diff

                # Mostrar los cambios del área del staging
                $ git diff --staged
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "docs: agregar a Joker al README"
                ```

            