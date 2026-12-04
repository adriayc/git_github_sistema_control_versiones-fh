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
                            
