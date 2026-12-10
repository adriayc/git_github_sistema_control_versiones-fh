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
        + Git amend - actualizar mensaje de commit
            * Agregar un nuevo miembro en archivo `README.md`.
            * Agregar (modifica o elimina) los archivos que se han estado rastreando y luego guarda los cambios
                ```sh
                $ git commit -am "docs: agregar a tanos"
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Modificar el último commit local (permite añadir cambios omitidos o corregir el mensaje)
            ```sh
            $ git commit --amend -m "docs: agregar a Thanos"
            ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Agregar otro nuevo miembro en archivo `README.md`.
            * Deshacer el último commit, pero mantiene todos los cambios en área de staging
                ```sh
                $ git reset --soft HEAD^
                $ git reset --soft HEAD~
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Agregar (modifica o elimina) los archivos que se han estado rastreando y luego guarda los cambios
                ```sh
                $ git commit -am "docs: agregar a Thanos y Magneto"
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
        + Preparar respositorio para viajes en el tiempo.
            * Descargar y agregar el repositorio.
            * Agregar un archivo al área de staging
                ```sh
                $ git add README.md
                ```
            * Muestra el estado actual del repositorio
                ```sh
                $ git status
                ```
            * Guardar o confirmar los cambios
                ```sh
                $ git commit -m "docs: agregar y actualizar la instrucciones actualizadas con la nueva organización"
                ```
            * Agregar un archivo al área de staging
                ```sh
                $ git add misiones.yaml
                ```
            * Guardar o confirmar los cambios
                ```sh
                $ git commit -m "docs: agregar misiones.yaml"
                ```
            * Agregar todos los archivos de un directorio
                ```sh
                $ git add guardias/
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "feat: agregar guaridas"
                ```
            * Agrear y guardar los cambios de `inteligencia/`, `miembros/` y `planes/`.
            * Crear un nuevo achivo en la raiz del repositorio `.gitignore`.
            * Agregar todo los archivos restantes al área de staging
                ```sh
                $ git add .
                ```
            * Guardar cambios
                ```sh
                $ git commit -m "feat: agregar git ignore"
                ```
            * Renombrar el mensaje del commit
                ```sh
                $ git commit --amend -m "feat: agregar gitignore"
                ```
            * Agrear un nuevo miembro en el `README.md`.
            * Agregar y guardar los cambios
                ```sh
                $ git commit -am "docs: agregar a Green Goblin"
                ```
        + Git reset y viajes en el tiempo.
            * Agregar un nuevo plan en el directorio `planes/`.
            * Agregar los cambios al área de staging
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "feat: agregar super-suero.md"
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Deshacer los commits convervando cambios en stage
                ```sh
                # Deshacer los commits posteriores a HASH
                $ git reset --soft 3ee4dc4

                # Deshacer el último commit
                $ git reset --soft HEAD^
                $ git reset --soft HEAD~
                $ git reset --soft HEAD~1
                ```
            * Mostrar el estado actual
                ```sh
                $ git status
                ```
            * Agregar los cambios al área de staging
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "feat: agregar plan super-suero.md + descripción"
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Deshacer los commits convervando cambios sin stage
                ```sh
                # Deshacer los commits posteriores a HASH
                $ git reset --mixed 3ee4dc4

                # Deshacer el último commit
                $ git reset --mixed HEAD^
                $ git reset --mixed HEAD~1
                ```
            * Mostrar el estado actual
                ```sh
                $ git status
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Deshacer los commits descartando cambios (destructivo)
                ```sh
                # Deshacer los cambios posteriores a HASH
                $ git reset --hard a2165ff

                # Deshacer un commit antes del HASH
                $ git reset --hard 3ee4dc4^

                # Deshacer el último commit
                $ git reset --hard HEAD^
                $ git reset --hard HEAD~1
                ```
        + Git reflog - historial de cambios
            * Mostrar el historial local de movimiento del HEAD (cambios de rama, commits, resets o rebases)
                ```sh
                $ git refleg
                ```
            * Copiar un HASH_ID que muestra `git reflog`. 
            * Deshacer los commits descatando cambio (destructivo)
                ```sh
                $ git reset --hard 45ead59
                ```
            * Agregar los cambios al área de staging
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "feat: agregar plan super-suero.md + descripción"
        + Git rm y mv - cambiar y eliminar archivos
            * Crear un nuevo archivo `salvar-mundo.md` en directorio `planes/`.
            * Agregar los cambio al staging
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "feat: agregar salvar-mundo.md"
                ```
            * Agregar mas planes para destruir el mundo en el archivo `salvar-mundo.md`.
            * Agregar y guardar los cambios
                ```sh
                $ git commit -am "feat: agregar nuevo pasos"
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Renombrar manualmente el nombre del archivo `salvar-mundo.md` por `destruir-mundo.md`.
            * Deshacer los últimos cambios (destructivo)
                ```sh
                $ git reset --hard
                ```
            * Borra manulamente el archivo `destruir-mundo.md`.
            * Mover o renombrar un archivo o carpeta ya rastreada
                ```sh
                $ git mv planes/salvar-mundo.md planes/destruir-mundo.md
                ```
            * Mostrar el estado actual
                ```sh
                $ git status
                ```
            * Agregar los cambio al staging
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -am "fix: cambiar nombre de salvar-mundo.md a destruir-mundo.md"
                ```
        + Cambiar el nombre y eliminar archivos fuera de git.
            * Renombrar manualmente el archivo `robo-banco-mundial.md` por `robo-banco-metropolis.md`.
            * Mostrar el estado actual
                ```sh
                $ git status
                ```
            * Agregar los cambios al staging
                ```sh
                $ git add .
                ```
            * Mostrar el estado actual
                ```sh
                $ git status
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "fix: renombrar robo-banco-mundial a robo-banco-metropolis"
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph

                # De un archivo en espacifico
                $ git log planes/robo-banco-metropolis.md
                ```
            * Actualizamos el contenido del archivo `robo-banco-metropolis.md`.
            * Agrear y guardar cambios
                ```sh
                $ git commit -am "chore: agregar conlusión"
                ```
            * Mostrar el historial de cambios de una archivo
                ```sh
                $ git log planes/robo-banco-metropolis.md
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Copiar el HASH para realizar viajes por el tiempo.
            * Deshacer los commits descartando cambios (destructivo)
                ```sh
                $ git reset --hard 53a5e6
                ```
            * Agregar los cambios al staging
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "reset: moving to 53a5e6"
                ```
            * Eliminar el archivo `super-suero.md` el directorio `planes/`.
            * Agregar los cambios al staging
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "feat: eliminar super-suero"
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
        + gitignore - excluir y añadir excepciones.
            * Crear un archivo y directorios en el proyecto:
                1. .env
                2. .env.example
                4. dist/
                4 node_modules/
                5. logs/
            * Agregar los directorios y archivos al `.gitignore`.
            * Guardar cambios
                ```sh
                $ git commit -am "fix: corregir reglas de .gitignore"
                ```
            * Agregar los cambios al staging
                ```sh
                $ git add .
                ```
            * Guardar cambios
                ```sh
                $ git commit -m "docs: agregar .env.example"
                ```
            * Modificar el último commit local
                ```sh
                $ git commit --amend -m "docs: agregar .env.example y servel.log"
                ```
            * Mostrar el histial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            