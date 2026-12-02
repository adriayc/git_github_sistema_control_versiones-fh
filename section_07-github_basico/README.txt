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