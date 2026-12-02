INICIOS EN GITHUB, GIT REMORE, PUSH & PULL

* Inicializando
    - Tasks:
        + GitHub: Introducción al flujo de Trabajos
        + GitHub: Creación de cuenta
            * Sign up/Sign in en GitHub (URL: https://github.com/)
            * Abrir el text editor de las configuraciones
                ```sh
                $ git config --global -e
                ```
            * Vincular Git con GitHub
                - Configurar tu identidad Git.
                    ```sh
                    $ git config --global user.name "<YOUR_NAME>"
                    $ git config --global user.email "<YOUR_EMAIL>"
                    ```
                - Autentícarte en GitHub.
                    + SSH Keys (Passwordless & Secure)
                        1. Generar un par de claves.
                            ```sh
                            $ ssh-keygen -t ed25519 -C "YOUR_GITHUB_EMAIL"
                            ```
                        2. Copiar tu clave pública.
                            ```sh
                            cat ~/.ssh/id_ed25519.pub
                            ```
                        3. Agregar la key a GitHub (Settings > SSH and GPG keys > 'New SSH key').
                        4 Probar la conexión.
                            ```sh
                            $ ssh -T git@github.com
                            ```
        + Git push: Crear y subir repositorio
            * Descargar y agregar el repositorio
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Crear un nuevo repositorio en GitHub
                + New repository (Click '+' > 'New respository')
                    > General
                        > Owner *       Repository name*
                          xxxxxxx       legion-del-mal
                        > Description: Este es el repositorio para conquitar el mundo
                    > Configuration
                        > Choose visibility*: [true] Public | Private
                    Click 'Create repository'
                + Dentro de mi repositorio `legion-del-mal`:
                    - Configuración rápida (Quick setup)
                        > [TRUE] HTTPS | SSH
                    - Seleccionar la opción: empujar (push) un repositorio existe desde la línea de comando
                        ```sh
                        $ git remote add origin git@github.com:{{OWNER}}/{{REPOSITORY_NAME}}.git
                        $ git branch -M main        # Opcional si nos encontramos en la rama `main`
                        $ git push -u origin main   # Solo por única vez agregar la opción `-u origin`, luego lo obviamos
                        ```
                    - NOTA: Cuando ejecutamos `git push -u orin maste` nos solicita las credenciales de GitHub (en modo HTTPS):
                    - Generamos el `password` para GitHub:
                        + Generar nuevo token (Settings > Developer settings > Personal access token | Token (classic) > Generate new token > 'Generate new token (classic)')
                            > New personal access token (classic)
                                > Note: Dell XPS13 - Ubuntu-26.04 LTS
                                > Expiration: No expiration                 # No es recomendado esta opción!!!
                                > Select scopes: Seleccionar el scope o alcance de acceso para los token personales
                                Click 'Generate token'
                            > Dentro del `Personal access tokens (classic)`:
                                > COPY your personal access token: `ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxx`
                                NOTA: Copiar el `Personal aacess token` en un lugar seguro porque luego NO podra verlo nuevamente!!!
                    - Ingresar el Username y Password (Es el Personal Access Token).
            * Mostrar los repositorios remotos configurados
                ```sh
                $ git remote -v
                ```
        + GitHub CLI - Línea de comandos
            * Abrir GitHub CLI (URL: https://cli.github.com/)
                > Instalamos según nuestro `Operating System`:
                    > Install on Debian/Ubuntu | Click 'Install'
            * Verficar la version GitHub CLI
                ```sh
                $ gh --version
                ```
            * Auntenticar con GitHub CLI
                ```sh
                $ gh auth login
                    ? Where do you use GitHub? GitHub.com
                    ? How would you like to authenticate GitHub CLI? Login with a web browser
                    ? What is your preferred protocol for Git operations on this host? HTTPS
                    ? Authenticate Git with your GitHub credentials? (Y/n) y
                        > Se abré al browser y solita que ingrese el CODE (Copiar code de la terminal)
                            > Authorize your divice
                                - Copia y pegue el CODE que muestra en la terminal.
                            > Authorize GitHub CLI
                                Click 'Authorize github'
                ```
        + GitHub: Tags
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Subir los tags a GitHub
                ```sh
                $ git push --tags
                ```
            * Verificar los `Tags en GitHub` (Code > Releases > Tags)
                > Muestra: Lista de Tags, Fecha, HASH (Commit asociados), Descarga del código, etc.
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Copiar el HASH del primer commit
            * Crear un tag
                ```sh
                $ git tag -a v0.0.1 c167d23 -m "Versión v0.0.1"
                ```
            * Mostrar los tags
                ```sh
                $ git tag
                ```
            * Subit un tag en específico
                ```sh
                $ git push origin v0.0.1
                ```
            * Verificar los `Tags en GitHub` (Code > Releases > Tags)
        + GitHub: Release Tags
            * Los `Release Tags` son propio de GitHub
            * Crear un release (Code > Releases > Releases > 'Create a new realease') o selecionar un tag (Ejemplo: v0.0.1) dentro del tag haga click 'Create release from tag':
                > New release
                    > Tag: v0.0.1
                    > Release title: Primera versión de nuestra Legión del Mal
                    > Release notes:
                    Write | Previow
                    ```markdown
                    ## Versión 0.0.1

                    Notas de la actualización

                    - Primer commit
                    - README.md agregado

                    {{ARRASTRAR UNA IMAGE}}
                    ```
                    > Past, drop, or click to add files (Opcional: si necesitamos agrega archvios, imagenes, etc)
                    > Attach binaries by dropping them here or selection them. (Agremos un PDF como binario)
                    > Release label
                        > None (como un release) | [TRUE] Pre-relase (como un pre-release) 
                Click 'Publish release'
            * Verificar los releases (Code > Releases > Releases)
            * Crear un release a partir de un tag selecionar (Ejemplo: v1.0.0) dentro del tag haga click 'Create release from tag':
                > New release
                    > Tag: v1.0.0 - Listo para implementar
                    > Release title: Versión v1.0.0
                    > Release notes
                        > Previous tag: Auto        Click 'Generate release notes'
                        > Write | Preview
                        ```markdown
                        ## Versión v1.0.0

                        **Negrita**
                        *Cursiva*
                        `const a = 100;`

                        - [] tarea
                        - [x] hecha

                        | Comando | Qué hace |
                        |---------|----------|
                        | add     | agregar  |
                        | commit  | guardar  |

                        ```ts
                        const suma = (a, b) => a + b;
                        console.log(suma(2, 3));
                        ```

                        ### Release notes
                        {{SE GENERA UN RELEASE NOTES}}
                        ```
                    > Release label
                        > None
                Click 'Publish release'
            * Verificar los releases (Code > Releases > Releases)
        + Perfiles de GitHub
            * Profle (Click 'Profile picture' > Profile)
                - Establecer estado (Click 'Status icon')
                    > Edit status
                        > What's happening
                            [Select Icon] [Working from home]
                        > [False] Busy
                        > Expitation: In 30 minutes
                        > Visible to: Everyone
                        Click 'Set status'
                - Cambiar tu avatar (Click 'Dentro tu avatar' > Profile picture | 'Edit' > Upload a photo...)
                - Actualizar el 'Perfil publico'
                    > Public profile
                        > Name: Adriano Ayala
                        > Public email: {{EMAIL}}
                        > Bio: {{BIO}}
                        > Location: {{LOCATION}}
                            > [TRUE] Display current local time
                                > Time zone: (GMT-04:00) La Paz
                        Click 'Update profile'
                - Retornar al 'Profile'
                - Personaliza tus pines (Click 'Customize your pins')
                    + Seleccionar los repositorio más importantes a mostrar en su perfil (se recomienda 2 o 3 repositorios)
                - Cuadro de contribuciones (.... contributions in the last year)
                    + Es relevante para reclutadores o personas revisan tu perfil.
                    + Mientras más VERDE significa más commits o contribuciones se hizo. 
                - Copiar el 'username' y crear un nuevo repositorio (Click '+' | 'New respository')
                    > Crear a new respository
                        > General
                            > Owner*            Respository name*
                              {{USERNAME}}  /   {{USERNAME}}
                            > Description: {{DECRIPTION}}
                        > Configuration
                            > Choose visibility*: Public
                            > Add README:         On
                        Click 'Create repository'
                - Regresar el 'Profile' (Click 'Visit profile')
                - Editar el README de su repository {{USERNAME}} (Click 'Edit icon')
                    + Actualizar el contenido markdown del README.md
                    + Confirmar combios (Click 'Commit changes...')
                        > Commit changes
                            > Commit message: `docs: update README.md`
                            > Commit directly to the main branch
                            Click 'Commit changes' 
        + Shield.io - Imágenes dinámicas
            * Crear el archivo `LICENSE` dentro del repositorio
                - Copiar y Pegar la licencia MIT.
                - Agregar los cambios al staging area
                    ```sh
                    $ git add .
                    ```
                - Guardar los cambios
                    ```sh
                    $ git commit -m "docs: agregar LICENSE"
                    ```
                - Subir los cambios al remoto
                    ```sh
                    $ git push
                    ```
                - Licencia MIT (Code > About | MIT license)
            * Etiquetas (Shields.io)
                - Actualizar el archivo `README.md` desde GitHub.
                - Agregar imágenes, flats y badges diñamicos al inicio del archivo `README.md`.
                - Confirmar cambios en GitHub
                    > Commit changes
                        > commit message: `docs: agregar shields.io badges`
                        > Commit diretly to the main branch
                        Click 'Commit changes'
                - Forzar la actualización el contenido de los badges, agregamos el parametro al final de la URL `&cacheSeconds=60`.
                - Confirmar cambios en GitHub
                    > Commit changes
                        > commit message: `docs: agregar cache en badge LICENSE`
                        > Commit diretly to the main branch
                        Click 'Commit changes'
        + Git pull: Obtener cambios del remoto
            * Muestra los repositorio remotos configurador
                ```sh
                $ git remote -v
                ````
            * Muestra el estado actual del repositorio
                ```sh
                # Formato largo
                $ git status

                # Formato corto
                $ git status -s
                ```
            * Descargar los cambios recientes desde el remoto
                ```sh
                $ git pull

                $ git pull origin <BRANCH-NAME>
                ```
            * Confirmar cambios mediante el `Source Control` de VSCode (View > Source Control o CTRL + SHIFT + P -> `> source control" Focus on Changes View`)
                > Source Control
                    > Changes
                        > [File list]     Icons: [Open File] [Discard changes] [Stage changes]
                    `fix: corregir typo en el badge de versión en README.md` or [Generate Commit Message]
                    Click 'Commit'
                    Click 'Sync Changes'    (subir los cambios al remoto `git push`)
            * Revisar los cambios en el remoto (GitHub)
            * Mostrar la lista de commits en GitHub (Code > Commit)
                > [COMMMIT MESSAGE]
                  [<USERNAME> commited on <DATE>]                   [HASH - View commit details]
        + Warning: Pulling without reconcile strategy
            * Configurar para que `git pull` solo actualize la rama mediante fast-forward
                ```sh
                $ git config --global pull.ff only
                ```
            * Abrir el archivo de configuración en un text editor
                ```sh
                $ git config --global -e
                ```
        + Git clone: Clonar un repositorio
            * Eliminar completamente el repositorio!!!
            * Abre el repositorio en GitHub (GitHub > Code)
                - Copiar la URL del repositorio para clonar (Click '<> Code')
                    > Local
                        > Clone
                            > HTTPS | SSH | GitHub CLI: HTTPS
                            > COPY URL!!!
            * Clonar el respositorio (De GitHub en Local)
                ```sh
                $ git clone https://github.com/adriayc/legion-del-mal.git
                $ git clone https://github.com/adriayc/legion-del-mal.git 04-legion-del-mal
                ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
        + GitHub + Git: Causar conflictos de FF (Fast-Forward)
            * GitHub (Remoto)
                - Abrir y Editar el archivo `README.md` del repositorio
                    + Actualizar el texto `# 🦹‍♂️ La Legión del Mal` por `# 🦹‍♂️ La Legión del Mal - Desde Remoto`
                - Confirmar cambios (Click 'Commit changes...')
                    > Commit changes
                        > Commit message: `fix: actualizar README.md con repo remoto`
                        > Commit directly to the `main` branch
                        Click 'Commit changes'
            * Git (Local)
                - Abrir y actualizar el archivo `README.md` del repositorio
                    + Actualizar el texto `# 🦹‍♂️ La Legión del Mal` por `# 🦹‍♂️ La Legión del Mal - Desde Local` (Misma línea actualizada en remoto!!!)
                - Agregar los cambios al stagin area
                    ```sh
                    $ git add .
                    ```
                - Confirmar los cambios
                    ```sh
                    $ git commit -m "fix: actualizar README local"
                    ```
            * Mostrar el historial de cambios
                ```sh
                $ git log --oneline --graph
                ```
            * Descargar los cambios del remoto
                ```sh
                $ git pull
                ```
            * WARNING: Diverging branches can't be fast-forwarded, you need to either: 
                `git merge --no-ff`
              or
                `git rebase`
        + Git pull rebase
            * Configurar para que `git pull` use rebase por defecto (otra configuración de `git pull`)
                ```sh
                $ git config --global pull.rebase true
                ```
            * Abrir el archivo de configuración en un text editor
                ```sh
                $ git config --global -e
                ```
            * NOTA: Borrar `ff = only` de las configuraciones de git!!! - CTRL + s y CTRL + x (Guardar y salir)
            * Descargar los cambios del remoto
                ```sh
                $ git pull
                ```
            * WARNING: Resolve all conflicts manually, mark them as resolved with "git add/rm <conflicted_files>", then run "git rebase --continue".
            * NOTA: Resolver los conflictos manualmente de los archivos del repositorio.
                - Actualizamos el texto `# 🦹‍♂️ La Legión del Mal - Desde Remoto y Local`
            * Agregar los cambios al staging area
                ```sh
                $ git add .
                ```
            * Guardar los cambios
                ```sh
                $ git commit -m "fix: solventar conflicto entre origin y local"
                ```
            * Continuar el proceso tras resolver el conflicto
                ```sh
                $ git rebase --continue
                ```
            * Subir los cambios al remoto
                ```sh
                $ git push
                ```
            * Revisar los cambios en el repositorio remoto
            * Descargar los cambios del remoto
                ```sh
                $ git pull
                ```
        + Tarea: Resolver conflicto con rebase
            * Actualizar el archivo `README.md` del repositorio desde GitHub
                - Reemplazamos `## ¿Quiénes somos?` por `## ¿Quiénes somos? - Remoto`. 
                - Confirmar cambios (Click 'Commit changes...')
                    > Commit changes
                        > Commit message: `docs: actualizar quienes somos remoto`
                        > Commit directly to the `main` branch
                        Click 'Commit changes'
            * Actualizar el archivo `README.md` del repositorio Local
                - Reemplazamos `## ¿Quiénes somos?` por `## ¿Quiénes somos? - Local`.
                - Agregar y guardar los cambios
                    ```sh
                    $ git commit -am "docs: agregar quieres somos local"
                    ```
            * Tomar los commits de una rama y los vuelve a aplicar uno por uno encima de otra rama
                ```sh
                $ git rebase origin/main
                ```
            * WARNING: Resolve all conflicts manually, mark then as resolved with "git add/rm <conflicted_files>", then run "git rebase --continue".
            * Resolver el conflicto manualmente del repositorio.
            * Agregar y confimar cambios
                ```sh
                $ git commit -am "docs: solventar conflicto"
                ```
            * Continuar el proceso tras resolver el conflicto
                ```sh
                $ git rebase --continue
                ```
            * Subir los cambios al remoto
                ```sh
                $ git push
                ```
            * NOTA: Forma correcta de trabajar:
                1. Descargar los cambios del remoto
                    ```sh
                    $ git pull
                    ``` 
                2. Crear un nueva rama
                    ```sh
                    $ git switch -c new-branch
                    ```
        