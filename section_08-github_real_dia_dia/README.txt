GITHUB REAL EN EL DÍA A DÍA

* Inicializando
    - Tasks:
        + GitHub Fork y Pull Request
        + GitHub: Protección de rama main
            * Mostrar los repositorios remotos configurados en tu proyecto
                ```sh
                $ git remote -v
                ```
            * NOTA: se recomienda trabajar con Pull Request (PR) y no trabajar directamente en el main.
            * Normas de protección de ramas (REPOSITORY > Settings > Branches)
                - Classic branch protection rule
                - Branch ruleset                        # Recomendado!!!
            * Usaremos las normas de protección `Branch ruleset`
            * Configurar rulesets (REPOSITORY > Settings > Rulesets > Rulesets)
                - Nuevo conjunto de reglas para la rama (Click 'New ruleset' > New branch ruleset)
                    > Ruleset/New branch ruleset
                        > Ruleset Name*: No push main
                        > Enforcement status: Active
                        > Target branches
                            > Incluir la rama por defecto (main) (Click 'Add target' > 'Include default branch')
                        > Branch rules
                            > [TRUE] Restrict deletions
                            > [TRUE] Require a pull request before merging
                                > Required approvals: 0                     # Opcional para este proyecto
                            > [TRUE] Block force pushes
                        Click 'Create'
            * NOTA: Realizar un cambio en el README.md, confirmar los cambios y tratar de subir al remoto.
                - ERROR: GitHub lanza un error que no permite cambios en la rama main directamente sino a traves de pull request (PR).
        + GitHub: Pull Request con cambios
            * En el repositorio local
                - Realizar cambios en el archivo README.md
                - Crear una nueva rama
                    ```sh
                    $ git switch -c rama-cambios-readme
                    ```
                - Agregar los cambios del staging area
                    ```sh
                    $ git add .
                    ```
                - Confirmar los cambios
                    ```sh
                    $ git commit -m "docs: actualizar nombre del redme"
                    ```
                - Subir tu rama local al repositorio y las deja viculadas
                    ```sh
                    $ git push --set-upstream origin rama-cambios-readme
                ```
            * En el repositorio remoto
                - Mostrar los Pull Requests (REPOSITORY > Code > 'Compare & pull request' ó REPOSITORY > Pull requests)
                - Crear un pull request
                    > Comparing changes
                        > base: main        compare: rama-cambios-readme
                        > Add a title*: `docs: actualizar nombre del readme`            # Puede modificar el nombre o mantenerlo
                        > Add a description:                                            # Opcional
                        > Assignees: {{Asignar Users que revisaran el PR}}
                        Click 'Create pull request'
                - NOTA: Revisar, agregar comentarios y aceptar o denegar el Pull Request (PR).
                    Click 'Merge pull request'
                        > Commit message: {{Default Message}}
                        > Extended description: {{Default Description}}
                        Click 'Confirm merge'
                - Eliminar la rama `Delete branch` después de aceptar el Pull Request
            * Verificar los cambios en la rama `main` del local
                * Cambiar de rama
                    ```sh
                    $ git switch  main
                    ```
                * Descagar los cambios de la rama remoto
                    ```sh
                    $ git pull
                    ```
                * Eliminar la rama
                    ```sh
                    $ git branch -d rama-cambios-readme
                    ```
        + GitHub: Fork y acutalizaciones del fork
            * Buscar general de un repositorio
            * Crear un `Fork` del repositorio
                > Create a new fork
                    > Owner*: adriayc       Repository name*: claude-asteroids
                    > [TRUE] Copy the `main` branch only
                    click 'Create fork'
            * Verificar el historial de commits (Code > Commits)
            * Habilitar los Issues (REPOSITORY > Settings)
                > [TRUE] Issues
                    > Issue permissions
                        > Creating allowed by: All users
            * Otras opciones
                - Contribute            # Enviar los cambios mediante un PR
                - Sync fork             # Descargar los cambios de la rama principal
            * Clonar el repositorio remoto (fork) en local
                - Copiar la URL (Code > Code)
                    > Local
                        > HTTPS
                        > Copy URL
                - Clonar el repositorio
                    ```sh
                    $ git clone <REPOSITORY-URL> <FOLDE-NAME>
                    ```
                - Actualizar el archivo README.md
                - Agregar y confirmar los cambios
                    ```sh
                    $ git commit -am "feat: agregar instrucciones"
                    ```
                - Subir los cambios al remoto
                    ```sh
                    $ git push
                    ```
            * Verificar los cambios en repostorio remoto (Fork)
            * Contribuir al repostorio principal mediante un Pull Request (FORK REPOSITORY > Contribute > Click 'Open pull request')
                - Crear un nuevo Pull Request del repositorio Fork al principal
            * Verificar el pull request en el repositorio principal (MAIN REPOSITORY > Pull requests)
                - Seleccionar el pull request, puede aceptado o rechado los cambios del PR
            * Verificar que ha sido aceptado o rechazado desde el repositorio fork (FORK REPOSITORY > Pull request)
            * Actualizar el archivo README.md como Repository Owner desde el remoto
            * Actualizar los cambios del Main Repository al Fork (FORK REPOSITORY > Sync fork > Click 'Update branch')
            * Descargar los cambios del fork repository (remote)
                ```sh
                $ git pull
                ```
        + Git: remote upstream
            * Modificar el archivo README.md de Main Repository
            * Mostrar los repositorios remotos configurados en tu proyecto
                ```sh
                $ git remote -v
                ```
            * Copiar la URL del Main Repository (MAIN REPOSITORY > Code > Code > HTTPS | Copy URL)
            * Agregar un nuevo repositorio remoto
                ```sh
                $ git remote add upstream <MAIN-REPOSITORY-URL>
                ```
            * Mostrar los repositorios remotos configurados en tu proyecto
                ```sh
                $ git remote -v
                ```
            * Descargar los cambios directamente del main repository (remote)
                ```sh
                $ git pull upstream main
                ```
            * Descargar los cambios del fork repository (remote)
                ```sh
                $ git pull
                ```
            * Subir los cambios al fork repository (remote)
                ```sh
                $ git push
                ```
            * NOTA: Se recomienda no trabajar directamente en la rama `main` si no en otras ramas creadas a partir de `main`!!!
        + Tarea: Pull request
            * En el repositorio local
                - Cambiar de rama 
                    ```sh
                    $ git switch main
                    ```
                - Descargar los cambios del remoto
                    ```sh
                    $ git pull
                    ```
                - Crear una rama a partir de `main`
                    ```sh
                    $ git switch -c feature-branch
                    ```
                - Actualizar los archivos del repositorio local
                    * Agregar y confirmar los cambios
                - Subir la rama al remoto
                    ```sh
                    $ git push -u origin feature-branch
                    ```
            * En el repositorio remote
                - Abre el Pull Request
                    + Revisar, sugerir correccionar y aprobar o rechar el PR
                - Merge el PR y eliminar la rama
            * Nuevamente el en repositorio local
                - Cambiar de rama
                    ```sh
                    $ git switch main
                    ```
                - Descargar los cambios del remoto
                    ```sh
                    $ git pull
                    ```
                - Eliminar la rama
                    ```sh
                    $ git branch -d feature-branch
                    ```
        