GITHUB BÁSICO

* Inicializando
    - Tasks:
        + Tips y trucos: Interfaz de GitHub - Parte 1
            * Panel de GitHub (Dashboard)
                - Lista de menciones
                - Lista de repositorios seguidos
            * Notificaciones (Dashboard | Notifications)
                - Bandeja de entrada (Inbox)
                - Guardados (Saved)
                - Hecho (Done)
            * Respositorio (Seleccionar un repository)
                - Menú
                    + Code
                    + Issues
                    + Pull requests
                    + Agents
                    + Etc. (NOTA: Se puede personalizar esa lista de opciones)
                - Otros menús
                    + Pin
                    + Watch
                    + Fork
                    + Star
            * Buscar un repositorio...
                - Buscador de repositorios propios (Dashboard > Home | `Search for repositories`)
                - Buscador de repositorio propios y general (Dashboard > `Type \ to search`)
                    + Buscar y seleccionar: `react/react`
                        * Muestra el menú (Code, Issues, etc.)
                        * Muestra otros menús (Watch, Fork, Star)
                    + Issues - son notas o registros dentro de un repositiro que sirve para reportar errores, proponer mejoras, organizar tareas y debatir ideas sobre un proyecto.
                    + Pull requests - es una propuesta para integrar cambios de código de una rama o bifurcación (fork) hacia otra rama principal del proyecto.
        + Tips y trucos: Interfaz de GitHub - Parte 2
            * Menú de un repositorio
                - Actions - es la plataforma de integración y desplieque continuos (CI/CD) y automatización integrada en GitHub que permite ejecutar flujos de trabajo (workflows) automáticamente cuando ocurren eventos en tu repositorio.
                - Security and quality - es la sección y conjunto de herramientas integradas para detectar vulnerabilidades, proteger secretos y dependencias, y medir o mejorar la calidad del código.
                - Insights - son paneles de métricas y gráficos que muestran cómo avanza tu código, quién colabora y qué pasa en tus repositorios o proyectos.
                - Settings - son el panel de control desde donde adminstras cómo funciona, se comporta, se protege y se comparte ese proyecto especifico.
            * Mostrar atajos (Shortcuts)
                - Mostrar los atajos del Dashboard (SHIFT + ?)
                - Ir al Dashboard (G + D)
                - Ir a tus issues de forma general o de tu repositorio (G + I)
                - Abrir VSCode en tu repositorio (.)
                    + Modificar al archivo `README.md`
                    + Guardar los cambios usando `Source Control`
                - Muestra el historial de los cambios de los commits y users (b)
        + Markdown en GitHub
            * Crear nuevo archivo (Code > Add file | `+ Create new file`)
                > {{REPOSITORY-NAME}} / notas.md   in `main`
                    > Edit | Preview
                    ```markdown
                    # Título 1
                    ## Título 2
                    ### Título 3
                    #### Título 4
                    ##### Título 5
                    ###### Título 6

                    **negrita** Texto en negrita.

                    *cursiva* Texto en cursiva.

                    ~~tachado~~ Texto tachado.

                    `código` Código en línea dentro de una frase.

                    - item 1
                    - item 2
                    - item 3
                    - item 4

                    - [] tarea
                    - [x] hecha

                    1. item
                    2. item
                    3. item
                    4. item

                    :rocket @usuario #12 Emoji por código, mención a persona y enlace a un isssue/PR

                    ```js
                    const suma = (a, b) => a + b;
                    console.log(suma(2, 3));
                    ```

                    > [!NOTE]
                    > Información útil para el lector.

                    > [!WARNING]
                    > Algo que requiere atención.
                    ```
                Click 'Commit changes...'
                    > Commit changes
                        > Commit message: feat: crear notas de markdown
                        > Commit directly to the main branch
                        Click 'Commit changes'
        + Pull Request - Desde GitHub
            * Actualizamos el archivo `README.md`
                - Reemplazamos el texto `# 🦹‍♂️ La Legión del Mal - Desde Remoto` por `# 🦹‍♂️ La Legión del Mal`
                    > Commit changes...
                        > Commit messages
                            > Commmit message: `fix: actualizar título`
                            > Create a new branch for this commit and start a pull request
                                > adriayc-patch-1                   # Nombre de la rama
                            Click 'Propose changes'
                            NOTA: automáticamente abre el `pull request`!!!
                - Open a pull request
                    > base: main  <-  compare: adriayc-patch-1
                        > Add a title *: `fix: actualizar título`           # Mantener o actualizar el título
                        > Add a description:                                # Agregar descripción en markdown
                          ```markdown
                          ## Cambios propuestos
                          ```
                        NOTA: También puede configurar `Reviewers`, `Assignees`, `Labels`, `Projects` y `Milestone`...
                        Click 'Crear pull request'

            * Pull requests (Repository > Pull requests)
                - Seleccioanar el `pull request`
                    + Título con su identificador de pull request
                    + Cambios propuestos del pull request
                        * Agrega un comentario en una línea de código (Optional).
                            > Add a comment on line L11
                                > Write | Preview
                                ```markdown
                                Le falto algo
                                ```
                                NOTA: El comentario notificará al user del pull request!!!
                                Click 'Start a review'
                    Click 'Merge pull request'
                        > Commit message: Merge pull request #1 from adriayc/adriayc-patch-1            # Dejar el por defecto o puede modificarlo
                        > Extended description: `fix: actualizar título`                                # Dejar el por defecto o puede modificarlo
                        Click 'Confirm merge'
                - NOTA: Después de aceptar el PR se recomienda eliminar la rama `Click 'Delete branch'`.
            * Verificar los cambios del PR en el repositorio local (Antes del PR)
                - Descargamos los últimos cambios del remoto
                    ```sh
                    $ git pull
                    ```
                - Copiar el nombre de la rama del pull request (Remoto).
                - Crear una rama
                    ```sh
                    # Crear a partir de la rama del pull request
                    $ git switch -c adriayc-patch-1
                    ```
                - Mostrar el historial de cambios
                    ```sh
                    $ git log --oneline --graph
                    ```
                - Usar `Source Control` para verificar las modificaciones del PR.
            * Verificar los cambios el PR en el repositorio local (Después del PR)
                - Cambiar de rama
                    ```sh
                    $ git switch main
                    ```
                - Descargar los cambios del remoto
                    ```sh
                    $ git pull
                    ```
                - Mostrar el historial de cambios
                    ```sh
                    $ git log --oneline --graph
                    ```
                - Borrar una rama
                    ```sh
                    # Borrar la rama local creada a partir el PR
                    $ git branch -d adriayc-patch-1
                    ```
        + Git fetch: Actualizar referencias
            * Seleccionar el respositorio `legion-del-mal` remoto (GitHub)
                - Crear un nuevo archivo en el directorio `miembros` (Code > Add file | + Create new file)
                    > legion-del-mal / miembros / {{flash-reverso.md}} in main
                        > Edit | Preview
                            ```markdown
                            ## Historia de Flash
                            ```
                            Click 'Commit changes...'
                                > Commit changes
                                    > Commit message: `docs: create flash-reverso.md`
                                    > Commit directly to the main branch
                                    Click 'Commit changes'
                - Seleccionar el archivo `flash-reverso.md`
                    + Editar este archivo (FILE > Edit this file)
                        > legion-del-mal / miembros / {{flash-reverso.yml}} in main
                            > Edit | Preview
                                ```markdown
                                personaje:
                                    "flash reverso'
                                historia:
                                ```
                                Click 'Commit changes...'
                                    > Commit changes
                                        > Commit message: `docs: update and rename flash-reverso.md to flash-reverso.yml
                                        > Commit directly to the main branch
                                        Click 'Commit changes'
                - Eliminar el archivo `flash reverso.yml`
                    + Selecionar el archivo `flash-reverso.yml`
                        * Eliminar el archivo (FILE > ... > Delete file)
                            Click 'Commit changes...'
                                > Commit changes
                                    > Commit message: `github: delete miembros/flash-reverso.yml`
                                    > Commit directly to the main branch
                                    Click 'Commit changes'
                - Verficar el historial de commits (Code > {{NUMBERS}} commits)
            * Descargar los cambios más recientes (commits, ramas y etiquetas) desde el remoto al local (sin modificar tus archivos ni tu rama actual)
                ```sh
                $ git fetch
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Descarga los cambios del remoto al local  (integra inmediatamente en tu rama actual)
                ```sh
                $ git pull
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
        + GitHub: Flujo de trabajo
        + Bonus: No confíes en commits no verificados
            * Selecionar un repositorio de GitHub
                - Mostrar el listando de commits (Code > {{NUMBER}} commits)
                    + El commit o cambio del user se encuenta `Verified`.
                    WARNING: No confiar en user no verificados o en user ajenos a nuestro equipo!!!
            * Optional: Realizar un TEST con user desconocidos o no veficados (NO REALIZE ESTOS CONFIGURACIONES!!!)
                - Buscar un repositorio `facebook` de forma general en GitHub (GitHub > Type / to search > Users)
                    + Seleccionar un user y, copiar el email y name (email: user@mail.com y name: Full Name)
                - Abrir el text editor de las configuraciones
                    ```sh
                    $ git config --global -e
                    ```
                - NOTA: actualizar el email y name; con los datos del user buscado en GitHUb
            * Actualizamos el archivo `README.md` con el nuevo usuario no verificado en Local
            * Confirmar los cambios con el `Source Control` de VSCode
                > Message: `docs: agregar hola mundo`
                Click 'Commit'
                Click 'Sync Changes'            # Subir los cambios a GitHub
            * Verificar los commits en el repositorio remoto 
                - Verificamos que un nuevo contribuidor (Code > Contributors)
                    + Seleccionar el contribuidor y verificamos que existe ese user (Parece ser un user confiable pero NO lo es!!!)
                - Seleccionar el archivo `README.md`
                    + Usamos el  shortcup: `b` (muestra el historial de cambios del archivo)
                    + Verificamos el user no verficado hizo un cambio en el `README.md`
            * Mostrar el historial de commits en GitHub (Code > {{NUMBER}} commits)
                - Verificamos que el cambio lo hizo un user no verificado!!!
            NOTA: No confiar en los commits de usuarios no verificaos o desconocidos al equipo!!!
