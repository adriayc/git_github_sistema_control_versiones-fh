ISSUES, MILESTONES Y COLABORADORES

* Inicializando
    - Tasks:
        + GitHub: Issues
            * Clonar el respositorio en local
            * Habilitar los isssues en GitHub (REPOSITORY > Settings > General | [TRUE] Issues)
            * Seleccionar `Issues` del menú en el repositorio remoto
                - Crear un issues (Click 'New issue')
                    > Create new issue
                        > Add a title*: Información de Spiderman
                        > Add a description: 
                            > Write | Preview
                                ```markdown
                                # Spiderman

                                Se está volviendo un problema y necesitamos conocerlo mejor.

                                - [] Investigar sus poderes
                                - [] Investigar sus debilidades
                                - [] Investigar sus conocidos
                                - [] Investigar sus enemigos
                                ```
                        > Assignees                         # Seleccionar el user a asignar el issue
                        > Labes: help wanted                # Seleccionar las etiquetas para categorizar el issue
                        Click 'Create'
            * Seleccionar el issue del menú de `Issues` del repositorio remoto
                - Conforme va realizando el issues, puede agregar comentarios
                - Puede usar los emoji
                - Crear sub-issues (Click 'Create sub-issue')           # Optional relacioandas al issue
                    > Create new sub-issue in USERNAME/REPOSITORY-NAME
                        > Add a title*: Películas de Spiderman
                        > Add a description:
                            ```markdown
                            También necesitamos saber las películas de Spiderman
                            ```
                        Click 'Create'
                - NOTA: Crear otros dos sub-issues
                - Opciones para cerrar una issue: (Click 'Close issue')
                    + Close as completed 
                    + Close as not planned 
                    + Close as duplicated
        + Cerrar un issue mediante un commit
            * Crear el archivo 'spiderman.md' en el directorio `inteligencia/perdedores`
            * Agregar el contenido que resuelve un paso del issue
            * Crear una rama
                ```sh
                $ git switch -c rama-spiderman
                ```
            * Agregar los cambios en el staging area
                ```sh
                $ git add .
                ```
            * Confirmar los cambios
                ```sh
                $ git commit -m "feat: agregar información de spiderman closes #5"          # Cierra el issue #5
                ```
            * Subir la rama al remoto en VSCode
                - Click 'Publish Branch'
            * Verificamos el pull request en el repositorio remoto
                - Compara y pull request (Click 'Compare & pull request')
                    > Open a pull request
                        > base: main    compare: rama-spiderman
                        > Add a title*: {{TITLE}}
                        > Add a description: {{DESCRIPTION}}
                        Click 'Create pull request'
            * Revisar, aceptar o rechar el PR
                Click 'Merge pull request'
                Click 'Confirm merge'
            * Eliminar la rama del remoto (Click 'Delete branch')
            * Al revisar los issues del repositorio remoto, verificamos que ya no exite el issue con #5!!!
            * En el repositorio local
                - Cambiar a la rama main
                - Descargar los últimos cambios del remoto
                - Eliminar la rama `rama-spiderman`
        + Tarea: Cerrar issues
            * Crear una rama `rama-cerrar-issues`
            * Agregar o modificar funcionalidad para cerrar una issues
            * Subir los cambios mediante el Source Control de VSCode
            * Crear un pull request
            * Editar la descripción del PR (PR > Commnet > ... > Edit)
                ```markdown
                Este PR

                closes #6                
                ```
                Click 'Update comment'
            * Renombrar un commit
                ```sh
                $ git commit --amend -m "feat: agregar sección de películas de spiderman closes #4"
                ```
            * Forzar la actualización del remoto (solo si nadie más ha subido cambios a esa rama desde el último fetch o pull)
                ```sh
                $ git push --force-with-lease
                ```
            * Merge del pull request y confirmar el merge
            * Eliminar la rama del PR
            * Ver los Issues (REPOSITORY > Issues)
            * Cerrar el issue (Click 'Close issue')
        + Issue templates
            * Configurar plantillas (REPOSITORY > Settings | Issues > Set up templates)
                > Add template: select v
                    Bug report | Feature request | Custom template
            * Preview y editar el template `Bug report` (Click 'Preview and edit')
                - Editar el template
                    > Template name: Template para bugs...
                    > About: Ayúdanos...
                    > Template content: {{Modificar segun la necesidad}}
                    > Optional additional items
                        > Issue default title: `Bug:...` 
                        > Assignees: {{Asignar users}}
                        > Labels: {{Asignar Labels}}
            * Proponer cambios (Click 'Propose changes')
                > Commit changes
                    > Commit message: `feat: agregar issue template para bugs`
                    > Create a new branch for this commit and start a pull request
                        : adriayc-issue-template-1
                    Click 'Commit changes'
            * Abrir, merge y confirmar el pull request
            * Borrar la rama
            * TEST: Crear un nuevo issue (Click 'New issue')
                - Seleccioanr el `Bug template`
                    > Add a title*: `Bug: Tenemos un problema con los archivos` 
                    Click 'Create'
        + Labels - Etiquetas
            * Crear nuevo etiqueta (REPOSITORY > Issues | Labels > Click 'New label')
                > New label
                    > Name: Mejora de software
                    > Description: Está es una descripción opcional             # Optional
                    > Color: #587ec8
                    Click 'Create label'
            * NOTA: Usar el label en la creación de issues.
            * También el label se puede asignar en los templates configurados (REPOSITORY > Settings > General | Issues > Click 'Set up templates')
        + GitHub: Milestones - Un punto importante
            * Crear un milestone (REPOSITORY > Issues | Milestones > Click 'Create a milestone')
                > Create milestone
                    > Title: Lanzamiento beta - Octubre
                    > Due date (optional): Oct 21, 2026
                    > Description (optional): El objetivo es...
                    Click 'Create milestone'
            * Seleccionar un issue y asinar un milestone (REPOSITORY > Issues)
            * Crear dos nuevas issues y asignar el mismo milestone(REPOSITORY > Issues | Issues > Click 'New issue')
            * Marcar una issue como completada o cerrar el issue
            * Ver el milestone (REPOSITORY > Issues | Milestones)
        + Colaboradores a un repositorio
            * Agregar personas como Colaboradores (REPOSITORY > Settings > Collaborators | Click 'Add people')
                > Add people to {{REPOSITORY-NAME}}
                    > Search by username, full name, or email: ...
                    Click 'Add to repository'
            * NOTA: 
                - La persona invitada puede aceptar/rechar la invitación como colaborador
                - Agregar rulesets para hacer cambios directamente en el `main` (REPOSITORY > Settings > Rulesets | Rulesets > Click 'New ruleset')
                - El colaborador no tiene total acceso al repositorio, si quiere darle control absoluto debe realizar la `Transferencia de propiedad`!!!
            * WARNING: 
                - Transferencia de propiedad al colaborador (REPOSITORY > Settings > Transfer ownership | Click 'Transfer')
            * Otras configuraciones de seguridad:
                - Restingir la edicion de Wikis (REPOSITORY > Settings > Wikis | [FALSE] Restrict editing to collaborators only)
                - Permisos a issues solo a Colaboradores (REPOSITORY > Settings > Issues > Issues permissions | Creation allowed by: Collaborators only)
        