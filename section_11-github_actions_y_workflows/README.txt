GITHUB ACTIONS Y WORKFLOWS

* Inicializando
    - Tasks:
        + Preparación del repositorio
            * Repositorio remoto
                - Dehabilitar ruleset (REPOSITORY > Settings > Rulesets > Rulesets > Seleccionar ruleset)
                    > Rulesets/ No push main
                        > Enforcement status: Disabled
                        Click 'Save changes'
            * Repositorio local
                - Clonar, Fork o descargar el repositorio `04-legin-del-mal` y enlazar al remoto
                - Cambiar de rama `git switch main`
                - Descargar los últimos cambios del remoto `git pull`
                - Mostrar los reposiotrio remotos configuradors `git remote -v`
        + Mi primer Workflow
            * Crear un nuevo workflow (REPOSITORY > Actions > Simple workflow | Click 'Configure')
                > {{REPOSITORY-NAME}} / .github / workflows / {{FILE-NAME}}.yml in `main`
                    > Edit | Preview
                        ```yml
                        {{WORKFLOW CONTENT}}
                        ```
                    > Marketplace | Documentation
                    Click 'Commit changes...'
                        > Commit changes
                            > Commit message: `feat: agregar mi primer workflow`
                            > Commit directly to the main branch
                            Click 'Commit changes'        
            * Seleccionar el workflow (REPOSITORY > Actions > Select workflow)
                - Ver la construcción (Click 'build')
                - Volver a ejecutar el workflow ({{WORKFLOW-NAME}} > Click 'Run workflow')
                    > Use workflow from: main
                    Click 'Run workflow'
                - Editar el archivo del workflow ({{WORKFLOW-NAME}} > Workflow file > Click 'Edit')
            * En el repositorio local
                - Descargar los últimos cambios del remoto `git pull`
        + Variables de usuario y entorno
            * Crear el archivo `01-reclutamiento.yml` en el directorio `.github/workflow/` del repositorio local
            * Agregar, Confirmar Cambios `feat: agregar workflow de reclutamiento de agente` y Sync Changes con el Source Control de VSCode
            * En el repositorio remoto
                - Revisar el `build`  eel workflow de `reclutamiento` creado en local
            * Seguir trabajando en el workflow desde el local
            * Agregar, Confirmar Cambios `feat: agregar reporte de identidad al workflow de reclutamiento` y Sync Changes con el Source Control de VSCode
            * En el repositorio remoto
                - Revisar el `build` del workflow de `reclutamiento` actualizado en local
            * Seguir nuevamente trabajando en el workflow desde el local
            * Agregar, Confirmar Cambios `feat: agregar pasos para capacidades del agente y reconocimiento del terrono en el workflow de reclutamiento` y Sync Changes con el Source Control de VSCode
            * En el repositorio remoto
                - Revisar el `build` del workflow de `reclutamiento` actualizado en local
        + Action: checkout
            * Crear un archivo `02-acceso-fortaleza.yml` en el directorio `.github/workflow/` del repositorio local
            * Agregar, confirmar los cambios `feat: agregar workflow para acceso a la Fortaleza Prohibida` y sync changes con Source Control de VSCode
            * En el repositorio remoto
                - Revisar la `build` del workflow `Acceso a la Fortaleza Prohibida`
            * Volver a modificar el archivo `02-acceso-fortaleza.yml` en local
            * Agregar, confirmar los cambios y sync changes con Source Control de VSCode
            * En el repositorio remoto
                - Revisar la `build` del workflow `Acceso a la Fortaleza Prohibida`
                - ERROR: No souch file or directory!!!
            * Corregir el error en el archivo `02-acceso-fortaleza.yml` en local
            * Agregar, confirmar los cambios y sync changes con Source Control de VSCode
            * En el repositorio remoto
                - Revisar la `build` del workflow `Acceso a la Fortaleza Prohibida`
            * Volver a modificar el archivo `02-acceso-fortaleza.yml` en local
            * Agregar, confirmar los cambios y sync changes con Source Control de VSCode
        + Recibir data externa hacia el workflow
            * Crear un archivo `03-comunicador.yml` en el directorio `.github/workflow/` del repositorio local
            * Agregar, confirmar los cambios y sync changes con Source Control de VSCode
            * En el repositorio remoto
                - Ejecutar manualmente el workflow ({{WORKFLOW}} > Click 'Run workflow')
                    > Use workflow form
                        Branch: main
                    > ¿Qué villano envía el mensaje?*: Lex Luthor
                    Click 'Run workflow'
            * Actualizamos el archivo `03-comunicador.yml` en local
            * Agregar, confirmar los cambios y sync changes con Source Control de VSCode
            * En el repositorio remoto
                - Ejecutar manualmente el workflow ({{WORKFLOW}} > Click 'Run workflow')
                    > Use workflow form
                        Branch: main
                    > ¿Qué villano envía el mensaje?*: Lex Luthor
                    > Mensaje para el consejo*: La misión fue un éxito
                    > Nivel de prioridad: 🟢 Normal
                    Click 'Run workflow'
            * Actualizamos nuevamente `03-comunicador.yml` en local
            * Agregar, confirmar los cambios y sync changes con Source Control de VSCode
            * En el repositorio remoto
                - Ejecutar manualmente el workflow ({{WORKFLOW}} > Click 'Run workflow')
                    > Use workflow form
                        Branch: main
                    > ¿Qué villano envía el mensaje?*: Lex Luthor
                    > Mensaje para el consejo*: La misión fue un éxito
                    > Nivel de prioridad: 🟡 Alta
                    Click 'Run workflow'
        + Instalaciones dentro del runner
            * Actualizar el archivo `03-comunicador.yml` en local
            * Agregar, confirmar los cambios y sync changes con Source Control de VSCode
            * En el repositorio remoto
                - Ejecutar manualmente el workflow ({{WORKFLOW}} > Click 'Run workflow')
                    > Use workflow form
                        Branch: main
                    > ¿Qué villano envía el mensaje?*: Lex Luthor
                    > Mensaje para el consejo*: La misión fue un éxito
                    > Nivel de prioridad: 🟡 Alta
                    Click 'Run workflow'
            * Actualizar nuevamente el archivo `03-comunicador.yml` en local
            * Agregar, confirmar los cambios y sync changes con Source Control de VSCode
            * En el repositorio remoto
                - Ejecutar manualmente el workflow ({{WORKFLOW}} > Click 'Run workflow')
                    > Use workflow form
                        Branch: main
                    > ¿Qué villano envía el mensaje?*: Lex Luthor
                    > Mensaje para el consejo*: La misión fue un éxito
                    > Personaje*: ghostbusters
                    > Nivel de prioridad: 🔴 Crítica
                    Click 'Run workflow'
        + CRON Jobs - Programar tareas
            * Crear un archivo `04-informe-diario.yml` en el directorio `.github/workflow/` del repositorio local
            * Agregar, confirmar los cambios y sync changes con Source Control de VSCode
            * En el repositorio remoto
                - Ejecutar manualmente el workflow ({{WORKFLOW}} > Click 'Run workflow')
                    > Use workflow form
                        Branch: main
                    Click 'Run workflow'
            * Verificar los commits de GitHub y los cambios que realizo el users
            * NOTA: Un vez que se ejecuto el cron del workflow en GitHub deshabilita el `cron`!!!
        + Ejecutar script personalizados
            * Crear un archivo `05-control-calidad.yml` en el directorio `.github/workflow/` del repositorio local
            * Crear otro archivo `validar-planes.sh` en el directorio `scripts/` del repositorio local
            * Agregar, confirmar los cambios y sync changes con Source Control de VSCode
            * En el repositorio remoto
                - Revisar el `build` del workflow creado en local
        - Depurar scripts y workflows
            * En el repositorio remoto
                - Continuar con la depuracion del `build` del workflow
            * Resolver las reglas para que pasen la validación correctamente
            * Agregar, confirmar los cambios y sync changes con el Source Control de VSCode
            * En el repositorio remoto
                - Revisar el `build` del workflow creado en local
            * Resolver los errores de `validar-planes.sh`
            * En el repositorio remoto
                - Revisar el `build` del workflow creado en local
            * OPTIONAL: Crear un archivo `.env` en el respositorio y cual genera un error al ejecutar el workflow
                - Luego vuelva a eliminar el archivo `.env`
        - Tarea - Depurar Workflows
            * Crear dos archivos `06a-espia-error.yml` y `06b-espia-error-ejecucion.yml` en el directorio `.github/workflows/`
            * Agregar, confirmar los cambios y sync changes con el Source Control de VSCode
            * En el repositorio remoto
                - Ejecutar manualmente el workflow ({{WORKFLOW}} > Click 'Run workflow') [workflow `06a-espia-error.yml`]
                    > Use workflow form
                        Branch: main
                    Click 'Run workflow'
                - Revisar el `build` del workflow creado en local [workflow `06b-espia-error-ejecucion.yml`]
            * Resolver los errores del workflow `06b-espia-error-ejecucion.yml`
            * Agregar, confirmar los cambios y sync changes con el Source Control de VSCode
        + Aciones creadas con AI - Responder a un issue
            * Crear un archivos `07-bienvenido-brainiac.yml` en el directorio `.github/workflows/`
            * Abrir la terminal de Cloude Code
                ```sh
                $ cloude
                ```
            * Cloude Code (Terminal)
                > /model

                Select model
                > 1. Default (recomendado) [TRUE]
                    2. Opus (1M context)
                    3. Fable

                > @07-bienvenido-brainiac.yml Necesito que me crees una acción o workflow en el cual me permita responderle inmediatamente cuando una persona crea un issue, que su issue está siendo revisado por Brainiac.
                NOTA: Usar `wisperflow.ai` para el dictado por vos!!!

                > Do you want to overwrite 07-bienvenido-brainiac.yml?
                    1. yes,
                    2. Yes, allow all edits during this session (shift + tab) [TRUE]
                    3. No
            * NOTA: Siempre revisar el código generado por AI!!!!
            * Agregar, confirmar los cambios y sync changes con el Source Control de VSCode
            * Crear un nuevo issue (REPOSITORY > Issues > Issues > Click 'New issue' | Blank issue)
                > Create new issue in ...
                    > Add a title*: Hola mmundo
                    > Add a description:
                        > Write | Preview
                            ```sh
                            Saludos a todos, esta es una prueba 
                            ```
                    Click 'Create'
            * NOTA: Verficamos que el workflow esta funcionando correctamente!!!
            * Cloude Code (Terminal)
                > @07-bienvenido-brainiac.yml Necesito que agregues un envío de correo electrónico. ¿Lo vas a enviar al correo electrónico? adriano@google.com
            * Crear los secretos (REPOSITORY > Settings > Secrets and variables | Actions > Secrets | Click 'New repository secret')
                > New secret
                    > Name*: MAIL_USERNAME
                    > Secret*: {{MAIL_USERNAME}}
                    Click 'Add secret'
                 > New secret
                    > Name*: MAIL_PASSWORD
                    > Secret*: {{MAIL_PASSWORD}}
                    Click 'Add secret'
            * Agregar, confirmar los cambios y sync changes con el Source Control de VSCode
        + Acciones creadas con AI - Releases automáticos
            * Crear un archivos `08-tag-to-release.yml` en el directorio `.github/workflows/`    
            * Abrir la terminal de Cloude Code
                ```sh
                $ cloude
                ```
            * Cloude Code (Terminal)
                > @08-tag-to-release.yml Necesito crear un workflow o acción que, cuando se cree un tag, automaticamente cree el release tag. Necesito que también añadas la información de los logs y lo que cambió en esa versión.

                > Do you want to overwrite 08-tag-to-release.yml?
                    1. yes,
                    2. Yes, allow all edits during this session (shift + tab) [TRUE]
                    3. No
            * NOTA: Siempre revisar el código generado por AI!!!!
            * Agregar, confirmar los cambios y sync changes con el Source Control de VSCode
            * En el repositorio remoto
                - Revisar el `build` del workflow creado por AI
            * Crear un tag en local
                ```sh
                $ git tag -a v1.5.0 -m "Versión 1.5.0 lista para pruebas"
                ```
            * Subir el tag al remoto
                ```sh
                $ git push --tags
                ```
            * En el repositorio remoto
                - Revisar el `build` del workflow creado por AI
        