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

            
                            
