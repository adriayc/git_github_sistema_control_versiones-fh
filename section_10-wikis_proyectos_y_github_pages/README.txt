WIKIS, PROYECTOS Y GITHUB PAGES

* Inicializando
    - Tasks:
        + GitHub: Wikis
            * NOTA: Los Wikis tiene un costo en repositorios privados!!!
            * Crear la primera wiki (REPOSITORY > Wiki > Click 'Create the first page')
                > Create new page
                    > Title*: Home
                    > Page content*:
                        ```markdown
                        Welcome to ...
                        ```
                    > Edit message: Initial Home page
                    Click 'Save page'
            * Agregar un footer personalizado (REPOSITORY > Wiki > Click '+ Add a custom footer')
                > Create new page
                    > Title*: _Footer
                    > Page content*:
                        ```markdown
                        Custom Footer para mi Wiki
                        ```
                    > Edit message: ...         # Optional
                    Click 'Save page'
            * Crear otra pagina (REPOSITORY > Wiki > Click 'New Page')
                > Create new page
                    > Title*: About
                    > Page content*:
                        ```markdown
                        Contenido del About Page
                        ```
                    > Edit message: ...             # Optional
                    Click 'Save page'
            * Crear otra pagina (REPOSITORY > Wiki > Click 'New Page')
                > Create new page
                    > Title*: Contact
                    > Page content*:
                        ```markdown
                        # Contact Page
                        ```
                    > Edit message: ...             # Optional
                    Click 'Save page'
            * Agregar un sidebar personalizado (REPOSITORY > Wiki > Click '+ Add a custom sidebar')
                > Create new page
                    > Title*: _Sidebar
                    > Page content*:
                        ```markdown
                        ## Home
                        - [Ir a home](Home)
                        ## About
                        - [Ir a about](About)

                        ## Contact
                        - [Ir a contact](Contact)
                        ```
                    > Edit message: ...             # Optinal
                    Click 'Save page'
        + GitHub: Proyectos
            * Habiliar los Projects (REPOSITORY > Settings | [TRUE] Projects)
            * Crear un nuevo proyecto (REPOSITORY > Projects | Click 'New project' | Table)
                > Project name: Legion Del Mal TEST
                > [TRUE] import items from repository
                Click 'Create project'
            * Seleccionar el proyecto (REPOSITORY > Project > {{PROJECT}})
                - View (Table)
                    + Crear nuevo issue
                    + Agregar item desde el repositorio
                - New view (Board)
                - New view (Roadmap)
            * Otra forma de acceder a los proyectos ({{USERNAME}} > Projects)
        + GitHub Pages: Para sitios personales
            * Crear un nuevo repositorio (Click '+' | 'New repository')
                > Create a new repository
                    > Owner*: {{USERNAME}}      Repository name*: {{USERNAME}}.github.io
                    > Description: ...              # Optional
                    > Configuration
                        > Add README            on
                        > Add license           MIT License
                    Click 'Create repository'
            * Copiar la URL HTTPS para clonar el repositorio
            * Clonar el respositorio en local
                ```sh
                $ git clone https://github.com/{{USERNAME}}/{{REPOSITORY-NAME}}.git
                ```
            * Abrir el repositorio en VSCode
                - Agregar los archivos necesarios del proeyecto (JS, HTML and CSS)
                    + index.html
                    + script.js
                    + styles.css
            * Agregar los cambios al staging area
                ```sh
                $ git add .
                ```
            * Confirmar los cambios
                ```sh
                $ git commit -m "feat: agregar sitio web"
                ```
            * Subir los cambios al remoto
                ```sh
                $ git push
                ```
            * Ir al repositorio remoto
                - Construir y desplegar el GitHub Page (REPOSITORY > Settings > Pages > Build and Deployment)
                    > Source: Deploy from a branch
                    > branch
                        main        / (root)        Click 'Save'
                - Ver el sitio de GitHub Pages (REPOSITORY > Settings > Pages > GitHub Pages | click 'Visit site')
        * GitHub Pages: Para repositorios
            * Crear un directorio `docs/` dentro del repositorios
                - Agregar la pagina web estática (archivos de HTML, CSS y JavaScript)
            * Cambiar de rama `git switch main`
            * Descargar los cambios del remoto `git pull`
            * Crear una nueva rama `git switch -c rama-sitio-web`
            * Agregar los cambios al staging area `git add .`
            * Confirmar los cambios `git commit -m "feat: agregar el sitio web"`
            * Subir los cambios al remoto con Source Control de VSCode
            * Comparar y crear el pull request en el remoto
                - Crear, Merge y Confirmar el pull request
                - Eliminar la rama
            * Construir y desplegar el sitio estático (REPOSITORY > Settings > Pages > Build and deployment)
                > Build and deployment
                    > Source: Deploy from a branch
                    > Branch:
                        main    /docs       Click 'Save'
            * Visitar la URL del sitio (REPOSITORY > Settings > Pages > GitHub Pages > Click 'Visit site')
            * NOTA: Funciona tanto en repositorios publicos y privados pero el sitio será publico.
        